# Solucions - Tasca 2: Git, viatjant pel temps

Totes les comandes s'han executat al repositori `Projecte-4`. El fitxer de configuració es troba dins la carpeta `Tasca 2 - Git, viatjant pel temps/`.

---

## Part 1: Commits estructurats

S'han creat dos commits seguint la convenció de missatges:

| # | Hash | Missatge | Tipus |
|---|---|---|---|
| 1 | `cac1225` | `Docs: inicialitza la repositori de prova per tasca 2` | docs |
| 2 | `144bde6` | `feat: afegeix configuració de xarxa amb DHCP per a enps03` | feat |

El primer commit afegeix el `README.md`, i el segon afegeix `00-installer-config.yaml`:

```yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    enps03:
      dhcp4: true
```

---

## Part 2: L'historial del repositori

### `git log` (historial detallat)

```powershell
git log
```

![git log](img/01-git-log.png)

Per a cada commit, `git log` mostra:

- el **hash complet** (identificador únic de 40 caràcters);
- l'**autor** (nom i correu);
- la **data i hora**;
- el **missatge** del commit.

### `git log --oneline` (historial resumit)

```powershell
git log --oneline
```

![git log --oneline](img/02-git-log-oneline.png)

Amb `--oneline` cada commit ocupa una sola línia: hash abreujat (7 caràcters) i missatge. Desapareixen l'autor i la data, i per això és més còmode per tenir una visió ràpida de l'historial.

### `git show HEAD` (canvis del darrer commit)

```powershell
git show HEAD
```

![git show HEAD](img/03-git-show-head.png)

Mostra les metadades del darrer commit i, a continuació, el **diff** amb els canvis exactes. Aquí es veu que el fitxer `00-installer-config.yaml` és nou (`new file mode`) i que totes les línies són insercions (marcades amb `+`). `HEAD` és el punter al darrer commit de la branca actual.

### Comparació amb l'eina gràfica de VS Code

A VS Code, l'historial es pot veure a **Source Control → Git Graph** (captures 10 i 11 de la Part 4), i els canvis d'un commit en clicar-ne el fitxer (captura 12).

| | Terminal | VS Code (Git Graph) |
|---|---|---|
| Historial (`git log`, `git log --oneline`) | Llista de text, un commit darrere l'altre | Gràfic amb una línia per branca i un punt per commit |
| Dades de cada commit | Hash, autor, data i missatge | Les mateixes dades en columnes, i en clicar el commit se'n veuen els detalls |
| Canvis d'un commit (`git show HEAD`) | Diff en text, amb `+` i `-` | Vista de dues columnes: versió anterior i nova, amb les insercions en verd i les eliminacions en vermell |

El terminal és més ràpid i mostra exactament el que fa Git; VS Code és més visual i ajuda a entendre l'historial d'un cop d'ull, sobretot quan hi ha molts commits.

---

## Part 3: Recuperar versions anteriors del Working Directory

Es simula un error humà: s'edita `00-installer-config.yaml` canviant `enps03` per `eth0`, sense fer commit.

### Estat amb el fitxer modificat

```powershell
git status
```

![git status amb fitxer modificat](img/04-status-modificat.png)

`git status` indica que el fitxer apareix com a `modified` dins de *Changes not staged for commit*, és a dir, canviat al Working Directory però no afegit a la staging area.

### Descartar els canvis

Com que el fitxer és dins d'una subcarpeta, cal indicar la ruta completa (entre cometes, per tenir espais):

```powershell
git restore "Tasca 2 - Git, viatjant pel temps/00-installer-config.yaml"
```

![git restore](img/05-restore.png)

> Nota: el primer intent amb `git restore 00-installer-config.yaml` va fallar (`pathspec did not match`) perquè el fitxer no és a l'arrel del repositori.



## Part 4: Recuperar versions anteriors (commits)

### Commits creats

Tres commits successius sobre `00-installer-config.yaml`:

| # | Hash | Missatge | Canvi |
|---|---|---|---|
| 3 | `379e9c6` | `Feat(netplan): configurar IP estàtica a la interfície enps03` | `dhcp4: false`, adreça, ruta i DNS `192.168.1.1` |
| 4 | `2546a79` | `Feat(netplan): afegir interfície enps08 amb DHCP activat` | Nova interfície `enps08` amb DHCP |
| 5 | `e2d2f1b` | `Fix(netplan): canviar servidor DNS de enps03 a 8.8.8.8` | DNS corregit a `8.8.8.8` |

### Historial abans del revert

```powershell
git log --oneline
```

![Historial abans del revert](img/07-log-abans-revert.png)

### Revert fins al segon commit

L'objectiu és tornar a l'estat del segon commit (`144bde6`, DHCP a `enps03`). Es desfan els commits 3, 4 i 5 de cop, en un únic commit de revert:

```powershell
git revert --no-commit 144bde6..HEAD
git commit -m "Revert: torna a l'estat de la configuració DHCP inicial d'enps03"
```

![git revert --no-commit](img/08-revert-comanda.png)

`144bde6..HEAD` selecciona tots els commits posteriors al `144bde6` fins al darrer (sense incloure el `144bde6`). L'opció `--no-commit` aplica els canvis inversos sense crear un commit per a cadascun, i després es confirmen tots junts.

### Historial després del revert

```powershell
git log --oneline
```

![Historial després del revert](img/09-log-despres-revert.png)

S'ha creat un **nou commit** (`d2fc78c`) a dalt de tot. Els commits 3, 4 i 5 **continuen a l'historial**: el revert no els elimina, només n'afegeix un que en desfà els efectes.

### Git Graph

![Git Graph amb el commit de revert](img/10-git-graph-revert.png)

A Git Graph es veu el nou commit `d2fc78c` per sobre de tota la cadena de commits.

### Explorar el quart commit

Amb Git Graph s'ha seleccionat el quart commit (`2546a79`, *afegir interfície enps08*). A la dreta es llisten els fitxers modificats (`00-installer-config.yaml (+3 | -1)`).

![Git Graph amb el commit 4 seleccionat](img/11-git-graph-commit4.png)

En fer clic sobre el fitxer, VS Code obre una pestanya amb una vista comparativa (`2546a794^ ↔ 2546a794`): a l'esquerra l'estat del fitxer al commit anterior i a la dreta l'estat en aquell commit. Les **insercions es mostren en verd** (les línies d'`enps08` amb `dhcp4: true`) i les eliminacions en vermell.

![Diff del commit 4](img/12-diff-commit4.png)

### Eliminar el darrer commit (`git reset`)

Historial abans del reset (el darrer commit és el de revert `d2fc78c`, vist a la captura 09). S'elimina amb:

```powershell
git reset --hard HEAD~1
```

![git reset --hard HEAD~1](img/13-reset-hard.png)

`HEAD` torna a apuntar a `e2d2f1b` (el commit 5). Com que s'ha eliminat el commit de revert, el fitxer `00-installer-config.yaml` torna a tenir la configuració del commit 5 (`enps03` estàtica amb DNS `8.8.8.8` i `enps08` amb DHCP).

### Estat i historial finals

```powershell
git status
git log --oneline
```

![git status i git log finals](img/14-status-log-final.png)

El working tree està net. `git status` indica que la branca local està **per darrere** d'`origin/main` per 1 commit: el commit de revert ja s'havia pujat al remot, però en local s'ha eliminat amb el reset.

---

## Conclusions: `revert` vs `reset`

| | `git revert` | `git reset --hard` |
|---|---|---|
| Què fa | Crea un commit nou que desfà els canvis d'un altre | Mou `HEAD` enrere i elimina commits |
| Historial | Es conserva (només creix) | Es reescriu |
| Segur en repos compartits | Sí | No recomanat si els commits ja són al remot |
| Canvis al Working Directory | Es mantenen coherents amb el nou commit | Es descarten |

- **`git restore`** només descarta canvis **no confirmats** del Working Directory.
- **`git revert`** és la forma segura de tornar enrere un estat quan l'historial ja s'ha publicat.
- **`git reset --hard`** elimina commits de manera destructiva, per això no és un procediment recomanat en un repositori compartit.
