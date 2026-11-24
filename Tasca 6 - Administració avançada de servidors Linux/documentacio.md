# Pràctica DNS: consultes amb nslookup i mDNS

**Eines:** `nslookup` (paquet `dnsutils`) i Avahi (mDNS)
**Sistema:** Ubuntu Server 24.04 (host `server`, IP `10.0.2.4`) + Zorin OS (host `serginovell-VirtualBox`, IP `10.0.2.15`) en VirtualBox
**Data:** 23/11/2026

---

## 0. Preparació de l'entorn

Les dues màquines virtuals estan a la mateixa **Xarxa NAT** (`NatNetwork`, 10.0.2.0/24). Així tenen internet i es veuen entre elles.

```bash
sudo apt update && sudo apt install -y -qq dnsutils
```

Instal·la el paquet `dnsutils`, que conté `nslookup`.

---

## 1. IP de www.xtec.cat (resposta no autoritativa)

![nslookup de www.xtec.cat](./img/captura-01.png)

```bash
nslookup www.xtec.cat
```

Consulta la IP de `www.xtec.cat` al servidor DNS per defecte.

**Anàlisi:**
- **Servidor que respon:** `127.0.0.53`, el resolver local de l'Ubuntu (systemd-resolved).
- **IP de www.xtec.cat:** `83.247.151.214`.
- **No autoritativa:** surt `Non-authoritative answer` perquè la resposta no la dona el servidor responsable de `xtec.cat`, sinó un servidor que l'ha preguntada a un altre o la tenia a la memòria cau.

---

## 2. Servidors de noms (NS) de upf.edu amb el DNS de Google

![NS de upf.edu](./img/captura-02.png)

```bash
nslookup -type=NS upf.edu 8.8.8.8
```

Demana els registres NS de `upf.edu` al servidor de Google `8.8.8.8`.

**Anàlisi:** els servidors de noms autoritatius de la UPF són:

| Servidor de noms |
|---|
| `ns1.upf.edu` |
| `ns2.upf.edu` |
| `ns3.upf.edu` |
| `ns6.upf.edu` |

---

## 3. Consulta a un servidor de noms de la UPF (resposta autoritativa)

![nslookup a ns1.upf.edu](./img/captura-03.png)

```bash
nslookup www.upf.edu ns1.upf.edu
```

Pregunta per `www.upf.edu` directament a `ns1.upf.edu` (`84.89.128.12`).

**Anàlisi:**
- Ara el `Server:` és `ns1.upf.edu` i **ja no surt** `Non-authoritative answer`: la resposta és autoritativa perquè la dona el servidor que gestiona el domini `upf.edu`.
- La resposta és un àlies (CNAME): `www.upf.edu` → `www.upf.edu.cdn.cloudflare.net`. La web de la UPF està darrere de Cloudflare.
- Després, `nslookup` intenta resoldre el nom de Cloudflare al mateix `ns1.upf.edu` i surt `REFUSED`, perquè aquest domini no és de la UPF.

---

## 4. Servidors de correu (MX) de upf.edu

![MX de upf.edu](./img/captura-04.png)

```bash
nslookup -type=MX upf.edu
```

Mostra els servidors de correu del domini `upf.edu`.

**Anàlisi:** el correu de la UPF el gestiona Google. El número és la prioritat: com més baix, abans s'intenta.

| Prioritat | Servidor de correu |
|---|---|
| 1 | `ASPMX.L.GOOGLE.COM` |
| 5 | `ALT1.ASPMX.L.GOOGLE.COM` |
| 5 | `ALT2.ASPMX.L.GOOGLE.COM` |
| 10 | `ALT3.ASPMX.L.GOOGLE.COM` |
| 10 | `ALT4.ASPMX.L.GOOGLE.COM` |

---

## 5. El servidor de la UPF no respon per escolapia.cat

![Consulta refusada](./img/captura-05.png)

```bash
nslookup escolapia.cat ns1.upf.edu
```

Pregunta per `escolapia.cat` al servidor de noms de la UPF.

**Anàlisi:** surt `** server can't find escolapia.cat: REFUSED`. El servidor de la UPF només respon dels seus dominis i no fa consultes recursives per a altres, per això rebutja la consulta.

---

## 6. Registre SOA de escolapia.cat

![SOA de escolapia.cat](./img/captura-06.png)

```bash
nslookup -type=SOA escolapia.cat
```

Mostra el registre SOA (inici d'autoritat) del domini `escolapia.cat`.

**Anàlisi:**
- **origin:** `dns1.nominalia.com`, el servidor de noms principal del domini.
- **mail addr:** `root.dns1.nominalia.com`, que vol dir `root@dns1.nominalia.com` (el primer `.` fa de `@`).
- **serial:** `1793976590`, la versió de la zona.
- **refresh / retry / expire / minimum:** `86400` / `7200` / `2592000` / `300` segons.

---

## 7. Consulta mDNS entre dues màquines virtuals

Al Zorin, l'`avahi-daemon` ja estava actiu. El nom de la màquina és `serginovell-VirtualBox`:

```bash
hostname
systemctl is-active avahi-daemon
```

A l'Ubuntu Server s'instal·la Avahi:

```bash
sudo apt install -y -qq avahi-daemon avahi-utils libnss-mdns
```

![Consulta mDNS al Zorin](./img/captura-07.png)

```bash
avahi-resolve -4 -n serginovell-VirtualBox.local
ping -c 3 serginovell-VirtualBox.local
```

`avahi-resolve` troba la IP del Zorin pel nom `.local` (`-4` demana només la IPv4) i el `ping` comprova que respon.

**Anàlisi:** el nom `serginovell-VirtualBox.local` es resol a `10.0.2.15` i el ping arriba amb 0% de pèrdua. Tot això sense cap servidor DNS: l'Ubuntu ho pregunta per multicast a la xarxa local i el Zorin respon amb la seva IP.
