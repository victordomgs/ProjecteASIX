# Tailscale

## Què és Tailscale

Tailscale és un servei que crea una **xarxa privada virtual (VPN) en malla** entre els dispositius d'un usuari o d'una organització. Cada dispositiu rep una adreça IP privada fixa i es pot comunicar amb la resta com si tots fossin a la mateixa xarxa local, estiguin on estiguin físicament.

El conjunt de dispositius connectats a la mateixa xarxa privada s'anomena **tailnet**.

Les seves característiques principals són:

- Es basa en el protocol **WireGuard**.
- Les connexions són **directes entre dispositius** (peer-to-peer) sempre que és possible.
- **No cal obrir ports** al router ni al tallafoc.
- L'autenticació es delega en proveïdors d'identitat existents (Google, Microsoft, GitHub, Okta, OIDC…).
- Funciona a Linux, Windows, macOS, iOS, Android, FreeBSD i molts NAS.

---

## VPN tradicional vs VPN en malla

### VPN tradicional (en estrella)

En una VPN clàssica (OpenVPN, IPsec amb concentrador) tots els clients es connecten a un **servidor central**. Si el client A vol parlar amb el client B, el trànsit fa el camí `A → servidor → B`.

| Avantatges | Inconvenients |
| --- | --- |
| Model senzill d'entendre | El servidor és un coll d'ampolla |
| Control centralitzat del trànsit | Punt únic de fallada |
| | Més latència (el trànsit fa una volta) |
| | Cal obrir ports i gestionar certificats |

### VPN en malla (mesh)

En una VPN en malla, cada node pot establir un túnel **directe** amb qualsevol altre node. El trànsit fa el camí `A → B`.

| Avantatges | Inconvenients |
| --- | --- |
| Menys latència | Configuració manual molt complexa sense un coordinador |
| Sense coll d'ampolla central | Cal resoldre el problema del NAT |
| Escala millor | Amb N nodes hi pot haver fins a N·(N−1)/2 túnels |

Tailscale resol els inconvenients de la malla automatitzant la gestió de claus i el pas a través de NAT.

---

## Arquitectura: pla de control i pla de dades

Tailscale separa clarament dues funcions:

```mermaid
flowchart TB
    subgraph CONTROL["Pla de control (no hi passen dades)"]
        COORD["Servidor de coordinació<br/>Claus públiques · ACLs · Adreces · Netmap"]
        IDP["Proveïdor d'identitat<br/>Google · Microsoft · GitHub · OIDC"]
    end
 
    subgraph DADES["Pla de dades (trànsit xifrat de punta a punta)"]
        A["Node A<br/>tailscaled + WireGuard<br/>100.x.y.z"]
        B["Node B<br/>tailscaled + WireGuard<br/>100.x.y.z"]
        DERP["Relé DERP<br/>HTTPS 443 · reserva"]
    end
 
    IDP -. "autenticació SSO" .-> COORD
    COORD -. "netmap, claus i ACLs" .-> A
    COORD -. "netmap, claus i ACLs" .-> B
    A <== "túnel WireGuard directe (UDP)" ==> B
    A <-. "si no hi ha connexió directa" .-> DERP
    DERP <-. "si no hi ha connexió directa" .-> B
```

- **Pla de control:** decideix *qui* forma part de la xarxa, *quines* claus té cada node i *qui pot parlar amb qui*.
- **Pla de dades:** és per on viatja el trànsit real, xifrat de punta a punta.

Aquesta separació és clau: **el servidor de coordinació no veu mai el contingut del trànsit**.

---

## Components

### Servidor de coordinació

L'allotja Tailscale (o un mateix, amb **Headscale**). Les seves funcions són:

1. **Identitat:** autentica els usuaris a través d'un proveïdor extern (SSO).
2. **Registre de claus públiques:** cada node genera les seves claus localment i només envia la **clau pública**. La clau privada mai surt del dispositiu.
3. **Assignació d'adreces:** cada node rep una IPv4 del rang `100.64.0.0/10` i una IPv6 del rang `fd7a:115c:a1e0::/48`.
4. **Polítiques d'accés (ACLs):** emmagatzema el fitxer de polítiques.
5. **Distribució del *netmap*:** envia a cada node un mapa de xarxa personalitzat amb els nodes que pot veure, les seves claus públiques, les seves possibles adreces (*endpoints*) i les regles que l'afecten.

Els nodes mantenen una connexió oberta amb el servidor, de manera que els canvis es propaguen en segons.

> **Important:** si el servidor de coordinació cau, les connexions ja establertes **continuen funcionant**, perquè els nodes ja tenen les claus dels seus parells. El que no es pot fer és afegir nodes nous ni aplicar canvis.

**Per què el rang `100.64.0.0/10`?** És el rang reservat per a **CGNAT** (RFC 6598). Es tria perquè gairebé mai coincideix amb les xarxes privades habituals (`192.168.0.0/16`, `10.0.0.0/8`, `172.16.0.0/12`) de les llars i les empreses, i així s'eviten conflictes de rutes.

### Client: `tailscaled`

Cada dispositiu executa el dimoni `tailscaled`, que:

- Crea una **interfície virtual TUN** (a Linux, `tailscale0`). Quan no és possible (per exemple, en contenidors sense privilegis), funciona en **mode *userspace*** amb una pila TCP/IP pròpia.
- Configura **WireGuard** (implementació `wireguard-go`) amb els parells rebuts al *netmap*.
- **Aplica les ACLs localment:** el filtratge es fa al node de destinació, no en un tallafoc central.
- Ofereix **MagicDNS**, un resolvedor local a l'adreça `100.100.100.100`.

L'ordre `tailscale` és la interfície de línia d'ordres que es comunica amb el dimoni.

### WireGuard

WireGuard és el protocol VPN que xifra el trànsit entre nodes. Es caracteritza per:

- **Criptografia fixa i moderna**, sense negociació d'algorismes, cosa que evita els atacs de degradació:
  - Curve25519 per a l'intercanvi de claus.
  - ChaCha20-Poly1305 per al xifratge autenticat.
  - BLAKE2s per als *hash*.
  - Basat en el marc criptogràfic **Noise**.
- **Codi molt reduït** (unes 4.000 línies al nucli de Linux), fàcil d'auditar.
- Funciona sobre **UDP**.
- Cada parell s'identifica per la seva **clau pública**.

El problema de WireGuard "pur" és que cal configurar manualment les claus i els *endpoints* de cada parell. Tailscale automatitza precisament aquesta part.

### Servidors DERP

**DERP** (*Designated Encrypted Relay for Packets*) és una xarxa de servidors de retransmissió distribuïts per tot el món. Tenen tres funcions:

1. **Arrencada ràpida:** la connexió comença per DERP mentre s'intenta establir la connexió directa.
2. **Reserva:** si la connexió directa és impossible, el trànsit continua per DERP.
3. **Senyalització:** transporten els missatges que coordinen el *NAT traversal*.

DERP funciona sobre **HTTPS (TCP 443)**, cosa que li permet travessar gairebé qualsevol tallafoc. Com que els paquets ja van xifrats amb WireGuard, el servidor DERP **no pot llegir-ne el contingut**: només veu quina clau pública envia paquets a quina altra.

També existeixen els **peer relays**, que permeten que un node propi del tailnet faci de relé per a altres nodes quan la connexió directa no és possible.

---

## Travessar el NAT (*NAT traversal*)

La majoria de dispositius són darrere d'un router amb NAT i d'un tallafoc que bloqueja les connexions entrants. Tailscale aconsegueix connexions directes amb aquestes tècniques:

1. **Descobriment de l'adreça pública:** cada node consulta servidors **STUN** (els mateixos DERP) per saber quina IP i port públics li assigna el seu NAT. També recull les seves IP locals.
2. **Intercanvi de candidats:** aquestes adreces es publiquen a través del servidor de coordinació, de manera que cada node coneix totes les maneres possibles d'arribar a l'altre.
3. ***Hole punching*:** els dos nodes s'envien paquets UDP **alhora**. Cada router veu trànsit sortint cap a l'altre extrem i obre un "forat" temporal per on pot entrar la resposta.
4. **Protocol *disco*:** missatges *ping/pong* xifrats que comproven quines rutes funcionen i quina té menys latència.
5. **UPnP / NAT-PMP / PCP:** si el router ho permet, Tailscale li demana directament que obri un port.

**Quan falla?** Sobretot amb **NAT simètric** als dos extrems (habitual en algunes xarxes corporatives i mòbils), perquè el port públic canvia per a cada destinació. En aquest cas, el trànsit va per DERP.

**Com saber si una connexió és directa?**

```bash
tailscale ping <node>
# pong from node (100.x.y.z) via 203.0.113.5:41641  → directa
# pong from node (100.x.y.z) via DERP(mad)          → per relé
```

---

## Claus i seguretat

| Clau | Funció |
| --- | --- |
| **Machine key** | Identifica el dispositiu davant del servidor de coordinació i xifra aquesta comunicació. |
| **Node key** | Clau pública de WireGuard que fan servir els parells. **Caduca** (per defecte, als 180 dies) i obliga a tornar a autenticar-se. |
| **Disco key** | Xifra els missatges del protocol de descobriment (*disco*). |

### Tailnet Lock

Un servidor de coordinació compromès podria, en teoria, distribuir una clau falsa i introduir un node maliciós a la xarxa. **Tailnet Lock** ho evita: les claus dels nodes nous han d'estar **signades per nodes de confiança** que controla l'administrador. Així, el servidor de coordinació deixa de ser un punt de confiança absoluta.

### Model de confiança zero (*Zero Trust*)

Tailscale segueix els principis de **confiança zero**:

- Cap dispositiu és de confiança pel simple fet d'estar en una xarxa concreta.
- Cada connexió s'autentica amb la identitat del dispositiu i de l'usuari.
- L'accés es concedeix amb el **mínim privilegi** necessari, mitjançant ACLs.

---

## Polítiques d'accés (ACLs)

Les polítiques es defineixen en un fitxer en format **HuJSON** (JSON amb comentaris i comes finals permeses). Per defecte, una política nova permet tot el trànsit; un cop es defineixen regles, **tot el que no està permès explícitament queda denegat**.

### Elements principals

| Element | Descripció | Exemple |
| --- | --- | --- |
| Usuaris | Identificats pel correu | `alumne@exemple.com` |
| `groups` | Conjunts d'usuaris | `group:admins` |
| `tagOwners` | Qui pot assignar cada etiqueta | `tag:web` |
| Etiquetes | Identitat per a servidors (no lligada a cap persona) | `tag:web`, `tag:db` |
| `autogroup` | Grups automàtics | `autogroup:member`, `autogroup:internet` |
| `acls` / `grants` | Regles d'accés (origen → destinació:port) | — |
| `ssh` | Regles per a Tailscale SSH | — |
| `tests` | Proves que la política ha de complir | — |

### Exemple

```json
{
  "groups": {
    "group:admins": ["admin@exemple.com"]
  },
  "tagOwners": {
    "tag:web": ["group:admins"]
  },
  "acls": [
    // Els administradors poden accedir a tot
    {"action": "accept", "src": ["group:admins"], "dst": ["*:*"]},
    // Qualsevol membre pot accedir al web pels ports 80 i 443
    {"action": "accept", "src": ["autogroup:member"], "dst": ["tag:web:80,443"]}
  ],
  "tests": [
    {"src": "autogroup:member", "accept": ["tag:web:443"], "deny": ["tag:web:22"]}
  ]
}
```

### Nodes d'usuari vs nodes etiquetats

- Un **node d'usuari** pertany a una persona i n'hereta els permisos.
- Un **node etiquetat** (normalment un servidor) deixa de pertànyer a l'usuari que el va registrar i passa a tenir la identitat de l'etiqueta. A més, la clau dels nodes etiquetats no caduca per defecte.

### Sintaxi `grants`

És la sintaxi més nova i acabarà substituint `acls`. Unifica l'accés de xarxa i els permisos d'aplicació en un sol format:

```json
"grants": [
  {"src": ["group:admins"], "dst": ["*"], "ip": ["*"]}
]
```

---

## Funcionalitats principals

### MagicDNS

Assigna automàticament un nom DNS a cada node:

- Nom curt: `servidor`
- Nom complet (FQDN): `servidor.<tailnet>.ts.net`

El resolvedor és a `100.100.100.100` i corre localment a cada node. Els noms només es resolen des de dins del tailnet.

### Subnet router

Permet donar accés a una **xarxa local sencera** sense instal·lar Tailscale a cada dispositiu (impressores, càmeres, servidors antics…). Un node fa de passarel·la:

```bash
# Al node passarel·la (cal ip_forward = 1)
sudo tailscale set --advertise-routes=192.168.10.0/24
```

- La ruta s'ha d'**aprovar a la consola** d'administració.
- Per defecte, el subnet router aplica **SNAT**: els dispositius de la LAN veuen les peticions com si vinguessin de la IP local del router.
- Als clients Linux cal acceptar les rutes amb `--accept-routes`.

### Exit node

Un node fa de **sortida a Internet** per als altres (anuncia la ruta per defecte `0.0.0.0/0` i `::/0`):

```bash
sudo tailscale set --advertise-exit-node
```

És útil per navegar de manera segura des d'una wifi pública o per sortir a Internet amb la IP d'una ubicació concreta. També s'ha d'aprovar a la consola.

### Tailscale SSH

El mateix `tailscaled` fa de servidor SSH i autoritza les connexions segons la identitat de Tailscale i les regles `ssh` de la política. Així no cal gestionar fitxers `authorized_keys`.

```bash
sudo tailscale set --ssh
```

### Serve i Funnel

| | Serve | Funnel |
| --- | --- | --- |
| Abast | Només dins del tailnet | **Obert a Internet** |
| Ús | Publicar un servei intern amb HTTPS | Exposar un servei temporalment al públic |
| Certificat | Vàlid per a `*.ts.net` | Vàlid per a `*.ts.net` |

Funnel s'ha de fer servir amb precaució, perquè qualsevol persona d'Internet pot accedir al servei.

### Altres

- **Taildrop:** enviament de fitxers entre dispositius propis.
- **Claus de preautenticació (*auth keys*):** permeten registrar nodes sense intervenció interactiva (servidors, contenidors, automatització).
- **Ephemeral nodes:** nodes que s'eliminen automàticament quan es desconnecten (útils en CI/CD i contenidors).

---

## Funcionament pas a pas d'una connexió

Exemple: un portàtil (A) es connecta per SSH a un servidor (B).

1. A i B s'han autenticat i han pujat les seves claus públiques i *endpoints* al servidor de coordinació.
2. El servidor comprova les ACLs: com que A pot accedir a B, inclou B al *netmap* d'A (i A al de B).
3. L'usuari executa `ssh servidor`. MagicDNS el resol a `100.x.y.z`.
4. El paquet entra a la interfície `tailscale0` i `tailscaled` el xifra amb WireGuard per a la clau pública de B.
5. Si encara no hi ha ruta directa, el paquet surt pel DERP més proper mentre es fa el *hole punching*.
6. Quan es troba una ruta UDP directa, el trànsit hi passa de manera transparent.
7. B rep el paquet, el desxifra, comprova que A té permís segons les ACLs i el lliura al servei SSH.

---

## Ordres bàsiques

| Ordre | Funció |
| --- | --- |
| `tailscale up` | Connecta i registra el node |
| `tailscale down` | Desconnecta el node (sense esborrar-lo) |
| `tailscale logout` | Tanca la sessió i desvincula el node |
| `tailscale status` | Mostra els nodes del tailnet i el seu estat |
| `tailscale ip` | Mostra les IP de Tailscale del node |
| `tailscale ping <node>` | Comprova la connectivitat i si és directa o per DERP |
| `tailscale netcheck` | Analitza la xarxa local (NAT, UDP, latència als DERP) |
| `tailscale set --ssh` | Activa Tailscale SSH |
| `tailscale set --advertise-routes=<xarxa>` | Anuncia una subxarxa |
| `tailscale set --advertise-exit-node` | Ofereix el node com a sortida a Internet |
| `tailscale set --exit-node=<node>` | Fa servir un exit node |
| `tailscale serve <port>` | Publica un servei dins del tailnet |
| `tailscale funnel <port>` | Publica un servei a Internet |
| `tailscale file cp <fitxer> <node>:` | Envia un fitxer amb Taildrop |
