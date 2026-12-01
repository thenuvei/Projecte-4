# Tasca 5 - Disaster Recovery Plan: pla de còpies

**Grup:** Sergi Novell Valls, Aitor i Pol
**Empresa:** Muntatges i Serveis Tècnics SL
**Data:** 1 de desembre de 2026

[Enunciat original](https://github.com/SMX-0226SI/NF2AA2-PlaCopies/)

## Índex

- [Fase 1. Respostes individuals](#fase-1-respostes-individuals)
  - [Sergi](#fase-1--sergi)
  - [Aitor](#fase-1--aitor)
  - [Pol](#fase-1--pol)
- [Fase 2. Proposta de grup](#fase-2-proposta-de-grup)
  - [1. Posada en comú](#1-posada-en-comú)
  - [2. Esquema 3-2-1 acordat](#2-esquema-3-2-1-acordat)
  - [3. Calendari setmanal detallat](#3-calendari-setmanal-detallat)
  - [4. Estratègia de recuperació](#4-estratègia-de-recuperació)
  - [5. Compliment de l'RPO i l'RTO](#5-compliment-de-lrpo-i-lrto)

---

## Enunciat resumit

El servidor de fitxers Ubuntu Server de l'empresa guarda:

- Documents de projectes: 300 GB
- Bases de dades de comptabilitat i clients: 20 GB
- Carpetes personals: 100 GB

A més hi ha 10 equips Windows 11 i una fibra simètrica de 600 Mbps.

| Requisit | Comptabilitat i clients | Resta de dades |
|---|---|---|
| **RPO** (dades que es poden perdre) | 4 hores | 24 hores |
| **RTO** (temps màxim per tornar a funcionar) | 4 hores | — |
| **Retenció** | 1 mes | 1 mes |

---

## Fase 1. Respostes individuals

### Fase 1 · Sergi

#### 1. Què copiar?

- **Quines són les dades més crítiques del servidor?** Les bases de dades de Comptabilitat i Clients (20 GB), perquè canvien constantment. Després els projectes actius i les carpetes personals. Els projectes ja tancats no canvien, així que n'hi ha prou amb arxivar-los una vegada.
- **Cal fer còpia dels 10 equips clients?** No de l'equip sencer. Configuraria la **redirecció de carpetes** perquè l'Escriptori i els Documents es guardin al servidor i entrin a la seva còpia.
- **Bases de dades:** no es copien com a fitxers normals, primer es fa un **volcat (dump)** perquè la còpia no quedi trencada.

#### 2. Periodicitat i tipus de còpia

- **Cada 2 hores:** volcat i còpia completa de Comptabilitat i Clients (cada 2 h i no cada 4 per tenir marge si una còpia falla).
- **Diària:** còpia diferencial de dilluns a dijous a les 23:00. Per restaurar només calen dues còpies.
- **Setmanal:** còpia completa el divendres a la nit.
- **Retenció:** les completes es guarden 5 setmanes. Un cop al mes es fa una prova de restauració.

#### 3. Mitjans i ubicació

Seguiria la regla **3-2-1**:

- **Servidor:** les dades de treball.
- **NAS amb instantànies de només lectura:** a l'oficina, en un altre armari, per restaurar ràpid.
- **Núvol immutable:** fora de l'empresa, protegit contra el **ransomware**. Amb la fibra de 600 Mbps la primera còpia triga uns 1,5 h.

---

### Fase 1 · Aitor

#### 1. Què copiar?

Les dades més crítiques de l'empresa es troben principalment al servidor de fitxers Ubuntu Server.

- **Quines són les dades més crítiques del servidor?** La documentació necessària per al funcionament diari de l'empresa.
- **Cal fer còpia dels 10 equips clients?** Sí, però només de les carpetes amb informació important, com per exemple Documents, ja que la majoria de dades ja estan guardades al servidor.

#### 2. Periodicitat i tipus de còpia

- **Cada 4 hores:** còpia incremental de les bases de dades de Comptabilitat i Clients.
- **Diària:** còpia incremental de les bases de dades i documents.
- **Setmanal:** el diumenge per la nit es fa una còpia completa de totes les dades del servidor.
- **Mensual:** còpia completa de totes les dades, mantenint un historial d'almenys 30 dies.

#### 3. Mitjans i ubicació

Utilitzaria un **NAS** per guardar les còpies de seguretat diàries i un servei de **Cloud** per tenir una còpia externa al núvol.

- **3** còpies de les dades.
- **2** mitjans diferents (NAS i Cloud).
- **1** còpia fora de l'empresa, al núvol o en una altra ubicació física.

---

### Fase 1 · Pol

#### 1. Què copiar?

- **Quines són les dades més crítiques del servidor?** Les bases de dades de Comptabilitat i Clients (20 GB), perquè canvien constantment i són essencials per al funcionament de l'empresa. Després hi ha els Documents de Projectes (300 GB) i les Carpetes Personals dels Usuaris (100 GB).
- **Cal fer còpia dels 10 equips clients?** No cal fer una còpia completa dels 10 ordinadors, perquè la majoria de les dades ja estan guardades al servidor.
- **Justificació:** és millor centralitzar les còpies al servidor per facilitar-ne la gestió i la recuperació. Tot i això, cal fer còpies dels documents importants que els tècnics guarden als seus ordinadors, especialment a la carpeta Documents.

#### 2. Periodicitat i tipus de còpia

- **Cada 4 hores:** còpia incremental de les bases de dades de Comptabilitat i Clients.
- **Diàriament:** còpia incremental de tots els documents del servidor.
- **Setmanalment:** còpia completa de totes les dades.
- **Mensualment:** còpia completa per mantenir un historial de seguretat.

#### 3. Mitjans i ubicació

Utilitzaria tres mitjans:

- **NAS:** per guardar les còpies dins de l'empresa.
- **Discs durs externs:** per tenir còpies desconnectades i protegides.
- **Núvol (Cloud):** per guardar una còpia fora de l'empresa.

---

## Fase 2. Proposta de grup

### 1. Posada en comú

Hem comparat les tres propostes punt per punt:

| Tema | Sergi | Aitor | Pol |
|---|---|---|---|
| Dada més crítica | BD de comptabilitat i clients | Documentació del dia a dia | BD de comptabilitat i clients |
| Equips clients | Redirecció de carpetes al servidor | Copiar només Documents | Copiar només Documents |
| Bases de dades | Volcat complet cada 2 h | Incremental cada 4 h | Incremental cada 4 h |
| Resta de dades | Completa divendres + diferencial diària | Completa diumenge + incremental diària | Completa setmanal + incremental diària |
| Còpia mensual | No (retenció de 5 setmanes) | Completa mensual | Completa mensual |
| Suports | Servidor + NAS + núvol immutable | NAS + núvol | NAS + discs externs + núvol |

**En què estàvem d'acord tots tres:**

- Les dades importants són al servidor, així que el pla gira al voltant del servidor i no dels 10 PC.
- Dels equips clients només interessa la carpeta Documents (i l'Escriptori), no l'equip sencer.
- Hi ha d'haver un **NAS** a l'oficina i una còpia al **núvol** fora de l'empresa.
- La comptabilitat i els clients necessiten còpies més sovint que la resta.

**On no coincidíem i què hem decidit:**

| Diferència | Decisió del grup | Per què |
|---|---|---|
| BD cada 4 h (Aitor, Pol) o cada 2 h (Sergi) | **Cada 2 h** | Amb 4 h anem just al límit de l'RPO: si una còpia falla, ja el superem. Cada 2 h ens dona marge per a una còpia fallida. |
| BD incremental o volcat complet | **Volcat complet** | Una base de dades no es pot copiar com un fitxer mentre s'hi escriu. El volcat (dump) garanteix una còpia coherent i, amb només 20 GB, és ràpid. |
| Resta: incremental o diferencial | **Diferencial** | Per restaurar només calen 2 còpies (completa + última diferencial), en lloc de fins a 5 incrementals. Menys risc i més rapidesa. |
| Completa en divendres o diumenge | **Divendres a la nit** | Si falla, el dissabte encara hi ha temps de repetir-la abans del dilluns. Si es fa el diumenge i falla, el dilluns comencem sense còpia completa. |
| Afegir còpia mensual | **Sí, idea de l'Aitor i el Pol** | La guardem en un disc extern desconnectat (idea del Pol). Així tenim una còpia que cap virus pot tocar perquè no està connectada a res. |
| Equips clients | **Redirecció de carpetes** | Fa el que proposaven l'Aitor i el Pol (copiar Documents), però de forma automàtica: les carpetes ja viuen al servidor i entren a la seva còpia. |

---

### 2. Esquema 3-2-1 acordat

| Còpia | Suport | Ubicació | Què conté | Protecció |
|---|---|---|---|---|
| 1 (original) | Servidor Ubuntu | Oficina, armari del servidor | Dades de treball | — |
| 2 | **NAS** amb instantànies de només lectura | Oficina, **un altre armari** i un altre endoll | Volcats de BD, completes i diferencials | Les instantànies no es poden esborrar des del servidor |
| 3 | **Núvol** amb bloqueig d'objectes (immutable 30 dies) | Fora de l'empresa | Les mateixes còpies que el NAS | Ni un ransomware ni un usuari poden esborrar-les durant 30 dies |
| Extra | **Disc dur extern** desconnectat | Caixa forta o fora de l'oficina | Completa mensual | Està desconnectat: no es pot infectar |

- **3 còpies:** servidor, NAS i núvol (més el disc mensual com a còpia extra).
- **2 suports diferents:** NAS (disc local) i núvol (emmagatzematge d'objectes).
- **1 fora de l'empresa:** el núvol.
- **On és la còpia més recent?** Al **NAS de l'oficina**, perquè és la que es restaura més ràpid i ens permet complir l'RTO de 4 hores. Una còpia idèntica puja al núvol just després.

**La fibra és suficient?** 600 Mbps ≈ 75 MB/s.

| Pujada al núvol | Mida | Temps aproximat |
|---|---|---|
| Volcat de BD | 20 GB | ~5 minuts |
| Diferencial diària | 5–40 GB | 1–9 minuts |
| Completa setmanal (sense projectes tancats) | 220 GB | ~50 minuts |
| Primera còpia de tot (només un cop) | 420 GB | ~1,5 hores |

---

### 3. Calendari setmanal detallat

| Hora | Dilluns | Dimarts | Dimecres | Dijous | Divendres | Dissabte | Diumenge |
|---|---|---|---|---|---|---|---|
| 10:00 | BD | BD | BD | BD | BD | — | — |
| 12:00 | BD | BD | BD | BD | BD | — | — |
| 14:00 | BD | BD | BD | BD | BD | — | — |
| 16:00 | BD | BD | BD | BD | BD | — | — |
| 18:00 | BD | BD | BD | BD | BD | — | — |
| 20:00 | BD | BD | BD | BD | BD | — | — |
| 22:00 | BD | BD | BD | BD | BD | BD | BD |
| 23:00 | **DIF** | **DIF** | **DIF** | **DIF** | **COMP** | — | — |

**Llegenda:**

- **BD:** volcat complet de les bases de dades de comptabilitat i clients → NAS → núvol.
- **DIF:** còpia diferencial de projectes actius i carpetes personals (canvis des de l'última completa) → NAS → núvol.
- **COMP:** còpia completa de projectes actius, carpetes personals i BD → NAS → núvol.
- El dissabte i el diumenge només es fa el volcat de les 22:00, perquè no hi ha activitat.

**Altres tasques del calendari:**

| Quan | Què |
|---|---|
| Primer divendres de mes, després de la completa | Copiar la completa al **disc extern** i desconnectar-lo |
| Quan es tanca un projecte | Arxivar-lo una vegada al NAS i al núvol i treure'l de la còpia setmanal |
| Primer dilluns de mes | **Prova de restauració** (veure punt 4) |
| Cada matí | Revisar el correu d'avís del programari de còpies (correcte/error) |

**Retenció:**

| Còpia | Es guarda durant |
|---|---|
| Volcats de BD de cada 2 h | 7 dies al NAS i 30 dies al núvol (bloqueig immutable) |
| Volcat de BD de les 22:00 | 5 setmanes |
| Diferencials | 5 setmanes |
| Completes del divendres | 5 setmanes |
| Completa mensual al disc extern | 12 mesos |
| Projectes tancats | Indefinidament |

Guardem **5 setmanes** i no 4 perquè alguns mesos tenen 5 divendres; així sempre complim el mes mínim d'historial.

---

### 4. Estratègia de recuperació

**Ordre de restauració:** sempre es restaura primer el més crític.

1. Bases de dades de comptabilitat i clients (RTO 4 h).
2. Projectes actius.
3. Carpetes personals.
4. Projectes tancats (només si cal).

**Què fem segons el desastre:**

| Situació | D'on restaurem | Com ho fem | Temps estimat |
|---|---|---|---|
| Un usuari esborra un fitxer | Instantània del NAS | Es recupera el fitxer de la instantània d'ahir | Minuts |
| La base de dades es corromp | Últim volcat al NAS | Copiar el volcat (20 GB) i importar-lo | < 1 hora |
| S'espatlla el servidor | NAS | Instal·lar Ubuntu en un equip de reserva o una màquina virtual, restaurar primer les BD i després la resta | BD en ~2 h, tot en ~4–5 h |
| **Ransomware** | Núvol immutable o instantània del NAS anterior a l'atac | Desconnectar de la xarxa, netejar o reinstal·lar el servidor i restaurar una còpia neta | BD en ~2 h |
| Incendi o robatori a l'oficina | Núvol (i disc extern si el núvol fallés) | Muntar un servidor nou i baixar les dades del núvol. 20 GB de BD triguen ~5 min | BD en ~2–3 h |
| Un PC client s'espatlla | — | Reinstal·lar Windows 11: les carpetes ja són al servidor | ~1 hora |

**Prova de restauració mensual:** el primer dilluns de cada mes es restaura l'últim volcat de BD en una màquina virtual de proves i es cronometra. També es recupera un fitxer a l'atzar del núvol. Si la restauració de la BD triga més de 4 hores, el pla s'ha de revisar.

---

### 5. Compliment de l'RPO i l'RTO

| Dades | RPO demanat | RPO del pla | RTO demanat | RTO del pla | Compleix? |
|---|---|---|---|---|---|
| Comptabilitat i clients | 4 h | **2 h** (volcat cada 2 h) | 4 h | **< 2–3 h** | ✅ |
| Projectes actius | 24 h | **24 h** (diferencial cada nit) | — | ~4–5 h | ✅ |
| Carpetes personals | 24 h | **24 h** (diferencial cada nit) | — | ~4–5 h | ✅ |
| Projectes tancats | 24 h | **0** (ja no canvien) | — | Segons necessitat | ✅ |
| Retenció | 1 mes | **5 setmanes** (+ 12 mesos al disc extern) | — | — | ✅ |

**Conclusió:** combinant les tres propostes hem fet un pla que compleix tots els requisits. Del Sergi hem agafat els volcats cada 2 h, les diferencials i les còpies immutables. De l'Aitor, la còpia completa mensual. Del Pol, el disc extern desconnectat com a protecció extra contra el ransomware. I de tots tres, la idea de centralitzar les dades al servidor i no copiar els PC sencers.
