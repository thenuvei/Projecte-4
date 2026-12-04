# Tasca 7 - Monitorització de servidors Linux: dossier tècnic

**Alumne:** Sergi Novell Valls
**Servidor:** Ubuntu Server 24.04 en VirtualBox (MV `UbuntuServer M.Z 1`, host `server`)
**Gestor web:** Cockpit
**Data:** 04/12/2026

[Enunciat original](https://github.com/SMX-SOX/activitats/blob/main/nf1-Linux/UD5/AA2-monitoritzaci%C3%B3.md)

---

## 0. Preparació de l'entorn

```bash
sudo apt update
sudo apt install -y btop ncdu sysstat openssh-server cockpit
sudo systemctl enable --now ssh cockpit.socket
```

He instal·lat les eines que no venien amb el sistema (`btop`, `ncdu` i `iostat`, que és al paquet `sysstat`), el servidor SSH per a la prova dels registres i el gestor web Cockpit. `htop`, `lshw` i `dmidecode` ja hi eren.

La MV té l'adaptador 1 en NAT i l'adaptador 2 en una xarxa interna (`192.168.50.10`). Per entrar des del PC sense canviar la xarxa, he afegit dues redireccions de port a l'adaptador NAT de VirtualBox:

| Nom | Port del PC | Port de la MV | Per a què |
|---|---|---|---|
| cockpit | `127.0.0.1:9090` | 9090 | Entrar a Cockpit des del navegador |
| ssh | `127.0.0.1:2222` | 22 | Provar un accés SSH des del PC |

---

## Part 1. Característiques de les eines de monitorització

### 1.1 Informació del maquinari: `dmidecode`, `lshw` i `lscpu`

![dmidecode i lscpu](./img/captura-01.png)

```bash
sudo dmidecode -t system | grep -E 'Manufacturer|Product|Version|UUID|Family'
lscpu | grep -E 'Architecture|Model name|CPU\(s\)|Thread|Core|Socket|Virtualization|L2|L3'
```

- `dmidecode` llegeix la informació de la BIOS/DMI. Aquí diu que el "maquinari" és una **VirtualBox** d'`innotek GmbH`, perquè és una màquina virtual.
- `lscpu` mostra el processador: arquitectura `x86_64`, **1 CPU** (`Intel Core Ultra 5 235`), 1 nucli i 1 fil, virtualització completa (`full`), 3 MiB de cau L2 i 24 MiB de L3.

![lshw -short](./img/captura-02.png)

```bash
sudo lshw -short
```

`lshw` fa un inventari de tot el maquinari: 4 GiB de memòria, el processador, les dues targetes de xarxa (`enp0s3` i `enp0s8`, Intel 82540EM), el controlador SATA i el disc `/dev/sda` de 10 GB amb dues particions (`/dev/sda1` d'arrencada i `/dev/sda2` en EXT4).

| Eina | Què mostra |
|---|---|
| `dmidecode` | Fabricant, model i número de sèrie de la placa/BIOS (o de la MV) |
| `lshw` | Inventari complet: CPU, memòria, discos, xarxa, USB… |
| `lscpu` | Detall del processador: nuclis, fils, caus i virtualització |

### 1.2 Processos i memòria: `top`, `htop`, `free`, `vmstat` i `btop`

![top](./img/captura-03.png)

```bash
top -b -n 1 | head -20
```

`top` mostra els processos en temps real. A dalt hi ha el resum: el servidor porta 5 minuts encès, la càrrega és `0,08 / 0,13 / 0,05`, hi ha 103 tasques (1 en execució) i la CPU està gairebé tota lliure (`90 id`). De memòria hi ha 3.916 MiB en total i se'n fan servir 400.

![htop](./img/captura-04.png)

```bash
htop
```

`htop` dona la mateixa informació que `top`, però més visual: barres de colors per a la CPU i la memòria, la llista de processos amb el ratolí i les tecles `F` a sota per buscar, filtrar, ordenar o matar processos (`F9`).

![free i vmstat](./img/captura-05.png)

```bash
free -h
vmstat 1 5
```

- `free -h` resumeix la memòria: 3,8 GiB en total, 399 MiB fets servir, 727 MiB en memòria cau i 3,4 GiB disponibles. No hi ha swap.
- `vmstat 1 5` fa 5 mesures, una per segon. Es veuen els processos en cua (`r`), la memòria lliure, l'entrada/sortida de disc (`bi`, `bo`) i la CPU. La primera línia és la mitjana des de l'arrencada; a les altres la CPU està al 99-100 % lliure (`id`).
- **Diferència:** `free` és una foto de la memòria en aquell moment, i `vmstat` fa mesures repetides de memòria, CPU, disc i processos per veure'n l'evolució.

![btop](./img/captura-06.png)

```bash
btop
```

`btop` és la versió més moderna. En una sola pantalla mostra la CPU, la memòria, el disc, la xarxa i els processos, amb gràfics. **Diferències amb `top` i `htop`:** té gràfics de l'evolució, mostra també el disc i la xarxa, i es pot fer servir amb el ratolí.

![Monitorització a Cockpit](./img/captura-07.png)

```text
https://localhost:9090/metrics
```

A **Cockpit → Visión global → Métricas** es veuen la CPU (8 %), la memòria (3,61 GB disponibles), el disc i la xarxa per interfície, i quins serveis en fan més ús.

**Cockpit comparat amb les eines de terminal:**

| | Eines de terminal | Cockpit |
|---|---|---|
| Accés | Cal connectar-se al servidor | Des del navegador del PC |
| Detall | Molt detallat (`lshw`, `iostat`…) | Un resum fàcil de llegir |
| Històric | Només el moment (`top`) o poques mostres (`vmstat`) | Fa històric si s'instal·la `cockpit-pcp` (ara no hi és) |
| Ús | Cal saber les comandes | Clicant |

### 1.3 Xarxa: `ip addr` i `ss`

![ip i ss](./img/captura-08.png)

```bash
ip -br a
ip route
sudo ss -tulpn
```

- `ip` mostra les interfícies: `enp0s3` amb `10.0.2.15` (NAT) i `enp0s8` amb `192.168.50.10` (xarxa interna). La ruta per defecte surt per `10.0.2.2`.
- `ss -tulpn` llista els sockets TCP i UDP que escolten, amb el procés que els fa servir.

**Ports en escolta:**

| Port | Protocol | Servei |
|---|---|---|
| 22 | TCP | `sshd` (SSH) |
| 9090 | TCP | Cockpit (`systemd` l'activa quan algú s'hi connecta) |
| 53 | TCP/UDP | `systemd-resolved`, només a `127.0.0.53` i `127.0.0.54` (DNS local) |
| 68 | UDP | Client DHCP de `systemd-networkd` a `enp0s3` |

---

## Part 2. Emmagatzematge i entrada/sortida

### 2.1 Espai en disc: `df`, `du` i `ncdu`

![df i du](./img/captura-09.png)

```bash
df -h -x tmpfs -x devtmpfs -x efivarfs
sudo du -sh /var/log
```

- `df -h` mostra l'espai de cada sistema de fitxers: `/dev/sda2` (l'arrel `/`) té 9,8 GB, en fa servir 3,4 GB (37 %) i en queden 5,9 GB lliures.
- `du -sh /var/log` diu quant ocupa una carpeta: els registres ocupen **140 MB**.

![ncdu](./img/captura-10.png)

```bash
sudo ncdu /var
```

`ncdu` explora les carpetes amb les fletxes i les ordena per mida. A `/var` (574,6 MiB en total) el que ocupa més és `/var/lib` (270,9 MiB), després `/var/cache` (163 MiB) i `/var/log` (139,6 MiB). Serveix per trobar ràpidament què omple el disc.

### 2.2 Rendiment del disc: `iostat`

![iostat](./img/captura-11.png)

```bash
iostat -xz 1 3
```

La primera mostra és la mitjana des de l'arrencada; les altres, cada segon (amb `-z` s'amaguen els dispositius sense activitat). Per al disc `sda`:

| Camp | Valor | Què vol dir |
|---|---|---|
| `r/s` / `w/s` | 33,66 / 19,41 | Lectures i escriptures per segon |
| `rkB/s` / `wkB/s` | 1.420 / 1.336 | Kilobytes llegits i escrits per segon |
| `r_await` / `w_await` | 0,66 / 1,80 ms | Temps mitjà d'espera de cada lectura/escriptura |
| `%util` | 4,16 % | Temps que el disc ha estat ocupat |

El disc està molt poc ocupat (4 %) i els temps d'espera són de menys de 2 ms: **no hi ha cap problema de rendiment**. Hi hauria un problema si `%util` s'apropés al 100 % o si `await` pugés molt.

---

## Part 3. Registres (logs)

### 3.1 `journalctl`

![journalctl](./img/captura-12.png)

```bash
journalctl -n 22 --no-pager
```

`journalctl` llegeix el diari de `systemd`, on es guarden els missatges del sistema i dels serveis. Amb `-n 22` es veuen les 22 últimes línies. Hi surten, per exemple, totes les comandes que he executat amb `sudo` en aquesta pràctica (`dmidecode`, `lshw`, `ss`, `du`, `ncdu`), amb l'usuari que les ha fet i quan: el registre també serveix per auditar qui fa canvis al servidor.

### 3.2 Seguiment en directe i intent d'accés SSH fallit

![journalctl -f amb l'intent fallit](./img/captura-13.png)

Al servidor:

```bash
sudo journalctl -f -u ssh
```

Des del PC (una altra màquina), un intent d'entrar amb un usuari que no existeix:

```powershell
ssh -p 2222 -o BatchMode=yes usuarifals@127.0.0.1
```

`journalctl -f` va mostrant les línies noves a mesura que arriben. En el moment de l'intent apareixen dues línies noves de `sshd`:

```text
Invalid user usuarifals from 10.0.2.2 port 58116
Connection reset by invalid user usuarifals 10.0.2.2 port 58116 [preauth]
```

L'adreça `10.0.2.2` és la passarel·la del NAT de VirtualBox, és a dir, el PC amfitrió.

### 3.3 Registre d'un servei i errors

![journalctl -u ssh i -p err](./img/captura-14.png)

```bash
journalctl -u ssh --since '-30 min' --no-pager
journalctl -p err -b --no-pager
```

- `-u ssh` filtra només el servei SSH: s'hi veu com arrenca i l'intent fallit.
- `-p err -b` mostra només els errors des de l'última arrencada. N'hi ha dos tipus, i cap no és greu:
  - `vmwgfx … unsupported hypervisor`: l'adaptador de vídeo virtual no és el recomanat per VirtualBox.
  - `PAM unable to dlopen(pam_lastlog.so)`: la configuració d'inici de sessió fa referència a un mòdul que ja no existeix a Ubuntu 24.04.

### 3.4 Registres a Cockpit

![Registres d'SSH a Cockpit](./img/captura-15.png)

A **Cockpit → Registros** es poden filtrar els registres sense escriure comandes: per **prioritat** (Informativo y superior), per **identificador** o servei (`service:ssh.service`) i per **temps** (`since:-1d`, l'últim dia).

![Intents d'accés fallits a Cockpit](./img/captura-16.png)

Escrivint `invalid user` al quadre **Filtros** surten només els intents d'accés amb un usuari inexistent: les dues línies de l'intent `usuarifals` des de `10.0.2.2` a les 17:29.

---

## Part 4. Automatització amb `cron`

![crontab](./img/captura-17.png)

```bash
sudo crontab -e
```

Línia afegida al `crontab` de root:

```text
0 20 * * * apt update && apt upgrade -y
```

| Camp | Valor | Significat |
|---|---|---|
| Minut | `0` | Al minut 0 |
| Hora | `20` | A les 20 h |
| Dia del mes | `*` | Cada dia |
| Mes | `*` | Cada mes |
| Dia de la setmana | `*` | Tots els dies de la setmana |

```bash
sudo crontab -l
systemctl is-active cron
```

`crontab -l` confirma que la tasca s'ha desat, i el servei `cron` està `active`, així que cada dia a les 20:00 el servidor actualitzarà la llista de paquets i els instal·larà. La tasca va al `crontab` de **root** perquè `apt` necessita permisos d'administrador.

### Verificació del funcionament

Per no haver d'esperar fins a les 20:00, he canviat temporalment l'hora de la tasca perquè s'executés al cap de dos minuts (18:02), i després l'he tornada a posar a les 20:00.

```bash
T=$(date -d '+2 min' '+%M %H')
(sudo crontab -l | grep -v 'apt update'; echo "$T * * * apt update && apt upgrade -y") | sudo crontab -
```

![Execució de la tasca cron i tornada a les 20:00](./img/captura-18.png)

```bash
journalctl -u cron --since '-20 min' --no-pager | grep CMD
grep -E 'Start-Date|Commandline|End-Date' /var/log/apt/history.log | tail -3
(sudo crontab -l | grep -v 'apt update'; echo '0 20 * * * apt update && apt upgrade -y') | sudo crontab -
sudo crontab -l
```

**Resultat:**
- El registre de `cron` mostra `18:02:01 … CRON[1001]: (root) CMD (apt update && apt upgrade -y)`: a l'hora programada, `cron` ha executat la tasca com a root.
- L'historial d'`apt` mostra un `Start-Date: 2026-12-04 18:02:51` amb `Commandline: apt upgrade -y`: després de l'`apt update`, l'actualització ha començat de veritat i ha instal·lat les versions noves dels paquets.
- `crontab -l` torna a mostrar la línia original, `0 20 * * *`, així que la tasca queda programada cada dia a les 20:00.

---

## Problemes trobats

| Problema | Solució |
|---|---|
| `btop`, `ncdu`, `iostat`, SSH i Cockpit no estaven instal·lats | Instal·lar-los amb `apt` (`iostat` és al paquet `sysstat`) |
| La MV no té adaptador només amfitrió i el PC no hi arribava | Redireccions de port a l'adaptador NAT (9090 per a Cockpit i 2222 per a SSH) |
| Cockpit diu que falta `cockpit-pcp` per a l'històric de mètriques | No cal per a la pràctica: les mètriques en directe funcionen igual |
