# Guia d'instal·lació i configuració d'Ajenti a Ubuntu Server

**Alumne:** Pol Granadal Esteban  
**Eina instal·lada:** Ajenti  
**Sistema operatiu:** Ubuntu Server  
**Adreça d'accés:** `https://192.168.56.103:8000` *(segons la captura; pot variar si canvia la IP del servidor)*

---

## 1. Objectiu de la pràctica

L'objectiu és instal·lar i configurar **Ajenti**, un gestor gràfic que permet administrar un servidor Linux des d'una interfície web. D'aquesta manera es poden consultar i gestionar diferents parts del servidor sense haver d'utilitzar sempre les ordres del terminal.

## 2. Actualització del sistema

Abans d'instal·lar Ajenti, actualitzem la llista de paquets i instal·lem les actualitzacions disponibles d'Ubuntu.

**Comanda utilitzada:**

```bash
sudo apt update && sudo apt upgrade -y
```

- `apt update` actualitza la informació dels repositoris.
- `apt upgrade -y` instal·la les actualitzacions disponibles i accepta automàticament les confirmacions.

**Captura 1. Actualització del sistema**

![Actualització del sistema](img-pol/update.png)

## 3. Descàrrega i instal·lació d'Ajenti

Descarreguem i executem l'script oficial d'instal·lació d'Ajenti. L'script configura els repositoris necessaris i instal·la el programa.

**Comanda utilitzada:**

```bash
curl -fsSL https://raw.githubusercontent.com/ajenti/ajenti/master/scripts/install.sh | sudo bash -s -
```

**Captura 2. Descàrrega i execució de l'instal·lador**

![Descàrrega de l'instal·lador](img-pol/descarregar-instalador.png)

**Captura 3. Procés d'instal·lació d'Ajenti**

![Execució de l'instal·lador](img-pol/instalador.png)

## 4. Incidència amb una dependència

Durant el procés va aparèixer una incidència relacionada amb una dependència del sistema. A la captura es veu que es modifica el fitxer de configuració de l'APT perquè l'instal·lador pugui continuar.

**Comanda que apareix a la captura:**

```bash
sudo sed -i 's/^#\s*deb-src/deb-src/' /etc/apt/sources.list
```

Aquesta ordre modifica les línies de tipus `deb-src` del fitxer de repositoris. Després d'un canvi als repositoris, és recomanable actualitzar-ne la informació amb `sudo apt update` abans de tornar a executar la instal·lació.

**Captura 4. Ajust de la configuració dels repositoris per resoldre la dependència**

![Resolució de la dependència](img-pol/dependencia.png)

## 5. Reinici i comprovació del servei

Quan acaba la instal·lació, reiniciem el servei d'Ajenti perquè s'iniciï correctament.

**Comanda utilitzada:**

```bash
sudo systemctl restart ajenti
```

**Captura 5. Reinici del servei Ajenti**

![Reinici del servei](img-pol/reiniciar.png)

Per comprovar que el servei està actiu, consultem el seu estat:

```bash
sudo systemctl status ajenti
```

A la sortida es pot comprovar que el servei `ajenti.service` està carregat i actiu.

**Captura 6. Comprovació de l'estat del servei**

![Comprovació del servei](img-pol/comprovacio.png)

## 6. Accés a la interfície web

Des del navegador del PC amfitrió, obrim l'adreça de la interfície `host-only` del servidor i afegim el port per defecte d'Ajenti, que és el **8000**.

**Adreça utilitzada:**

```text
https://192.168.56.103:8000
```

Ajenti utilitza HTTPS. Com que el navegador pot mostrar un avís de seguretat si el certificat és autofirmat, cal comprovar que l'adreça correspon al servidor de la pràctica abans de continuar.

**Captura 7. Accés a Ajenti des del navegador**

![Accés web a Ajenti](img-pol/web.png)

**Captura 8. Pantalla inicial d'inici de sessió**

![Pantalla d'inici de sessió](img-pol/inici-sessio.png)

## 7. Instal·lació del complement per gestionar usuaris

Per disposar de les opcions de gestió d'usuaris, instal·lem el complement corresponent d'Ajenti.

**Comanda utilitzada:**

```bash
sudo apt install ajenti-plugin-auth-users
```

La captura mostra la instal·lació del complement i les seves dependències.

**Captura 9. Instal·lació del complement d'usuaris**

![Instal·lació del complement](img-pol/plugin.png)

## 8. Prova de funcionalitats

### 8.1. Crear un usuari

Des de la interfície web, entrem a la secció d'usuaris i indiquem el nom del nou compte. En aquesta pràctica, el compte creat és `Proba1`. Després premem el botó **Create**.

**Captura 10. Introducció del nom del nou usuari**

![Creació de l'usuari](img-pol/crear-usuari.png)

A continuació, configurem les dades del compte. A la pantalla es pot seleccionar el tipus de compte, establir una contrasenya i revisar els permisos disponibles. En aquest exemple, es configura com a usuari del sistema.

**Captura 11. Configuració de l'usuari i de la contrasenya**

![Configuració de l'usuari](img-pol/usuari-contrasenya.png)

### 8.2. Consultar els usuaris creats

Des de l'apartat d'usuaris podem veure els comptes que hi ha al servidor. A la captura apareixen `root` i el compte `Proba1`.

**Captura 12. Llista d'usuaris**

![Llista d'usuaris](img-pol/usuaris.png)

### 8.3. Canviar la contrasenya d'un usuari

També provem l'opció de modificar la contrasenya. Seleccionem l'usuari corresponent, escrivim la nova contrasenya al camp **New password** i premem **Update password** per aplicar el canvi.

**Captura 13. Canvi de contrasenya**

![Canvi de contrasenya](img-pol/canviar-contrasenya.png)

## 9. Funcionament i funcionalitats d'Ajenti

Ajenti és una eina d'administració de servidors Linux que funciona des d'un navegador web. El servidor executa el servei Ajenti i l'usuari hi accedeix mitjançant la IP del servidor i el port 8000.

Entre les seves funcions hi ha:

- Consultar informació i l'estat del servidor.
- Administrar usuaris i, segons els complements instal·lats, altres elements del sistema.
- Accedir a diferents eines d'administració des d'una mateixa interfície.
- Gestionar serveis i configuracions disponibles a través dels mòduls instal·lats.

Les opcions que apareixen a la interfície depenen dels complements instal·lats. En aquesta pràctica s'ha instal·lat el complement d'usuaris i s'han provat dues funcions: crear un compte i canviar-ne la contrasenya.

## 10. Incidències i solucions

| Incidència | Solució aplicada |
|---|---|
| Problema relacionat amb una dependència durant la instal·lació. | Es va ajustar la configuració dels repositoris amb l'ordre que es mostra a la captura 4. |
| Calia reiniciar el servei després de la instal·lació. | Es va executar `sudo systemctl restart ajenti` i després se'n va comprovar l'estat amb `sudo systemctl status ajenti`. |
| El navegador mostra un avís de connexió no segura. | Ajenti utilitza HTTPS i pot fer servir un certificat autofirmat. Cal verificar que s'està accedint a la IP del servidor de pràctiques. |

## 11. Conclusió

Amb aquesta pràctica s'ha instal·lat Ajenti a Ubuntu Server i s'ha comprovat que el servei funciona. També s'ha accedit a la interfície web des del PC amfitrió mitjançant la xarxa `host-only`.

Finalment, s'ha instal·lat el complement de gestió d'usuaris i s'han provat dues funcionalitats: crear un usuari i canviar-ne la contrasenya. Això permet administrar algunes tasques del servidor Linux d'una manera més visual i senzilla, sense haver de fer-ho tot des del terminal.

---

*Nota: les captures s'han col·locat just després de l'explicació de cada pas. Abans d'entregar la guia, comprova que la IP del servidor continua sent la mateixa i que les dades de l'usuari de prova són les que has utilitzat.*
