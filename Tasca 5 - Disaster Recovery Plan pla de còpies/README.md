# Tasca 5 - Disaster Recovery Plan: pla de còpies

**Alumne:** ⟨El teu nom⟩
**Company/a:** Jordi Evstegneev

[Enunciat original](https://github.com/SMX-0226SI/NF2AA2-PlaCopies/)

---

## Enunciat

L'empresa **Muntatges i Serveis Tècnics SL** ens demana una política de còpies de seguretat per al seu servidor de fitxers Ubuntu Server. El servidor guarda:

- Documents de projectes: 300 GB
- Bases de dades de comptabilitat i clients: 20 GB
- Carpetes personals: 100 GB

L'empresa també té 10 equips Windows 11 i una connexió de fibra simètrica de 600 Mbps.

**Requisits:**
- **RTO:** les dades de comptabilitat i clients han d'estar disponibles en menys de 4 hores.
- **RPO:** per a la majoria de dades es poden perdre com a màxim 24 hores, però per a comptabilitat i clients només 4 hores.
- **Retenció:** s'ha de guardar com a mínim un mes d'historial.

### Fase 1 (individual)

1. Què s'ha de copiar i amb quina prioritat? Cal fer còpia dels 10 clients?
2. Quin calendari i quin tipus de còpia (completa, diferencial o incremental) s'han de fer servir per a les dades crítiques?
3. Quins suports i quina ubicació s'han de fer servir? On s'ha de guardar físicament la còpia més recent (regla 3-2-1)?

### Fase 2 (grup)

Posar en comú les respostes, acordar un esquema 3-2-1 únic, fer un calendari setmanal detallat i definir l'estratègia de recuperació per complir l'RPO i l'RTO.

---

## Entregables

| Entregable | Fitxer |
|---|---|
| Respostes individuals (Fase 1) | [documentacio.md](./documentacio.md) |
| Proposta unificada (Fase 2) | ⟨pendent, de grup⟩ |
| Calendari setmanal i estratègia de recuperació | ⟨pendent, de grup⟩ |
