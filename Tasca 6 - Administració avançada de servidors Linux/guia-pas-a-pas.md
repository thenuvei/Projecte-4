# Guia pas a pas: Gestor web de servidors Linux (Cockpit)

Cada pas indica la comanda, què has de capturar i què has d'anotar. Les IP seran les que et surtin a tu; aquí t'explico on mirar-ho.

> Abans de començar, maximitza la finestra de la MV. Si una captura no hi cap, la pots partir en dues (`captura-XXa.png` i `captura-XXb.png`).

**Escenari:**

| MV | SO | Adaptador 1 | Adaptador 2 |
|---|---|---|---|
| UbuntuServer M.Z | Ubuntu Server | Xarxa NAT (Internet) | Només amfitrió, IP `192.168.56.10` |
| PC amfitrió | Windows | — | `192.168.56.1` (VirtualBox Host-Only) |

---

## 0. Preparació de l'entorn

### Adaptador només amfitrió

Amb la MV apagada: **Configuració → Xarxa → Adaptador 2 → Habilitar → Connectat a: Adaptador només amfitrió → VirtualBox Host-Only Ethernet Adapter**.

### IP fixa a la interfície `enp0s8`

Mira com es diu el fitxer de netplan:

```bash
ls /etc/netplan/
```

Edita'l (p. ex. `sudo nano /etc/netplan/50-cloud-init.yaml`) i deixa'l així:

```yaml
network:
  version: 2
  ethernets:
    enp0s3:
      dhcp4: true
    enp0s8:
      dhcp4: false
      addresses:
        - 192.168.56.10/24
```

Aplica'l i comprova les IP:

```bash
sudo chmod 600 /etc/netplan/*.yaml
sudo netplan apply
clear
ip -br a
```

📸 **Captura (`captura-01.png`):** la sortida amb `enp0s3` (IP de la xarxa NAT) i `enp0s8` amb `192.168.56.10/24`.

**Si falla:** netplan és molt estricte amb els espais. Fes servir sempre 2 espais i cap tabulador.

---

## Fase 1. Instal·lació i documentació del gestor gràfic

### 1. Instal·lació de Cockpit

Cockpit és als repositoris oficials d'Ubuntu:

```bash
sudo apt update -qq
sudo apt install -y -qq cockpit
```

Per tenir una captura del procés d'instal·lació (si ja l'havies instal·lat, torna-la a executar amb `--reinstall`):

```bash
clear
sudo apt install --reinstall -y cockpit
apt policy cockpit
```

📸 **Captura (`captura-02.png`):** les línies `Des:1 ... cockpit`, `Desempaquetando cockpit` i `Configurando cockpit`, i al final `Instalados: 314-1`.

Comprova que el servei funciona i que escolta al port 9090:

```bash
clear
sudo systemctl enable --now cockpit.socket
systemctl status cockpit.socket --no-pager
sudo ss -tlnp | grep 9090
```

📸 **Captura (`captura-03.png`):** `cockpit.socket` en estat `active (listening)` i la línia del `ss` amb el port `9090`.

**Si falla:** si `ss` no mostra res, torna a fer `sudo systemctl restart cockpit.socket`.

### 2. Accés des del navegador del PC

Al navegador del PC amfitrió, obre:

```text
https://192.168.56.10:9090
```

Surt un avís de certificat perquè Cockpit fa servir un certificat autosignat: **Avançat → Continua**.

📸 **Captura (`captura-04.png`):** la pantalla d'inici de sessió de Cockpit amb l'adreça `https://192.168.56.10:9090` a la barra del navegador.

Inicia sessió amb el teu usuari de l'Ubuntu Server.

📸 **Captura (`captura-05.png`):** la pàgina **Visión global** amb el nom del servidor, l'ús de CPU i memòria.

### 3. Funcionament i funcions de l'eina

Si surt **Acceso limitado**, clica **Turn on administrative access** i posa la contrasenya.

#### 3.1 Crear un usuari

**Cuentas → Crear una cuenta**: nombre completo `Usuari Prova`, nombre de usuario `uprova`, i una contrasenya.

📸 **Captura (`captura-06.png`):** el formulari de crear el compte omplert, just abans de clicar **Crear**.

**Si falla:** si la contrasenya té menys de 8 caràcters, Cockpit avisa que és feble. Clica **Crear la cuenta con la contraseña débil** o posa'n una de més llarga.

#### 3.2 Crear un grup

**Cuentas → Crear nuevo grupo**: nombre `grupprova`.

📸 **Captura (`captura-07.png`):** el formulari de crear el grup omplert, just abans de clicar **Crear**.

#### 3.3 Comprovació des del terminal

Comprova a la MV que l'usuari i el grup existeixen de veritat:

```bash
clear
id uprova
getent group grupprova
```

📸 **Captura (`captura-08.png`):** `id` amb el `uid` de `uprova` i la línia de `grupprova` amb el seu gid.

---

## Taula resum de captures

| # | Què capturar | Criteri que demostra | Fitxer |
|---|---|---|---|
| 1 | `ip -br a` amb `enp0s8` a `192.168.56.10` | Interfície només amfitrió configurada | `captura-01.png` |
| 2 | Sortida de `apt install` i `apt policy` | Procés d'instal·lació | `captura-02.png` |
| 3 | `cockpit.socket` actiu i port 9090 | Instal·lació correcta | `captura-03.png` |
| 4 | Pantalla d'inici de sessió al navegador | Accés des del PC amfitrió | `captura-04.png` |
| 5 | Visió general de Cockpit | Primer accés | `captura-05.png` |
| 6 | Formulari de crear usuari | Funció provada: crear usuari | `captura-06.png` |
| 7 | Formulari de crear grup | Funció provada: crear grup | `captura-07.png` |
| 8 | `id` i `getent group` des del terminal | Els canvis s'han aplicat al sistema | `captura-08.png` |
