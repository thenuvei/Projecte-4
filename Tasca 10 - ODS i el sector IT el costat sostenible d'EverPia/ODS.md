# Tasca 10 - ODS i el sector IT el costat sostenible d'EverPia

**Informe per a:** DigiCore
**Elaborat per:** EverPia (Sergi Novell i Jordi Evstegneev)
**Data:** 30/11/2026

[⬅ Tornar al README de la tasca](./README.md)

---

## Índex

0. [Exercici d'escalfament](#0-exercici-descalfament)
1. [Sostenibilitat, ODS i ASG](#1-sostenibilitat-ods-i-asg)
2. [ODS seleccionats i bones pràctiques](#2-ods-seleccionats-i-bones-pràctiques)
3. [Taula 1. ODS, acció i aspecte ASG](#3-taula-1-ods-acció-i-aspecte-asg)
4. [Taula 2. Impacte en els grups d'interès](#4-taula-2-impacte-de-cada-acció-en-els-grups-dinterès)
5. [Beneficis socials, ambientals i econòmics](#5-beneficis-socials-ambientals-i-econòmics)
6. [Conclusió](#6-conclusió)

---

## 0. Exercici d'escalfament

| # | Mesura | ASG | Per què |
|---|---|:---:|---|
| 1 | Configurar els equips perquè s'apaguin automàticament a la nit | 🟢 **A** | Redueix el consum d'energia |
| 2 | Oferir horari flexible per conciliar la vida laboral i familiar | 🔵 **S** | Millora les condicions de les persones treballadores |
| 3 | Tenir un protocol per protegir les dades personals dels clients | 🟣 **G** | És una norma interna de control i compliment legal (RGPD) |
| 4 | Portar els equips vells a un gestor autoritzat de residus electrònics | 🟢 **A** | Evita la contaminació i permet reciclar materials |
| 5 | Publicar cada any un informe amb els resultats i els objectius | 🟣 **G** | És transparència i rendició de comptes de l'empresa |
| 6 | Fer processos de selecció sense foto al currículum | 🔵 **S** | Garanteix la igualtat d'oportunitats |
| 7 | Tenir un codi ètic que prohibeixi acceptar regals dels proveïdors | 🟣 **G** | Prevé la corrupció i els conflictes d'interès |
| 8 | Contractar l'electricitat amb una comercialitzadora 100 % renovable | 🟢 **A** | Redueix les emissions de CO₂ |

---

## 1. Sostenibilitat, ODS i ASG

### Què és la sostenibilitat?

El **desenvolupament sostenible** consisteix a *satisfer les necessitats del present sense comprometre la capacitat de les generacions futures de satisfer les seves* (Informe Brundtland, ONU, 1987). Té tres dimensions que s'han d'equilibrar: **ambiental**, **social** i **econòmica**.

### Què són els ODS?

Els **Objectius de Desenvolupament Sostenible** són 17 objectius que l'ONU va aprovar el 2015 dins l'**Agenda 2030**. Marquen les metes globals que governs, empreses i ciutadania han d'assolir: acabar amb la pobresa, protegir el planeta, garantir la igualtat, etc.

### Què són els criteris ASG?

Els ODS diuen **cap a on** hem d'anar. Els criteris **ASG** (en anglès, *ESG*) serveixen per **mesurar com ho fa una empresa** concreta. Els fan servir els inversors i els clients, com ara DigiCore, per avaluar els proveïdors.

| Aspecte | Pregunta clau | Exemples al sector IT |
|---|---|---|
| 🟢 **A**mbiental | Com afecta l'empresa el planeta? | Consum energètic dels servidors, residus electrònics, emissions de CO₂ |
| 🔵 **S**ocial | Com tracta les persones? | Igualtat de gènere, conciliació, teletreball, formació, salut laboral |
| 🟣 **G**overnança | Com es gestiona i es controla? | Ètica, transparència, ciberseguretat, protecció de dades, compliment legal |

### Per què els ODS són importants al sector IT?

- Els **centres de dades** consumeixen molta electricitat, al voltant de l'1,5 % de l'electricitat mundial segons l'Agència Internacional de l'Energia (2025), i aquest consum creix amb el núvol i la IA.
- El **maquinari** (portàtils, servidors, mòbils) es renova sovint i genera residus electrònics difícils de reciclar.
- El sector té **poques dones** i això fa que perdi talent.
- Les empreses IT gestionen **dades de clients**, de manera que la seguretat i l'ètica són part del servei.

---

## 2. ODS seleccionats i bones pràctiques

Hem triat tres ODS que cobreixen les preocupacions de DigiCore (energia, igualtat i bona gestió) i els tres aspectes ASG:

| ODS | Nom | Per què és rellevant per a EverPia |
|:---:|---|---|
| ⚡ **ODS 7** | Energia assequible i no contaminant | Els servidors i el CPD que gestionem per als clients són la nostra principal font de consum energètic |
| ♀️ **ODS 5** | Igualtat de gènere | El sector IT té una presència femenina baixa i DigiCore ens demana com tractem les persones |
| ⚖️ **ODS 16** | Pau, justícia i institucions sòlides | Treballem amb dades i sistemes dels clients: l'ètica, la transparència i la seguretat són imprescindibles |

### Relació entre ODS, accions i aspectes ASG

```mermaid
flowchart LR
    ODS7["⚡ ODS 7<br/>Energia neta"]
    ODS5["♀️ ODS 5<br/>Igualtat de gènere"]
    ODS16["⚖️ ODS 16<br/>Institucions sòlides"]

    A1["7.1 Virtualitzar i<br/>consolidar servidors"]
    A2["7.2 CPD amb energia<br/>100 % renovable"]
    A3["7.3 Informe de consum<br/>i CO₂ per client"]
    A4["5.1 Pla d'igualtat amb<br/>auditoria salarial"]
    A5["5.2 Programa de mentoria<br/>per a noies de FP"]
    A6["16.1 Canal de denúncies<br/>confidencial"]
    A7["16.2 Certificació<br/>ISO/IEC 27001"]

    A["🟢 Ambiental"]
    S["🔵 Social"]
    G["🟣 Governança"]

    ODS7 --> A1 & A2 & A3
    ODS5 --> A4 & A5
    ODS16 --> A6 & A7

    A1 --> A
    A2 --> A
    A3 --> G
    A4 --> S
    A5 --> S
    A6 --> G
    A7 --> G
```

> Un mateix ODS no correspon sempre a una sola lletra ASG. Per exemple, l'acció 7.3 contribueix a l'ODS 7 (energia), però és una mesura de **governança**, perquè el que fa és mesurar i informar amb transparència.

### Accions concretes

#### ⚡ ODS 7. Energia assequible i no contaminant

- **7.1 Virtualitzar i consolidar els servidors físics.** Agrupar els serveis que ara funcionen en diversos servidors infrautilitzats en pocs hosts amb un hipervisor (Proxmox VE, VMware o Hyper-V) i apagar els servidors que sobrin.
- **7.2 Allotjar els serveis dels clients en un centre de dades amb energia 100 % renovable.** Triar un proveïdor de *hosting* o colocació amb garanties d'origen renovable i un PUE baix (≤ 1,4), que indica que gairebé tota l'energia va als equips i no a la refrigeració.
- **7.3 Mesurar i informar a cada client del consum i les emissions dels seus serveis.** Instal·lar PDU amb mesura de consum al CPD i enviar a cada client un informe semestral amb els kWh i els kg de CO₂ associats als seus serveis.

#### ♀️ ODS 5. Igualtat de gènere

- **5.1 Pla d'igualtat amb auditoria salarial anual.** Revisar cada any els sous per categoria i gènere, corregir les bretxes que no estiguin justificades i fixar objectius de promoció femenina a llocs tècnics i de direcció.
- **5.2 Programa de mentoria i pràctiques per atraure noies a la FP d'informàtica.** Fer un conveni amb instituts de la zona per oferir xerrades, visites i places de pràctiques, amb tècniques d'EverPia que facin de mentores i referents.

#### ⚖️ ODS 16. Pau, justícia i institucions sòlides

- **16.1 Canal de denúncies intern confidencial.** Habilitar un canal (formulari web xifrat) on treballadors, clients i proveïdors puguin informar de fraus, assetjament o incompliments sense patir represàlies. El gestiona una persona responsable independent, tal com demana la Llei 2/2023 de protecció de les persones informants.
- **16.2 Implantar i certificar un SGSI segons la norma ISO/IEC 27001.** Crear un sistema de gestió de la seguretat de la informació amb anàlisi de riscos, control d'accessos amb MFA, còpies de seguretat verificades, gestió d'incidents i una auditoria externa anual. Així es garanteix el compliment del RGPD amb les dades de DigiCore.

---

## 3. Taula 1. ODS, acció i aspecte ASG

| ODS | Acció concreta | Aspecte ASG | Per què l'hem classificat així? |
|:---:|---|:---:|---|
| *ODS 12* | *Allargar la vida dels portàtils ampliant memòria RAM i disc en lloc de comprar-ne de nous* | *A* | *Redueix els residus electrònics i el consum de materials (exemple de l'enunciat).* |
| ODS 7 | 7.1 Virtualitzar i consolidar els servidors físics en pocs hosts | 🟢 **A** | Menys màquines enceses consumeixen menys electricitat i refrigeració, i es compra menys maquinari. |
| ODS 7 | 7.2 Allotjar els serveis en un centre de dades 100 % renovable i amb PUE baix | 🟢 **A** | Redueix directament les emissions de CO₂ associades als serveis que prestem. |
| ODS 7 | 7.3 Informe semestral de consum (kWh) i emissions (CO₂) per a cada client | 🟣 **G** | No estalvia energia per si sol: és una mesura de transparència i rendició de comptes cap al client. |
| ODS 5 | 5.1 Pla d'igualtat amb auditoria salarial anual i objectius de promoció | 🔵 **S** | Millora les condicions i les oportunitats de les persones treballadores. |
| ODS 5 | 5.2 Mentoria i pràctiques per atraure noies a la FP d'informàtica | 🔵 **S** | Té impacte en la comunitat i en l'accés igualitari a l'ocupació tecnològica. |
| ODS 16 | 16.1 Canal de denúncies intern confidencial | 🟣 **G** | És un mecanisme de control intern que prevé el frau i les males pràctiques. |
| ODS 16 | 16.2 SGSI certificat ISO/IEC 27001 i compliment del RGPD | 🟣 **G** | Organitza la gestió de riscos i el compliment legal de l'empresa amb una auditoria externa. |

**Resum:** 2 accions ambientals (A), 2 de socials (S) i 3 de governança (G). Hi ha almenys una acció de cada lletra.

---

## 4. Taula 2. Impacte de cada acció en els grups d'interès

**Llegenda:** **+** benefici · **–** esforç, cost o pèrdua · **–/+** primer un esforç i després un benefici

| Acció | Grup d'interès | Com l'afecta | Efecte |
|---|---|---|:---:|
| **7.1 Virtualitzar servidors** | Direcció i propietaris | Inversió inicial en hosts i formació, però després paga menys llum i menys maquinari | –/+ |
| | Departament de TI | Hores de migració i aprendre l'hipervisor. Després gestiona tot des d'una sola consola | –/+ |
| | Treballadors | Petites aturades programades durant la migració | – |
| | Proveïdors de maquinari | Venen menys servidors físics | – |
| | Client (DigiCore) | Serveis amb alta disponibilitat i menys consum associat | + |
| | Societat (medi ambient) | Menys electricitat consumida i menys residus electrònics | + |
| **7.2 CPD 100 % renovable** | Direcció i propietaris | El *hosting* verd pot ser una mica més car | – |
| | Departament de TI | Ha de planificar i fer la migració al nou CPD | – |
| | Proveïdor de *hosting* actual | Perd el contracte si no ofereix energia renovable | – |
| | Nou proveïdor de *hosting* verd | Guanya un client | + |
| | Client (DigiCore) | Redueix les emissions indirectes de la seva cadena de proveïdors (abast 3) | + |
| | Societat (medi ambient) | Menys emissions de CO₂ | + |
| **7.3 Informe de consum i CO₂** | Departament de TI | Instal·lar PDU amb mesura, recollir dades i preparar l'informe | – |
| | Direcció i propietaris | Té dades per decidir on estalviar i un argument comercial davant dels clients | + |
| | Client (DigiCore) | Pot incloure les dades al seu informe de sostenibilitat | + |
| | Societat | Més transparència sobre l'impacte real del sector IT | + |
| **5.1 Pla d'igualtat i auditoria salarial** | Treballadores | Sous justos i més oportunitats de promoció | + |
| | Tots els treballadors | Hores de formació en igualtat, però un entorn de treball més just | –/+ |
| | Direcció i Recursos Humans | Cost d'ajustar salaris i temps per fer l'auditoria cada any | – |
| | Client (DigiCore) | Treballa amb un proveïdor socialment responsable i amb menys risc reputacional | + |
| | Societat | Contribueix a reduir la bretxa salarial | + |
| **5.2 Mentoria per a noies de FP** | Treballadores mentores | Dediquen hores a xerrades i tutories, a més de la feina habitual | – |
| | Direcció i propietaris | Cost en hores, però accés a talent futur i millor imatge | –/+ |
| | Instituts i alumnat | Places de pràctiques i referents femenins al sector | + |
| | Societat | Més dones a les professions tecnològiques | + |
| **16.1 Canal de denúncies** | Treballadors | Poden informar d'irregularitats amb confidencialitat i sense represàlies | + |
| | Direcció i propietaris | Cost de mantenir el canal i de fer investigacions, però detecta problemes aviat | –/+ |
| | Proveïdors | Han de complir el codi ètic, i també poden fer servir el canal | –/+ |
| | Client (DigiCore) | Té més confiança en un proveïdor que actua contra el frau | + |
| **16.2 ISO/IEC 27001 i RGPD** | Direcció i propietaris | Cost de la consultoria, la certificació i l'auditoria externa anual | – |
| | Departament de TI | Més procediments, documentació i revisions periòdiques | – |
| | Treballadors | Formació en ciberseguretat, MFA i polítiques de contrasenyes més estrictes | – |
| | Client (DigiCore) | Les seves dades estan protegides i el proveïdor compleix els seus requisits de seguretat | + |
| | Societat (usuaris finals) | Les dades personals estan més ben protegides contra filtracions | + |

> **Observació:** en totes les accions hi ha algun grup que ha de fer un esforç. El cost recau sobretot en la **direcció** (inversió) i en el **departament de TI** (hores de feina). Els beneficis van sobretot al **client**, a la **societat** i, a mitjà termini, a la mateixa empresa.

---

## 5. Beneficis socials, ambientals i econòmics

| 🟢 Ambientals | 🔵 Socials | 💶 Econòmics |
|---|---|---|
| Menys consum elèctric gràcies a la virtualització | Igualtat salarial i d'oportunitats a la plantilla | Factura elèctrica més baixa i menys compra de maquinari |
| Menys emissions de CO₂ amb un CPD renovable | Més dones formades i contractades al sector IT | Contracte amb DigiCore més segur, perquè complim els criteris ASG |
| Menys residus electrònics perquè hi ha menys servidors físics | Entorn de treball més segur i ètic amb el canal de denúncies | Menys risc de sancions (RGPD) i d'incidents de seguretat costosos |
| Dades reals per continuar reduint l'impacte | Protecció de les dades personals de clients i usuaris | Avantatge competitiu davant de proveïdors sense certificacions |

---

## 6. Conclusió

A DigiCore li interessa treballar amb un proveïdor amb bones pràctiques ASG per tres motius. Redueix l'impacte ambiental de la seva pròpia cadena de proveïdors i en té dades per presentar-les. Treballa amb una empresa que tracta les persones amb igualtat. I confia les seves dades a un proveïdor amb controls de seguretat i ètica auditats. Un proveïdor ASG és un **soci més segur, transparent i preparat per al futur**, i això redueix els riscos de DigiCore i reforça la seva reputació.
