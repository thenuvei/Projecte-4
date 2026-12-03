# Guia individual: instal·lació i ús de Webmin

**Alumne:** Aitor  
**Eina instal·lada:** Webmin (port `10000`)

## 1. Eina escollida

L'eina instal·lada és **Webmin**, un gestor gràfic d'administració de servidors Linux accessible des d'un navegador web. Permet gestionar usuaris i grups, serveis, paquets i diferents paràmetres del sistema sense haver de fer totes les operacions des del terminal.

## 2. Instal·lació

La instal·lació s'ha realitzat en un servidor Ubuntu. Primer s'actualitzen els repositoris i els paquets del sistema:

```bash
sudo apt update
sudo apt upgrade -y
```

![Actualització dels repositoris i paquets d'Ubuntu](img-aitor/update-upgrade.png)

A continuació, es descarrega l'script oficial per configurar el repositori de Webmin:

```bash
wget https://raw.githubusercontent.com/webmin/webmin/master/webmin-setup-repo.sh
```

![Descàrrega de l'script del repositori de Webmin](img-aitor/wget-repo.png)

S'executa l'script amb permisos d'administrador:

```bash
sudo sh webmin-setup-repo.sh
```

![Execució de l'script de configuració del repositori](img-aitor/executar-script.png)

Finalment, s'instal·la Webmin i les dependències recomanades:

```bash
sudo apt install webmin --install-recommends -y
```

![Instal·lació de Webmin i les seves dependències](img-aitor/install-webmin.png)

## 3. Comprovació del servei i accés inicial

Un cop acabada la instal·lació, es comprova l'estat del servei:

```bash
sudo systemctl status webmin
```

La captura mostra el servei Webmin en execució i habilitat per iniciar-se automàticament.

![Comprovació de l'estat del servei Webmin](img-aitor/servei-webmin.png)

Per accedir a la interfície, des del navegador de l'ordinador amfitrió s'introdueix l'adreça IP host-only del servidor i el port per defecte de Webmin (**10000**). En aquest servidor, l'adreça utilitzada és:

```text
https://192.168.56.101:10000
```

![Adreça web per accedir a Webmin](img-aitor/acces-web.png)

A continuació es mostra la pantalla d'inici de sessió. S'hi introdueixen les credencials d'un usuari del sistema amb permisos adequats.

![Pantalla d'inici de sessió de Webmin](img-aitor/inici-sessio.png)

## 4. Funcionament i funcionalitats



Webmin ofereix una interfície web organitzada per categories i mòduls. Des del menú lateral es poden trobar les eines d'administració del servidor. Entre les funcionalitats disponibles hi ha:

- **Usuaris i grups:** crear, modificar i eliminar comptes i grups, així com assignar usuaris a grups.
- **Serveis i processos:** consultar i administrar serveis del sistema.
- **Paquets de programari:** gestionar paquets instal·lats.
- **Configuració del sistema:** modificar diferents opcions i fitxers de configuració.
- **Discos i sistemes de fitxers:** consultar i administrar l'emmagatzematge.

La captura següent mostra el mòdul d'usuaris i grups, des d'on es poden administrar els comptes locals.

![Mòdul d'usuaris i grups de Webmin](img-aitor/usuaris-grups.png)

## 5. Prova de funcionalitats

### 5.1. Crear un usuari

S'accedeix a **System → Users and Groups** i s'escull l'opció per crear un usuari nou. En el formulari s'indiquen les dades del compte i les opcions corresponents, com ara el nom d'usuari, el directori personal, l'intèrpret d'ordres i la contrasenya. Després de revisar les opcions, es confirma la creació.

![Formulari de creació d'un usuari](img-aitor/crear-usuari.png)

En la captura següent es veu la configuració de l'usuari i de la contrasenya abans de confirmar l'operació.

![Configuració de l'usuari i la contrasenya](img-aitor/usuari-contrasenya.png)

Un cop desat el formulari, el compte apareix a la llista d'usuaris del sistema.

![Usuari creat](img-aitor/usuari-creat.png)

### 5.2. Crear un grup i assignar-hi un usuari

Des del mateix mòdul **Users and Groups**, s'accedeix a l'opció de crear un grup. S'indica el nom del grup i es desen els canvis.

![Formulari de creació d'un grup](img-aitor/crear-grup.png)

Després es pot editar el compte d'usuari i afegir-lo al grup corresponent. La captura mostra la configuració dels grups i dels directoris associats a l'usuari.

![Configuració dels grups i directoris de l'usuari](img-aitor/grups-usuari.png)

Aquestes dues proves mostren que Webmin permet gestionar comptes i grups des del navegador, sense haver d'executar manualment les ordres equivalents al terminal.

## 6. Conclusió

Webmin proporciona una interfície gràfica centralitzada per administrar un servidor Ubuntu. La instal·lació es fa mitjançant el repositori de Webmin i el paquet corresponent, i l'accés es realitza amb HTTPS pel port 10000. Les proves de creació d'un usuari i d'un grup permeten comprovar que és possible fer tasques habituals d'administració des del navegador. És una eina útil per simplificar la gestió del servidor, tot i que cal protegir l'accés web i utilitzar comptes amb els permisos necessaris.
