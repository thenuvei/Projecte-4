# Tasca 09: Instal·lant un servidor de noms (BIND9)

**Autor:** Sergi Novell
**Equip:** Sergi Novell i Jordi Evstegneev
**Company de transferència:** Jordi Evstegneev
**Domini:** `digicore-17.test`
**Sistema:** Ubuntu Server 24.04.5 (servidor) + Zorin OS (client) en VirtualBox
**Data:** 24/11/2026

[Enunciat](https://github.com/SMX-ProjecteIntermodular/Projecte4/blob/main/activitats/Tasca09-DNS.md) · [Guia pas a pas](./guia-pas-a-pas.md) · [Configuració](./config/)

---

## Objectiu

Implementar des de zero el DNS intern de Digicore amb BIND9: un servidor primari amb zona directa i inversa, un client que el fa servir, i la transferència de zona cap al servidor d'un company.

---

## Taula d'adreçament

| Equip | Interfície | IP | Funció |
|---|---|---|---|
| `server` (UbuntuServer M.Z) | `enp0s3` (NAT) | `10.0.2.4/24`, passarel·la `10.0.2.1` | Sortida a Internet |
| `server` (UbuntuServer M.Z) | `enp0s8` (només amfitrió) | `192.168.56.10/24` | DNS primari `ns1.digicore-17.test` |
| Zorin C.F | `enp0s8` (només amfitrió) | `192.168.56.11/24` | Client, DNS `192.168.56.10` |
| PC amfitrió | VirtualBox Host-Only | `192.168.56.1` | — |
| Servidor del company | — | ⟨IP del Jordi⟩ | DNS secundari de `digicore-17.test` |

> No ens van donar paràmetres de xarxa per a l'adaptador pont. Per això el DNS fa servir la xarxa només amfitrió (`192.168.56.0/24`), que és estable i no depèn de la xarxa de l'aula.

![Adreçament del servidor](./captures/captura-01.png)

---

## Configuració

Els fitxers finals són a la carpeta [`config/`](./config/):

| Fitxer al servidor | Què fa |
|---|---|
| [`/etc/bind/named.conf.options`](./config/named.conf.options) | Permet consultes i recursió només des de la xarxa `192.168.56.0/24`. Reenvia les consultes externes a `8.8.8.8` i `1.1.1.1` |
| [`/etc/bind/named.conf.local`](./config/named.conf.local) | Declara la zona directa i la inversa com a `master` |
| [`/etc/bind/db.digicore-17.test`](./config/db.digicore-17.test) | Zona directa: SOA, NS, A (`ns1`, `servidor`, `client`, `proves`) i CNAME (`www`) |
| [`/etc/bind/db.192.168.56`](./config/db.192.168.56) | Zona inversa: PTR de `.10` i `.11` |

### Registres de la zona directa

| Nom | Tipus | Valor |
|---|---|---|
| `digicore-17.test` | NS | `ns1.digicore-17.test.` |
| `ns1` | A | `192.168.56.10` |
| `servidor` | A | `192.168.56.10` |
| `client` | A | `192.168.56.11` |
| `www` | CNAME | `servidor.digicore-17.test.` |
| `proves` | A | `192.168.56.12` (afegit a la prova d'actualització) |

### Zona secundària del company

Cada servidor ha de tenir una zona secundària del domini del company. Al `named.conf.local` hi ha el bloc preparat (comentat):

```text
zone "digicore-XX.test" {
    type slave;
    file "/var/cache/bind/db.digicore-XX.test";
    masters { IP_SERVIDOR_COMPANY; };
};
```

- **Origen:** el servidor primari del company (`masters`).
- **Autorització:** al meu primari, `allow-transfer { none; };` es canvia per la IP del servidor del company, perquè només ell pugui descarregar-se la zona.
- **On la guarda BIND a Ubuntu:** a `/var/cache/bind/`. El servei `named` s'executa com a usuari `bind` i només pot escriure en aquesta carpeta (`/etc/bind/` és de `root` i `bind` només hi pot llegir). Si la poses a `/etc/bind/`, la transferència falla amb `permission denied`.
- **Port:** la transferència de zona (AXFR) fa servir **TCP 53**.

> ⚠️ **Pendent:** la transferència real es farà amb el Jordi quan tinguem els dos servidors a la mateixa xarxa. Ho actualitzaré amb el seu domini, la seva IP i les captures.

---

## Proves

### 1. Validació abans de reiniciar

![named-checkconf i named-checkzone](./captures/captura-02.png)

```bash
sudo named-checkconf && echo 'named-checkconf: OK'
sudo named-checkzone digicore-17.test /etc/bind/db.digicore-17.test
sudo named-checkzone 56.168.192.in-addr.arpa /etc/bind/db.192.168.56
```

`named-checkconf` no dona cap error, i les dues zones es carreguen amb el serial `2026112401` i surt `OK`.

### 2. Estat del servei

![named actiu i escoltant al port 53](./captures/captura-03.png)

```bash
systemctl status named --no-pager | head -12
sudo ss -tulnp | grep ':53 '
```

`named` està `active (running)` i escolta al port 53, en UDP i en TCP, a `127.0.0.1` i a `192.168.56.10`. El `systemd-resolved` local fa servir `127.0.0.53` i `127.0.0.54`, així que no hi ha conflicte.

### 3. DNS del client

![Configuració DNS del client](./captures/captura-04.png)

```bash
C=$(nmcli -g UUID,DEVICE con show | grep enp0s8 | cut -d: -f1)
nmcli con mod $C ipv4.method manual ipv4.addresses 192.168.56.11/24 ipv4.dns 192.168.56.10 ipv4.dns-search digicore-17.test ipv4.ignore-auto-dns yes
nmcli con up $C
resolvectl dns
resolvectl domain
```

Al Zorin, la interfície `enp0s8` té la IP `192.168.56.11` i fa servir el DNS `192.168.56.10`, amb el domini de cerca `digicore-17.test`. La interfície NAT (`enp0s3`) continua amb els DNS de la xarxa (`172.0.2.201` i `172.0.2.200`).

### 4. Consulta enviada explícitament al meu DNS

![dig @192.168.56.10 www.digicore-17.test](./captures/captura-05.png)

```bash
dig @192.168.56.10 www.digicore-17.test
```

- **Servidor consultat:** `SERVER: 192.168.56.10#53`, és a dir, el meu servidor.
- **Resposta:** `www` és un `CNAME` de `servidor.digicore-17.test`, que té l'`A` `192.168.56.10`.
- **Flag `aa`:** la resposta és autoritativa perquè el meu servidor és el responsable de la zona.

### 5. Consultes amb la configuració per defecte del client (A, CNAME i PTR)

![Consultes A, CNAME i PTR](./captures/captura-06.png)

```bash
dig +noall +answer servidor.digicore-17.test
dig +noall +answer www.digicore-17.test CNAME
dig +noall +answer -x 192.168.56.10
dig +noall +answer -x 192.168.56.11
resolvectl query client.digicore-17.test
```

Aquestes consultes no porten `@`, i per tant fan servir el DNS que té configurat el client. `resolvectl` confirma que la resposta arriba per l'enllaç `enp0s8`, és a dir, del meu servidor. Que una pàgina carregui al navegador no demostra res, perquè podria haver respost el DNS de la xarxa NAT.

### 6. Consulta externa

![dig @192.168.56.10 google.com](./captures/captura-07.png)

```bash
dig @192.168.56.10 google.com
```

El meu servidor també resol noms d'Internet, perquè fa servir els *forwarders*. Aquesta resposta no porta la flag `aa`, perquè el meu servidor no és l'autoritat de `google.com`. Surt `forcesafesearch.google.com` perquè la xarxa de l'institut intercepta les consultes DNS cap a fora (vegeu les incidències).

### 7. Actualització de la zona

![Canvi de serial i registre nou](./captures/captura-08.png)

```bash
sudo sed -i 's/2026112401/2026112402/' /etc/bind/db.digicore-17.test
echo 'proves    IN    A    192.168.56.12' | sudo tee -a /etc/bind/db.digicore-17.test > /dev/null
sudo named-checkzone digicore-17.test /etc/bind/db.digicore-17.test
sudo rndc reload digicore-17.test
```

Abans del canvi, el serial era `2026112401` i `proves` no existia. Després de recarregar la zona, el serial és `2026112402` i `proves` respon `192.168.56.12`. Cal augmentar el serial perquè el secundari detecti que hi ha una versió nova i es descarregui la zona.

> ⚠️ **Pendent amb el company:** comprovar al servidor del Jordi que arriba el serial nou (`dig @IP_JORDI digicore-17.test SOA`) i veure la transferència als logs (`journalctl -u named | grep transfer`).

---

## Taula de comprovacions

| Comanda | Esperat | Obtingut | Conclusió |
|---|---|---|---|
| `named-checkconf` | Sense errors | Sense errors | ✅ Sintaxi correcta |
| `named-checkzone digicore-17.test ...` | `OK` | `loaded serial 2026112401` / `OK` | ✅ Zona directa correcta |
| `named-checkzone 56.168.192.in-addr.arpa ...` | `OK` | `loaded serial 2026112401` / `OK` | ✅ Zona inversa correcta |
| `systemctl status named` | `active (running)` | `active (running)` | ✅ Servei funcionant |
| `ss -tulnp \| grep :53` | `named` a UDP i TCP 53 | UDP i TCP a `192.168.56.10` i `127.0.0.1` | ✅ Escolta al port 53 |
| `dig @192.168.56.10 www.digicore-17.test` | CNAME + A, flag `aa` | CNAME `servidor` + A `192.168.56.10`, `aa` | ✅ Resposta autoritativa |
| `dig servidor.digicore-17.test` | A `192.168.56.10` | A `192.168.56.10` | ✅ Registre A |
| `dig www.digicore-17.test CNAME` | `servidor.digicore-17.test.` | `servidor.digicore-17.test.` | ✅ Registre CNAME |
| `dig -x 192.168.56.10` | `ns1.digicore-17.test.` | `ns1.digicore-17.test.` | ✅ Registre PTR |
| `dig -x 192.168.56.11` | `client.digicore-17.test.` | `client.digicore-17.test.` | ✅ Registre PTR |
| `dig @192.168.56.10 google.com` | IP de Google, sense `aa` | `forcesafesearch.google.com` → `216.239.38.120` | ✅ Consulta externa (filtrada per l'institut) |
| `dig ... SOA` després del canvi | Serial `2026112402` | `2026112402` | ✅ Zona actualitzada |
| `dig proves.digicore-17.test` | `192.168.56.12` | `192.168.56.12` | ✅ Registre nou |
| `dig @IP_JORDI digicore-17.test SOA` | Serial `2026112402` | ⟨pendent⟩ | ⏳ Transferència pendent |

---

## Incidències

### 1. La IP de l'adaptador `enp0s8` era d'una pràctica anterior

- **Símptoma:** el servidor tenia `192.169.17.1/24` a `enp0s8`, i la MV no tenia cap adaptador només amfitrió.
- **Hipòtesi:** la IP era d'una pràctica anterior i no era de la xarxa només amfitrió (`192.168.56.0/24`), i per tant el PC i el client no hi podrien arribar.
- **Prova:** `ip -br a` i `sudo cat /etc/netplan/50-cloud-init.yaml` al servidor.
- **Resultat:** la IP no era de la xarxa `192.168.56.0/24`.
- **Solució:** afegir l'adaptador 2 (només amfitrió) a VirtualBox, canviar la IP a `192.168.56.10/24` al netplan i fer `sudo netplan apply`.
- **Comprovació final:** `ping 192.168.56.10` des del PC respon, i el client consulta el DNS sense problemes.

### 2. La consulta de `google.com` retorna `forcesafesearch.google.com`

- **Símptoma:** en lloc de la IP normal de Google surt un `CNAME` cap a `forcesafesearch.google.com`.
- **Hipòtesi:** la xarxa de l'institut intercepta les consultes que surten cap a `8.8.8.8`.
- **Prova:** `dig @192.168.56.10 google.com` des del client i des del servidor.
- **Resultat:** sempre surt el mateix `CNAME`, encara que el *forwarder* sigui `8.8.8.8`.
- **Solució:** no cal canviar res. El meu servidor resol bé les consultes externes; és el filtre de l'institut el que canvia la resposta.
- **Comprovació final:** la consulta retorna `NOERROR` i una IP vàlida.

### 3. El nom de la connexió del client té accents

- **Símptoma:** la connexió del Zorin es diu `Conexión cableada 2` i costa escriure-la a `nmcli`.
- **Solució:** fer servir l'UUID de la connexió (`nmcli -g UUID,DEVICE con show`) en lloc del nom.
- **Comprovació final:** `nmcli con up` diu `Conexión activada con éxito` i `resolvectl dns` mostra `192.168.56.10`.

### Comprovacions preventives

Abans de reiniciar BIND sempre he fet `named-checkconf` i `named-checkzone`, i he guardat còpies dels fitxers originals (`named.conf.options.orig` i `named.conf.local.orig`).

---

## Com configurar el DNS d'un client i fer una consulta bàsica

1. Posa la IP del servidor DNS (`192.168.56.10`) a la connexió del client. A Zorin/Ubuntu es fa amb `nmcli con mod <connexió> ipv4.dns 192.168.56.10` i `nmcli con up <connexió>`.
2. Comprova que el client el fa servir amb `resolvectl dns`.
3. Fes una consulta: `dig www.digicore-17.test`. A la línia `SERVER:` es veu quin servidor ha respost, i a l'`ANSWER SECTION`, la IP.

---

## Conclusions

He muntat un DNS primari amb BIND9 que resol la zona directa i la inversa del domini `digicore-17.test`, i que també fa de DNS recursiu per a Internet amb *forwarders*. El més important és validar sempre amb `named-checkconf` i `named-checkzone` abans de reiniciar, i augmentar el serial a cada canvi perquè el secundari s'actualitzi. Per saber quin servidor ha respost de veritat cal mirar el `SERVER:` del `dig`, no el navegador. Queda pendent la transferència de zona amb el company.

---

## Contribució i company

- **Company de transferència:** Jordi Evstegneev. ⟨domini i IP del seu servidor⟩
- **La meva part:** instal·lació i configuració del meu servidor BIND9 (zona directa i inversa), la configuració del client Zorin, les proves i aquesta documentació.

## Fonts

- Documentació de BIND 9: https://bind9.readthedocs.io/
- Ubuntu Server, guia de DNS: https://documentation.ubuntu.com/server/how-to/networking/install-dns/
- `man named.conf`, `man named-checkzone`, `man dig`

## Declaració d'ús d'IA

He fet servir Claude (assistent d'IA) com a suport per preparar la configuració i redactar la documentació. He revisat els resultats a les captures.
