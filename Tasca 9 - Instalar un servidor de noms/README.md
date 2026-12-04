# Tasca 09: Instal·lant un servidor de noms

**Autor:** Sergi Novell Valls
**Company de transferència:** Jordi Evstegneev
**Domini:** `digicore-17.test`

[Enunciat original](https://github.com/SMX-ProjecteIntermodular/Projecte4/blob/main/activitats/Tasca09-DNS.md)

## Descripció

El client Digicore ens demana implantar des de zero el seu DNS intern amb **BIND9**. He configurat un servidor primari a Ubuntu Server amb una zona directa (`digicore-17.test`) i una zona inversa (`56.168.192.in-addr.arpa`), he configurat un client Zorin perquè el faci servir i he provat les consultes A, CNAME, PTR i externes, i l'actualització de la zona.

## Contingut de la carpeta

| Element | Què hi ha |
|---|---|
| [documentacio.md](./documentacio.md) | Documentació completa: adreçament, configuració, proves, taula de comprovacions, incidències, conclusions, fonts i declaració d'ús d'IA |
| [config/](./config/) | Fitxers finals de BIND9: `named.conf.options`, `named.conf.local` i les dues zones |
| [captures/](./captures/) | Captures de l'estat del servei, les validacions, el DNS del client, les consultes i l'actualització de la zona |

## Estat

⚠️ La transferència de zona amb el servidor del company està pendent: la configuració de la zona secundària està preparada a `named.conf.local` i explicada a la documentació.
