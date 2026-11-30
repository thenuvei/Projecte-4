# Pràctica gestors web: instal·lació i ús d'Ajenti a Ubuntu Server

**Alumne:** Sergi Novell
**Gestor gràfic:** Ajenti 2 (port `8000`). El nostre grup és de tres, i per això em toca Ajenti.
**Sistema:** Ubuntu Server 24.04.5 LTS en VirtualBox (host `server`)
**Data:** 30/11/2026

---

## 0. Preparació de l'entorn

| MV | Adaptador 1 | Adaptador 2 |
|---|---|---|
| UbuntuServer M.Z | Xarxa NAT (Internet), `10.0.2.4` | Només amfitrió, `192.168.56.10` |
| PC amfitrió | — | `192.168.56.1` |

### Configuració de la xarxa només amfitrió

![IP de les interfícies de la MV](./img/captura-01.png)

```yaml
network:
  version: 2
  ethernets:
    enp0s3:
      dhcp4: true
    enp0s8:
      addresses:
        - 192.168.56.10/24
```

```bash
sudo netplan apply
sudo cat /etc/netplan/50-cloud-init.yaml
ip -br a
```

He afegit un segon adaptador "només amfitrió" a la MV i he posat la IP `192.168.56.10/24` a `enp0s8` amb netplan. Així el PC pot entrar al servidor des del navegador.

---

## Fase 1. Instal·lació i documentació d'Ajenti

### 1. Instal·lació amb l'script oficial

![Final de l'script d'instal·lació d'Ajenti](./img/captura-02.png)

```bash
curl -fsSL https://raw.githubusercontent.com/ajenti/ajenti/master/scripts/install-venv.sh -o ajenti-install.sh
sudo bash ajenti-install.sh 2>&1 | tee ajenti-install.log | tail -22
```

Faig servir l'script oficial `install-venv.sh`, que és el que recomana la documentació d'Ajenti per a Ubuntu 24.04. Abans d'executar-lo l'he descarregat i l'he mirat. L'script:
- instal·la amb `apt` les dependències de Python (`python3-venv`, `python3-dev`, `build-essential`...)
- crea un entorn virtual de Python a `/opt/ajenti` i hi instal·la Ajenti amb `pip`, amb els plugins Dashboard, File Manager, Notepad, Terminal, Services i Packages
- crea la configuració `/etc/ajenti/config.yml` i un certificat SSL autosignat
- crea el servei `ajenti` de systemd i l'engega

L'script acaba amb `:: Complete` i diu que Ajenti escoltarà a `https://192.168.56.10:8000`, però el servei **no arrenca** (`Job for ajenti.service failed`). Vegeu el pas 2.

### 2. Error: el port 8000 ja estava ocupat

![Error del port 8000 i solució](./img/captura-03.png)

```bash
sudo grep 'Could not bind' /var/log/ajenti/ajenti.log | tail -1
sudo ss -tlnp | grep ':8000'
sudo systemctl disable --now kea-ctrl-agent
sudo systemctl restart ajenti
systemctl is-active kea-ctrl-agent ajenti
sudo ss -tlnp | grep ':8000'
```

Al registre d'Ajenti surt `Could not bind: [Errno 98] Address already in use`: el port 8000 ja el feia servir un altre programa. Amb `ss` es veu que és `kea-ctrl-agent`, l'agent de control del Kea DHCP d'una pràctica anterior. Com que l'enunciat demana el port per defecte, he aturat i inhabilitat `kea-ctrl-agent`, que només serveix per gestionar Kea per API (el servidor DHCP funciona igual). Després `ajenti` queda `active` i escolta al port `8000`.

### 3. Servei funcionant

![Servei ajenti actiu i port 8000](./img/captura-04.png)

```bash
systemctl status ajenti --no-pager | head -9
sudo ss -tlnp | grep ':8000'
sudo grep -A3 'bind:' /etc/ajenti/config.yml
```

`ajenti.service` està `active (running)` i escolta a `0.0.0.0:8000`, és a dir, a totes les interfícies. Ho confirma la configuració de `/etc/ajenti/config.yml` (`host: 0.0.0.0`, `port: 8000`).

### 4. Primer accés des del PC amfitrió

![Pantalla d'inici de sessió d'Ajenti](./img/captura-05.png)

```text
https://192.168.56.10:8000
```

Des del navegador del PC entro a la IP de l'adaptador només amfitrió pel port 8000. El navegador avisa que la connexió no és privada perquè el certificat és autosignat; a **Opcions avançades → Continua** surt la pantalla d'inici de sessió. Ajenti no té usuari propi: s'hi entra amb un usuari del sistema (`serginovell`).

![Dashboard d'Ajenti](./img/captura-06.png)

La pàgina **Dashboard** mostra l'estat del servidor: nom, temps encès (*uptime*), CPU, memòria i càrrega del sistema.

### 5. Com funciona Ajenti i quines funcions té

Ajenti és un panell web fet en Python que treballa directament amb el sistema: el que fas al navegador s'aplica de veritat al servidor. Per a les tasques d'administrador cal **elevar els permisos** (clicar l'usuari de dalt a la dreta → *Elevate* i posar la contrasenya), igual que fer `sudo`. Quan estàs elevat, la icona de l'usuari passa a ser una **R** de root.

| Apartat | Per a què serveix |
|---|---|
| Dashboard | Veure l'estat del servidor (CPU, memòria, càrrega, *uptime*) |
| File Manager | Navegar pels fitxers, crear carpetes i fitxers, pujar-ne |
| Notepad | Editar fitxers de text i de configuració |
| Terminal | Obrir un terminal dins del navegador |
| Services | Engegar, aturar, reiniciar i activar serveis |
| Packages | Instal·lar i actualitzar paquets |
| Plugins | Afegir funcions noves a Ajenti |

#### 5.1 Aturar un servei (Services)

![Servei cron aturat des d'Ajenti](./img/captura-07.png)

A **Services** he filtrat `cron` i l'he aturat amb el botó **■**. La icona passa de verd a taronja, que vol dir que el servei està aturat. Després l'he tornat a engegar amb el botó **▶**.

#### 5.2 Crear una carpeta (File Manager)

![Carpeta prova-ajenti creada amb el File Manager](./img/captura-08.png)

Al **File Manager** he anat a `/home/serginovell` i, amb **New directory**, he creat la carpeta `prova-ajenti`.

#### 5.3 Comprovació des del terminal

![Comprovació del servei cron i de la carpeta](./img/captura-09.png)

```bash
systemctl is-active cron
journalctl -u cron --since '-40 min' --no-pager | grep -E 'Stopp|Started' | tail -3
ls -ld /home/serginovell/prova-ajenti
```

- `cron` surt `inactive`, i el registre mostra que es va aturar a les 15:28:11, que és quan el vaig parar des d'Ajenti.
- La carpeta `prova-ajenti` existeix. El propietari és `root` perquè Ajenti fa les accions com a root quan tens els permisos elevats.

---

## Problemes trobats

| Problema | Solució |
|---|---|
| Després de l'script, el servei `ajenti` no arrencava (`Can't open PID file /run/ajenti.pid`) | Mirar el registre `/var/log/ajenti/ajenti.log`, on surt l'error real: `Address already in use` |
| El port 8000 l'ocupava `kea-ctrl-agent`, d'una pràctica anterior de Kea DHCP | `sudo systemctl disable --now kea-ctrl-agent` i `sudo systemctl restart ajenti` |
| El navegador diu "La connexió no és privada" | Normal: el certificat és autosignat. Opcions avançades → Continua |
| A Services surt "Superuser access required" | Clicar l'usuari de dalt a la dreta → *Elevate* i posar la contrasenya |
| La carpeta creada amb el File Manager és de `root` | Ajenti treballa com a root quan està elevat. Si cal, es pot canviar amb `sudo chown serginovell: /home/serginovell/prova-ajenti` |
