# Guia pas a pas: servidor DNS amb BIND9 (digicore-17.test)

Cada pas indica la comanda i què has de capturar. Les IP són les del meu escenari; si el profe us en dona unes altres, canvia-les a tots els fitxers.

> Maximitza la finestra de la MV abans de fer les captures. Si una captura no hi cap, parteix-la en dues (`captura-XXa.png` i `captura-XXb.png`). Les captures van a la carpeta `captures/`.

**Escenari:**

| Equip | SO | Adaptador | IP | Funció |
|---|---|---|---|---|
| UbuntuServer M.Z (`server`) | Ubuntu Server 24.04 | Només amfitrió (`enp0s8`) | `192.168.56.10/24` | DNS primari `ns1.digicore-17.test` |
| Zorin C.F | Zorin OS | Només amfitrió | `192.168.56.11/24` | Client |
| Servidor del company | Ubuntu Server | — | ⟨IP del company⟩ | DNS secundari |

---

## Pas previ. Instal·lar BIND9

```bash
sudo apt update -qq
sudo apt install -y -qq bind9 bind9-utils dnsutils
```

## 1. Anotar l'adreçament

```bash
clear
hostname
ip -br a
ip route | head -2
resolvectl dns | head -3
```

📸 **Captura (`captura-01.png`):** el nom `server`, `enp0s8` amb `192.168.56.10/24`, la ruta per defecte i els DNS de la xarxa NAT.

## 2. Configurar BIND9 com a DNS primari

Fes una còpia dels originals:

```bash
sudo cp /etc/bind/named.conf.options /etc/bind/named.conf.options.orig
sudo cp /etc/bind/named.conf.local /etc/bind/named.conf.local.orig
```

Escriu els quatre fitxers de la carpeta `config/` (`sudo nano /etc/bind/<fitxer>`):

- `/etc/bind/named.conf.options`: qui pot consultar i els reenviadors per a les consultes externes.
- `/etc/bind/named.conf.local`: les zones directa i inversa.
- `/etc/bind/db.digicore-17.test`: zona directa (A, NS i CNAME).
- `/etc/bind/db.192.168.56`: zona inversa (PTR).

## 3. Zona secundària del company

Afegeix al `named.conf.local` del teu servidor la zona del company (descomenta el bloc del final i posa-hi el seu domini i la seva IP):

```text
zone "digicore-XX.test" {
    type slave;
    file "/var/cache/bind/db.digicore-XX.test";
    masters { IP_SERVIDOR_COMPANY; };
};
```

I al teu primari, canvia `allow-transfer { none; };` per `allow-transfer { IP_SERVIDOR_COMPANY; };`.

- **On guarda BIND les zones secundàries a Ubuntu?** A `/var/cache/bind/`. El servei `named` s'executa com a usuari `bind`, i només pot escriure en aquesta carpeta (a `/etc/bind/` no hi té permís d'escriptura).
- La transferència de zona fa servir el port **TCP 53**.

## 4. Validar abans de reiniciar

```bash
clear
sudo named-checkconf && echo 'named-checkconf: OK'
sudo named-checkzone digicore-17.test /etc/bind/db.digicore-17.test
sudo named-checkzone 56.168.192.in-addr.arpa /etc/bind/db.192.168.56
```

📸 **Captura (`captura-02.png`):** `named-checkconf: OK` i les dues zones amb `loaded serial 2026112401` i `OK`.

**Si falla:** `named-checkzone` diu la línia de l'error. Normalment és un punt que falta al final d'un nom (`ns1.digicore-17.test.`).

Reinicia i comprova el servei:

```bash
sudo systemctl enable named
sudo systemctl restart named
clear
systemctl status named --no-pager | head -12
sudo ss -tulnp | grep ':53 '
dig +short @192.168.56.10 www.digicore-17.test
dig +short @192.168.56.10 google.com
```

📸 **Captura (`captura-03.png`):** `active (running)`, `named` escoltant al port 53 (UDP i TCP) a `192.168.56.10`, i les dues respostes.

## 5. Configurar el DNS del client i fer consultes

Al client Zorin, obre un terminal (`Ctrl` + `Alt` + `T`). Busca la connexió de l'adaptador només amfitrió (`enp0s8`) i posa-li la IP fixa i el DNS. Amb la sessió gràfica oberta, `nmcli` no necessita `sudo`:

```bash
nmcli -t -f NAME,DEVICE con show
C=$(nmcli -g UUID,DEVICE con show | grep enp0s8 | cut -d: -f1)
nmcli con mod $C ipv4.method manual ipv4.addresses 192.168.56.11/24 ipv4.dns 192.168.56.10 ipv4.dns-search digicore-17.test ipv4.ignore-auto-dns yes
nmcli con up $C
clear
ip -br a
resolvectl dns
resolvectl domain
```

📸 **Captura (`captura-04.png`):** `enp0s8` amb `192.168.56.11/24`, el DNS `192.168.56.10` i el domini `digicore-17.test` a `Link 3 (enp0s8)`.

**Si falla:** si el nom de la connexió té accents (`Conexión cableada 2`), fes servir l'UUID com a la comanda de dalt.

Consulta enviada explícitament al teu DNS:

```bash
clear
dig @192.168.56.10 www.digicore-17.test
```

📸 **Captura (`captura-05.png`):** `status: NOERROR`, la flag `aa` (resposta autoritativa), el `CNAME` cap a `servidor` i l'`A` amb `192.168.56.10`, i `SERVER: 192.168.56.10#53`.

## 6. Consultes A, CNAME, PTR i externa

Consulta amb la configuració per defecte del client (sense `@`):

```bash
clear
dig +noall +answer servidor.digicore-17.test
dig +noall +answer www.digicore-17.test CNAME
dig +noall +answer -x 192.168.56.10
dig +noall +answer -x 192.168.56.11
```

📸 **Captura (`captura-06.png`):** les respostes A, CNAME i les dues PTR.

```bash
clear
dig @192.168.56.10 google.com
```

📸 **Captura (`captura-07.png`):** resposta amb IP de Google, sense la flag `aa` (no som autoritatius) i `SERVER: 192.168.56.10#53`.

## 7. Prova d'actualització de la zona

Mira l'estat d'abans, afegeix un registre nou, **augmenta el serial** (`2026112401` → `2026112402`) i recarrega la zona. Tot a la mateixa pantalla:

```bash
clear
dig +short @192.168.56.10 digicore-17.test SOA
dig +short @192.168.56.10 proves.digicore-17.test
echo '--- canvi ---'
sudo sed -i 's/2026112401/2026112402/' /etc/bind/db.digicore-17.test
echo 'proves    IN    A    192.168.56.12' | sudo tee -a /etc/bind/db.digicore-17.test > /dev/null
sudo named-checkzone digicore-17.test /etc/bind/db.digicore-17.test
sudo rndc reload digicore-17.test
dig +short @192.168.56.10 digicore-17.test SOA
dig +short @192.168.56.10 proves.digicore-17.test
```

📸 **Captura (`captura-08.png`):** abans, el serial `2026112401` i cap resposta per a `proves`; després, `zone reload queued`, el serial `2026112402` i `192.168.56.12`.

**Si falla:** si oblides augmentar el serial, el secundari no es descarrega la zona nova, perquè compara els serials.

**Amb el company:** quan tingueu la zona secundària, després del `rndc reload` el primari avisa el secundari (NOTIFY). Al servidor del company comprova-ho amb `dig @IP_COMPANY digicore-17.test SOA` (ha de sortir el serial nou) i `sudo journalctl -u named | grep transfer`.

## 8. Incidències

Documenta cada incidència amb: símptoma, hipòtesi, prova, resultat, solució i comprovació final.

---

## Taula resum de captures

| # | Què capturar | Criteri que demostra | Fitxer |
|---|---|---|---|
| 1 | Adreçament del servidor | Adreçament anotat | `captura-01.png` |
| 2 | `named-checkconf` i `named-checkzone` | Validació abans de reiniciar | `captura-02.png` |
| 3 | `named` actiu i port 53 | Estat del servei | `captura-03.png` |
| 4 | DNS del client | Client configurat | `captura-04.png` |
| 5 | `dig @192.168.56.10 www...` | Consulta explícita al nostre DNS | `captura-05.png` |
| 6 | A, CNAME i PTR | Consultes A, CNAME i PTR | `captura-06.png` |
| 7 | `dig google.com` | Consulta externa | `captura-07.png` |
| 8 | Serial nou i registre nou | Actualització de la zona | `captura-08.png` |
