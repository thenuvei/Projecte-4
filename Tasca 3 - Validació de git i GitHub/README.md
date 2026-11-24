# Projecte 4: prova validació Git i GitHub
`Sergi Novell Valls`

## Bloc 1: Inicialització i flux de treball local

Creació d'un nou repositori amb el nom **prova-git**.
La visibilitat com a Privat (Private).

![Creació del repositori](./img/1.png)
Afegeix els docents següents com a col·laboradors del repositori:
SMX 2n A:
cfugarolas
iboschmi    

![Comaprtir el repositori](./img/2.png)
Clona el repositori al teu ordinador.
![Clonar repositori](./img/2.png)

Configura la teva identitat local:

 ` -user.name "Nom i Cognoms"`  
 ` -user.email **el teu correu del domini @mataro.epiaedu.cat**`

![Identitat local configurada](./img/3.png)

Comprovació del resultat amb la següent comanda des del terminal:

 `git config --list | sls "user"`


![Comprovació resultat](./img/4.png)
## Bloc 2: Edició en format Markdown dn format Markdown

|  Eina   | Funció               |
|---------|----------------------|  
|  Git    | Gestionar versions   |  
|  GitHub | Compartir repositoris|

---

- Aquestes son les comprovacions amb les quals git permet fer seguiment dels canvis d'un projecte. 
`git status` 
`git log --oneline` 


![Imatge de comprovacions de commit](./img/5.png)

El repositori es **privat** i el codi esta en desenvolupament.
## Bloc 3: Gestió de l'historial i canvis locals


Obre la vista Git Graph i visualitza l'historial de commits.

![Imatge de comprovacions de commit](./img/6.png)

Selecciona el commit inicial per consultar-ne els fitxers i els canvis, sense canviar la versió de treball actual.

![Imatge de comprovacions de commit](./img/7.png)



Edita la línia del README.md corresponent al subtítol del Bloc 2 i afegeix-hi el text dn format Markdown al final de la línia.

Revisa el canvi seleccionant el fitxer a Source Control per obrir la comparació visual (fes captura de pantalla on es vegi la comparació).
Escriu un missatge descriptiu i selecciona Commit.

![Imatge de comprovacions de commit](./img/8.png)


Afegeim al final del README.md la línia Canvi temporal per practicar git revert.
Escrivim un missatge de commit descriptiu i fes el commit.
![Imatge de comprovacions de commit](./img/9.png)


Considerada que la darrera línia afegida és una modificació errònia que cal anul·lar.
Documentem el procediment per tornar a l'estat anterior (el realitzat a Registre d'un canvi local) sense perdre l'historial de commits.


![Imatge de comprovacions de commit](./img/10.png)
![Imatge de comprovacions de commit](./img/11.png)
![Imatge de comprovacions de commit](./img/12.png)
## Bloc 4: Publicació a GitHub

Publicació dels canvis locals i verificació:

![Imatge de comprovacions de commit](./img/13.png)s


Canvi temporal per practicar git revert