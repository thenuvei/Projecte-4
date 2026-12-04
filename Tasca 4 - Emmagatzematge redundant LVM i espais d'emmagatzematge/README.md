# Tasca 4 - Emmagatzematge redundant: LVM i espais d'emmagatzematge

**Alumne:** Sergi Novell Valls

[Enunciat original](https://github.com/SMX-0226SI/NF2AA2-GestioDiscos)

## Descripció

Prova de concepte per a un despatx d'advocats sobre emmagatzematge redundant amb màquines virtuals:

- **LVM a Zorin OS:** volum lògic amb muntatge automàtic (`/etc/fstab`), mirall `lvm_mirror` que aguanta la fallada d'un disc, instantània `lv_snapshot` i restauració, i ampliació de `lv_dades`.
- **Espais d'emmagatzematge a Windows 11:** pool de discos, espais de mirall, paritat (amb la comparativa d'eficiència) i mirall triple, i proves de fallada i reparació.

## Contingut de la carpeta

| Element | Què hi ha |
|---|---|
| [GestióDIscos.md](./GestióDIscos.md) | Documentació de les dues parts, amb comandes, explicacions i resultats |
| [img/](./img/) | Captures de cada pas |
