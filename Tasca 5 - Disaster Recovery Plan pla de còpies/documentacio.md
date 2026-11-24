# Tasca 5 - Disaster Recovery Plan: pla de còpies

**Alumne:** ⟨El teu nom⟩
**Empresa:** Muntatges i Serveis Tècnics SL
**Data:** ⟨data⟩

---

## Fase 1. Respostes individuals

### 1. Què s'ha de copiar?

No totes les dades valen igual ni canvien igual de sovint. Per això les he separat en quatre grups:

| Prioritat | Dades | Mida | Com canvien |
|---|---|---|---|
| 1 | Bases de dades de comptabilitat i clients | 20 GB | Canvien constantment durant tot el dia |
| 2 | Projectes **actius** | ⟨aprox. 100 GB⟩ | Canvien cada dia |
| 3 | Carpetes personals | 100 GB | Canvien una mica cada dia |
| 4 | Projectes **tancats** (acabats) | ⟨aprox. 200 GB⟩ | Ja no canvien mai |

- **Separar els projectes actius dels tancats** és la idea principal del meu pla. Un projecte acabat no canvia, així que no té sentit copiar-lo cada setmana. N'hi ha prou amb arxivar-lo una vegada en dos suports. Així la còpia setmanal passa de 420 GB a uns 220 GB.
- **Les bases de dades no es copien com a fitxers normals.** Si es copia el fitxer mentre algú hi escriu, la còpia pot quedar trencada. Primer es fa un **volcat (dump)** de la base de dades i després es copia aquest volcat.

**Còpia dels 10 clients Windows 11:** no faria còpia de tot l'equip. Configuraria **la redirecció de carpetes** perquè l'Escriptori i els Documents de cada usuari es guardin a la seva carpeta personal del servidor. Així les dades dels clients ja entren a la còpia del servidor, i si un PC s'espatlla només cal reinstal·lar-lo.

---

### 2. Calendari i tipus de còpia

**Comptabilitat i clients (RPO 4 h, RTO 4 h):**
- **Volcat i còpia completa cada 2 hores** en horari laboral (10:00, 12:00, 14:00, 16:00, 18:00) i una a les 22:00.
- Ho faig **cada 2 hores i no cada 4** per tenir marge: si una còpia falla, la següent arriba abans de les 4 hores i es continua complint l'RPO.
- Faig servir còpies **completes** perquè només són 20 GB. Per restaurar només cal un fitxer, que és el més ràpid per complir l'RTO.

**Projectes actius i carpetes personals (RPO 24 h):**
- **Còpia completa el divendres a la nit.** Així té tot el cap de setmana per acabar sense molestar ningú.
- **Còpia diferencial cada nit** de dilluns a dijous a les 23:00.
- Trio **diferencial i no incremental** perquè per restaurar només calen dues còpies: la completa del divendres i l'última diferencial. Amb incrementals en caldrien fins a cinc, i si una sola està malament la restauració falla.

**Projectes tancats:** es copien **una sola vegada** quan el projecte s'acaba, i després només es comprova un cop al mes que la còpia es pot llegir.

**Retenció d'un mes:**
- Les completes del divendres es guarden **5 setmanes**, una més del mínim per si un mes té cinc divendres.
- Les còpies de comptabilitat de cada 2 hores es guarden 7 dies. Les de les 22:00, 5 setmanes.

**Prova de restauració:** el primer dilluns de cada mes es restaura una base de dades de comptabilitat en una màquina de proves i es mira quant triga. Si triga més de 4 hores, el pla no serveix i s'ha de canviar.

---

### 3. Suports i ubicació

Segueixo la **regla 3-2-1**: 3 còpies, 2 suports diferents, 1 fora de l'oficina.

| Còpia | Suport | On és | Per a què serveix |
|---|---|---|---|
| 1 | Servidor Ubuntu | Oficina | Les dades de treball |
| 2 | **NAS amb instantànies (snapshots) de només lectura** | Oficina, en un altre armari i amb un endoll diferent | Restaurar ràpid (RTO de 4 h) |
| 3 | **Núvol amb bloqueig d'objectes (immutable)** | Fora de l'empresa | Incendis, robatoris i **ransomware** |

- **Per què instantànies de només lectura i còpia immutable?** El perill més habitual avui no és un disc que s'espatlla, sinó un **ransomware** que xifra el servidor i també tot el que té connectat. Si les còpies no es poden modificar durant 30 dies, el virus no les pot xifrar ni esborrar.
- **On guardo la còpia més recent?** Al **NAS de l'oficina**: si cau el servidor, és la que es restaura més ràpid. No la poso al mateix armari que el servidor, perquè un incendi o un curtcircuit no s'endugui les dues coses.
- **La fibra dona per al núvol?** Sí. 600 Mbps són uns 75 MB/s. La primera pujada de 420 GB triga unes **1,5 hores**, i les diferencials de cada nit pocs minuts.
- **Per què no discos USB que s'emporti algú a casa?** Perquè depèn que una persona se'n recordi cada dia, i el disc es pot perdre o fer malbé pel camí.
