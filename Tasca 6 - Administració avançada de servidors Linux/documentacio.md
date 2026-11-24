# Pràctica gestors web: instal·lació i ús de Cockpit a Ubuntu Server

**Alumne:** Sergi Novell
**Gestor gràfic:** Cockpit (port `9090`)
**Sistema:** Ubuntu Server 24.04.5 LTS en VirtualBox (host `server`)
**Data:** 24/11/2026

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

He afegit un segon adaptador "només amfitrió" a la MV i he canviat la IP de `enp0s8` a `192.168.56.10/24` amb netplan. Així el PC pot entrar al servidor amb el navegador.

---

## Fase 1. Instal·lació i documentació de Cockpit

### 1. Instal·lació

```bash
sudo apt update -qq
sudo apt install -y -qq cockpit
```

Cockpit és als repositoris oficials d'Ubuntu, així que n'hi ha prou amb `apt`. A més de Cockpit, s'instal·len les seves dependències, com ara `cockpit-ws` (el servidor web) i `network-manager`.

![Procés d'instal·lació de Cockpit](./img/captura-02.png)

```bash
sudo apt install --reinstall -y cockpit
apt policy cockpit
```

Per documentar el procés he tornat a executar la instal·lació. Es veu com `apt` descarrega el paquet de `archive.ubuntu.com`, el desempaqueta i el configura. `apt policy` confirma que la versió instal·lada és la `314-1`.

![Servei cockpit.socket actiu i port 9090](./img/captura-03.png)

```bash
sudo systemctl enable --now cockpit.socket
systemctl status cockpit.socket --no-pager
sudo ss -tlnp | grep 9090
```

El servei `cockpit.socket` està `active (listening)` i escolta al port `9090`. Cockpit només s'engega quan algú s'hi connecta, per això el que està sempre actiu és el *socket*.

### 2. Accés des del PC amfitrió

![Pantalla d'inici de sessió de Cockpit](./img/captura-04.png)

```text
https://192.168.56.10:9090
```

Des del navegador del PC entro a la IP de l'adaptador només amfitrió pel port 9090. El navegador avisa que la connexió no és privada perquè el certificat és autosignat; a **Opcions avançades → Continua** surt la pantalla d'inici de sessió.

![Visió general de Cockpit](./img/captura-05.png)

M'he connectat amb el meu usuari del servidor (`serginovell`). La pàgina **Visión global** mostra l'estat del sistema: CPU, memòria, nom del servidor, hora i actualitzacions pendents.

### 3. Com funciona Cockpit i quines funcions té

Cockpit és un panell web que fa servir els mateixos usuaris i serveis del sistema. Tot el que es fa des del navegador s'aplica de veritat al servidor, igual que si es fes amb comandes. Per fer canvis d'administrador cal clicar **Turn on administrative access** i posar la contrasenya (és com fer `sudo`).

| Apartat | Per a què serveix |
|---|---|
| Visión global | Veure l'estat del servidor (CPU, memòria, hora, actualitzacions) |
| Registros | Llegir els logs del sistema |
| Almacenamiento | Veure discos i particions |
| Redes | Veure i configurar les interfícies |
| Cuentas | Crear usuaris i grups i canviar contrasenyes |
| Servicios | Engegar, aturar i activar serveis |
| Terminal | Obrir un terminal dins del navegador |

#### 3.1 Crear un usuari

![Formulari de crear un compte](./img/captura-06.png)

A **Cuentas → Crear una cuenta** he creat l'usuari `uprova` (Usuari Prova) amb una contrasenya. Cockpit omple sol el directori `/home/uprova` i li dona l'UID `1101`.

#### 3.2 Crear un grup

![Formulari de crear un grup](./img/captura-07.png)

A **Cuentas → Crear nuevo grupo** he creat el grup `grupprova`. Cockpit li dona l'ID `1103`.

#### 3.3 Comprovació des del terminal

![Comprovació de l'usuari i el grup creats](./img/captura-08.png)

```bash
id uprova
getent group grupprova
```

Des del terminal es veu que l'usuari `uprova` (uid 1101) i el grup `grupprova` (gid 1103) existeixen de veritat al servidor. Això demostra que Cockpit fa els canvis al sistema.

---

## Problemes trobats

| Problema | Solució |
|---|---|
| La MV no tenia cap adaptador només amfitrió i `enp0s8` tenia una IP d'una pràctica anterior (`192.169.17.1`) | Afegir l'adaptador 2 a VirtualBox i canviar la IP a `192.168.56.10/24` al netplan |
| El navegador diu "La connexió no és privada" | Normal: Cockpit fa servir un certificat autosignat. Opcions avançades → Continua |
| Cockpit entra en "Acceso limitado" i no deixa crear usuaris | Clicar **Turn on administrative access** i posar la contrasenya |
| La pàgina va mostrar "Desconectado: el servidor ha cerrado la conexión" | El servei `cockpit.service` es va reiniciar. Clicar **Reconectarse** |
| En crear l'usuari, Cockpit va avisar que la contrasenya era feble (menys de 8 caràcters) | Cockpit revisa la qualitat de les contrasenyes. Com que és un usuari de prova, es crea igualment amb el botó "Crear la cuenta con la contraseña débil" |
