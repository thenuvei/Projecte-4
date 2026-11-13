# Tasca 2 - Git, viatjant pel temps

## Descripció

Activitat pràctica sobre el control de versions amb Git i VS Code. S'hi treballa amb un fitxer de configuració de xarxa (`00-installer-config.yaml`, format Netplan) per practicar la creació de commits estructurats, la consulta de l'historial i la recuperació de versions anteriors.

## Resum de l'enunciat

1. **Commits estructurats**: crear un `README.md` i un fitxer `00-installer-config.yaml`, fent commits que segueixen la convenció de missatges (`docs:`, `feat:`).
2. **Historial del repositori**: consultar-lo amb `git log`, `git log --oneline`, `git show HEAD` i les eines gràfiques de VS Code.
3. **Recuperar versions del Working Directory**: descartar canvis no confirmats amb `git restore`.
4. **Recuperar versions anteriors (commits)**:
   - crear tres commits successius sobre la configuració de xarxa;
   - tornar a un estat anterior amb `git revert`;
   - explorar un commit anterior amb l'eina gràfica;
   - eliminar el darrer commit amb `git reset --hard`.

## Contingut de la carpeta

| Element | Descripció |
|---|---|
| `README.md` | Aquest fitxer: descripció i resum de la tasca |
| `solucions.md` | Solucions dels exercicis amb comandes i captures |
| `img/` | Captures de pantalla numerades |

## Eines utilitzades

- Git (terminal PowerShell)
- Visual Studio Code amb l'extensió Git Graph
