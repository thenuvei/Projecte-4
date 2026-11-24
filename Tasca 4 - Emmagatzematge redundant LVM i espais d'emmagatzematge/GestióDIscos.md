# Pràctica d'emmagatzematge: LVM a Zorin OS i Espais d'emmagatzematge a Windows 11

**Alumne:** Sergi Novell Valls
**Sistemes:** Zorin OS i Windows 11 a VirtualBox
**Data:** 22/11/2026 (LVM) i 23/11/2026 (Windows 11)

---

# 1. LVM amb Zorin OS

## 0. Preparació de l'entorn

| Disc | Mida | Ús |
|---|---|---|
| `sda` | 25 GB | Sistema |
| `sdb`, `sdc` | 10 GB | Discos inicials del VG (`lv_inicial` i `lvm_mirror`) |
| `sdd` | 10 GB | `lv_dades` |
| `sde` | 10 GB | `lv_snapshot` |

```bash
sudo apt update && sudo apt install -y lvm2
lsblk -d -o NAME,SIZE
```

Instal·lo les eines de LVM i comprovo el nom dels discos nous de 10 GB.

---

## 1.1. Configuració inicial i muntatge automàtic

### Creació del VG i del LV

![PV, VG i LV creats amb els dos discos](./img/captura-01.png)

```bash
sudo pvcreate /dev/sdb /dev/sdc
sudo vgcreate vg_smx /dev/sdb /dev/sdc
sudo lvcreate -i 2 -L 4G -n lv_inicial vg_smx
sudo mkfs.ext4 /dev/vg_smx/lv_inicial
sudo mkdir -p /mnt/lv_inicial
sudo pvs
sudo vgs
sudo lvs -o lv_name,vg_name,lv_size,devices vg_smx
```

Converteixo els dos discos en volums físics (PV) i creo el grup de volums `vg_smx`. Després creo el volum lògic `lv_inicial` de 4 GB repartit entre els dos discos (`-i 2`) i el formato en ext4. A la captura es veu el VG amb 2 PV i el LV a `/dev/sdb` i `/dev/sdc`.

### Muntatge automàtic amb `/etc/fstab`

![fstab i volum muntat després de reiniciar](./img/captura-02.png)

```bash
echo '/dev/vg_smx/lv_inicial  /mnt/lv_inicial  ext4  defaults,nofail  0  2' | sudo tee -a /etc/fstab
sudo systemctl daemon-reload
sudo mount -a
sudo reboot
uptime -p
grep vg_smx /etc/fstab
df -h /mnt/lv_inicial
```

Afegeixo el volum a `/etc/fstab` i reinicio. Després del reinici (`uptime` de pocs minuts) el volum està muntat sol a `/mnt/lv_inicial`. L'opció `nofail` evita que el sistema no arrenqui si falta el volum.

---

## 1.2. Alta disponibilitat (LVM Mirror)

### Creació del mirall

![Mirall lvm_mirror sincronitzat als dos discos](./img/captura-03.png)

```bash
sudo lvcreate --type raid1 -m 1 -L 3G -n lvm_mirror vg_smx /dev/sdb /dev/sdc
sudo mkfs.ext4 /dev/vg_smx/lvm_mirror
sudo mkdir -p /mnt/mirror
echo '/dev/vg_smx/lvm_mirror  /mnt/mirror  ext4  defaults,nofail  0  2' | sudo tee -a /etc/fstab
sudo systemctl daemon-reload
sudo mount -a
echo "Dades importants del mirall" | sudo tee /mnt/mirror/prova.txt
sudo lvs -a -o lv_name,lv_size,copy_percent,devices vg_smx
```

Creo el volum `lvm_mirror` de tipus RAID 1 (`-m 1` = una còpia extra). Cada còpia (`rimage_0` i `rimage_1`) és a un disc diferent i la sincronització és del 100 %.

### Simulació de la fallada d'un disc

![Disc sdc eliminat i dades del mirall accessibles](./img/captura-04a.png)

![Resultat després de simular la fallada](./img/captura-04b.png)

```bash
sudo umount /mnt/lv_inicial
sudo lvchange -an vg_smx/lv_inicial
echo 1 | sudo tee /sys/block/sdc/device/delete
lsblk -d -o NAME,SIZE
sudo lvs -a -o lv_name,lv_health_status,devices vg_smx
cat /mnt/mirror/prova.txt
echo "Escrit amb un disc avariat" | sudo tee /mnt/mirror/prova2.txt
```

Desactivo `lv_inicial` (no té còpia) i elimino el disc `sdc` del sistema en calent per simular que s'ha espatllat.

**Resultat:**
- `sdc` ja no surt a `lsblk` i LVM avisa que falta un PV.
- `lvm_mirror` queda en estat `partial` i una de les còpies surt a `[unknown]`.
- Tot i això, puc llegir `prova.txt` i escriure `prova2.txt`: les dades continuen disponibles gràcies a la còpia de `sdb`.

### Recuperació del mirall

![Mirall recuperat amb les dues còpies](./img/captura-05.png)

```bash
sudo reboot
sudo lvchange --refresh vg_smx/lvm_mirror
sudo lvs -a -o lv_name,copy_percent,lv_health_status,devices vg_smx
ls /mnt/mirror
```

En reiniciar, el disc torna a aparèixer i amb `--refresh` el mirall es torna a sincronitzar. Les dues còpies tornen a estar al 100 % i hi ha els dos fitxers.

---

## 1.3. Instantànies (snapshots) i restauració

### Ampliació del VG i creació de `lv_dades`

![VG amb 4 discos i lv_dades amb imatges](./img/captura-06.png)

```bash
sudo pvcreate /dev/sdd /dev/sde
sudo vgextend vg_smx /dev/sdd /dev/sde
sudo lvcreate -l 100%PVS -n lv_dades vg_smx /dev/sdd
sudo mkfs.ext4 /dev/vg_smx/lv_dades
sudo mkdir -p /mnt/dades
sudo mount /dev/vg_smx/lv_dades /mnt/dades
sudo wget -q -O /mnt/dades/foto1.jpg https://picsum.photos/id/10/800/600
sudo wget -q -O /mnt/dades/foto2.jpg https://picsum.photos/id/20/800/600
sudo wget -q -O /mnt/dades/foto3.jpg https://picsum.photos/id/30/800/600
sudo pvs
sudo lvs -o lv_name,lv_size,devices vg_smx
ls -lh /mnt/dades
```

Afegeixo els dos discos nous al VG (ara en té 4). Creo `lv_dades` amb tot el primer disc afegit (`sdd`), el formato, el munto i hi baixo tres imatges d'Internet.

### Creació del snapshot i dany del volum

![Snapshot creat i imatges esborrades](./img/captura-07.png)

```bash
sudo lvcreate -s -L 5G -n lv_snapshot vg_smx/lv_dades /dev/sde
sudo rm /mnt/dades/*.jpg
sudo lvs -o lv_name,origin,lv_size,data_percent,devices vg_smx
ls /mnt/dades
```

Creo el snapshot `lv_snapshot` al segon disc afegit (`sde`). El snapshot guarda l'estat de `lv_dades` en aquell moment. Després esborro les imatges per simular que les dades originals s'han fet malbé. A la captura es veu el snapshot amb origen `lv_dades` i la carpeta buida.

### Restauració del snapshot

![Snapshot abans del merge](./img/captura-08a.png)

![Imatges restaurades després del merge](./img/captura-08b.png)

```bash
sudo umount /mnt/dades
sudo lvconvert --merge vg_smx/lv_snapshot
sudo mount /dev/vg_smx/lv_dades /mnt/dades
sudo lvs -o lv_name,origin,lv_size,devices vg_smx
ls -lh /mnt/dades
```

Per restaurar, desmunto el volum i faig `lvconvert --merge`, que torna `lv_dades` a l'estat del snapshot. Després de muntar-lo, les tres imatges tornen a ser-hi i el snapshot desapareix perquè s'ha fusionat amb l'original.

---

## 1.4. Escalabilitat (ampliació del volum)

### Abans d'ampliar

![Espai lliure del VG i mida de lv_dades abans](./img/captura-09.png)

```bash
sudo vgs
df -h /mnt/dades
```

El VG té 19,98 GB lliures i `lv_dades` fa 10 GB (9,8 GB a `df`).

### Ampliació

![lv_dades abans i després de l'ampliació](./img/captura-10a.png)

![lv_dades ampliat i muntat](./img/captura-10b.png)

```bash
sudo lvextend -r -l +100%FREE vg_smx/lv_dades
sudo vgs
sudo lvs -o lv_name,lv_size,devices vg_smx/lv_dades
df -h /mnt/dades
ls /mnt/dades
```

Amplio `lv_dades` amb tot l'espai lliure del VG. L'opció `-r` també amplia el sistema de fitxers (ext4) sense desmuntar-lo.

**Resultat:**
- `lv_dades` passa de 10 GB a 29,98 GB (30 GB a `df`) i ara ocupa espai de quatre discos (`sdd`, `sde`, `sdb` i `sdc`).
- El VG es queda sense espai lliure (`VFree` = 0).
- El volum continua muntat a `/mnt/dades` amb les imatges.

---

# 2. Espais d'emmagatzematge a Windows 11

## 0. Preparació de l'entorn

Amb la MV apagada, he afegit 3 discos de 10 GB al controlador SATA de VirtualBox (`W11 C.A_1.vdi`, `W11 C.A_2.vdi` i `W11 C.A_3.vdi`, als ports 2, 3 i 4). Totes les comandes s'executen a PowerShell com a administrador.

---

## 2.1. Creació del pool d'emmagatzematge

![Pool-SMX creat amb tres discos](./img/captura-11.png)

```powershell
New-StoragePool -FriendlyName "Pool-SMX" -StorageSubSystemFriendlyName "Windows Storage*" -PhysicalDisks (Get-PhysicalDisk -CanPool $true)
Get-StoragePool -FriendlyName "Pool-SMX" | Format-Table FriendlyName, OperationalStatus, HealthStatus, @{n='Mida(GB)';e={[math]::Round($_.Size/1GB,1)}}
Get-StoragePool -FriendlyName "Pool-SMX" | Get-PhysicalDisk | Sort-Object DeviceId | Format-Table DeviceId, FriendlyName, @{n='Mida(GB)';e={[math]::Round($_.Size/1GB,1)}}, OperationalStatus
```

Creo el pool `Pool-SMX` amb tots els discos disponibles. A la captura es veu el pool `Healthy` amb 28,5 GB i els 3 discos de 10 GB a dins, en estat correcte.

![Vista inicial del pool a la consola](./img/captura-12.png)

Vista del pool a Panell de control → Espais d'emmagatzematge, amb les 3 unitats físiques.

---

## 2.2. Resiliència de mirall

### Creació de l'espai `Mirall`

![Espai Mirall amb dos discos](./img/captura-13.png)

```powershell
$discos = Get-StoragePool -FriendlyName "Pool-SMX" | Get-PhysicalDisk | Sort-Object DeviceId | Select-Object -First 2
New-VirtualDisk -StoragePoolFriendlyName "Pool-SMX" -FriendlyName "Mirall" -ResiliencySettingName Mirror -NumberOfDataCopies 2 -Size 5GB -ProvisioningType Fixed -PhysicalDisksToUse $discos
Get-VirtualDisk -FriendlyName "Mirall" | Get-Disk | Initialize-Disk -PartitionStyle GPT -PassThru | New-Partition -DriveLetter M -UseMaximumSize | Format-Volume -FileSystem NTFS -NewFileSystemLabel "Mirall" -Confirm:$false
Set-Content M:\prova.txt "Dades importants del mirall"
Copy-Item C:\Windows\Web\Wallpaper\Windows\*.jpg M:\
Get-VirtualDisk -FriendlyName "Mirall" | Format-Table FriendlyName, ResiliencySettingName, NumberOfDataCopies, OperationalStatus, HealthStatus
Get-VirtualDisk -FriendlyName "Mirall" | Get-PhysicalDisk | Format-Table DeviceId, FriendlyName
dir M:\
```

Creo un espai de 5 GB amb mirall de 2 còpies fent servir només dos discos (DeviceId 1 i 2). El formato com a unitat `M:` i hi copio fitxers (`prova.txt` i dues imatges).

### Comprovació davant fallada de disc

![Disc perdut i Mirall degradat però accessible](./img/captura-14.png)

```powershell
Get-PhysicalDisk | Sort-Object DeviceId | Format-Table DeviceId, FriendlyName, OperationalStatus, HealthStatus
Get-VirtualDisk | Format-Table FriendlyName, OperationalStatus, HealthStatus
Get-Content M:\prova.txt
```

Amb la MV apagada he desconnectat `W11 C.A_2.vdi` (DeviceId 2) a VirtualBox i he tornat a engegar.

**Resultat:**
- Un disc surt com a `Lost Communication`.
- L'espai `Mirall` queda en estat `Degraded` / `Warning`.
- La unitat `M:` continua funcionant i es pot llegir `prova.txt`: el mirall ofereix alta disponibilitat.

![Avís a la consola d'Espais d'emmagatzematge](./img/captura-15.png)

La consola gràfica també avisa del problema: el pool i l'espai `Mirall` surten en groc amb «Advertencia» i indica quin disc té el problema (pel número de sèrie), cosa que facilita el manteniment.

### Reparació

![Mirall reparat](./img/captura-16.png)

```powershell
Get-VirtualDisk -FriendlyName "Mirall" | Repair-VirtualDisk
Get-PhysicalDisk | Sort-Object DeviceId | Format-Table DeviceId, OperationalStatus, HealthStatus
Get-VirtualDisk | Format-Table FriendlyName, OperationalStatus, HealthStatus
```

Torno a connectar el disc al mateix port, reparo l'espai i torna a estar `Healthy`.

---

## 2.3. Resiliència de paritat

### Creació de l'espai `Paritat`

![Espai Paritat amb tres discos i espai ocupat](./img/captura-17.png)

```powershell
New-VirtualDisk -StoragePoolFriendlyName "Pool-SMX" -FriendlyName "Paritat" -ResiliencySettingName Parity -NumberOfColumns 3 -PhysicalDiskRedundancy 1 -Size 5GB -ProvisioningType Fixed
Get-VirtualDisk -FriendlyName "Paritat" | Get-Disk | Initialize-Disk -PartitionStyle GPT -PassThru | New-Partition -DriveLetter P -UseMaximumSize | Format-Volume -FileSystem NTFS -NewFileSystemLabel "Paritat" -Confirm:$false
Set-Content P:\prova.txt "Dades de l'espai de paritat"
Copy-Item C:\Windows\Web\Wallpaper\Windows\*.jpg P:\
Get-VirtualDisk | Format-Table FriendlyName, ResiliencySettingName, @{n='Mida(GB)';e={$_.Size/1GB}}, @{n='Ocupa al pool(GB)';e={$_.FootprintOnPool/1GB}}, HealthStatus
Get-VirtualDisk -FriendlyName "Paritat" | Get-PhysicalDisk | Format-Table DeviceId, FriendlyName
```

Creo un espai amb paritat repartit entre els 3 discos (`-NumberOfColumns 3`) i el formato com a `P:`. Tot i demanar 5 GB, Windows l'arrodoneix a 6 GB.

**Eficiència d'espai (mirall vs paritat):**

| Espai | Mida útil | Ocupa al pool | Aprofitament |
|---|---|---|---|
| Mirall (2 còpies) | 5 GB | 10 GB | 50 % |
| Paritat (3 discos) | 6 GB | 9 GB | ≈ 67 % |

A PowerShell surt una mica més (11,5 GB) perquè Windows hi reserva una mica d'espai extra, però a la consola d'Espais d'emmagatzematge surt que ocupa 9 GB (captura 21a).

- El mirall guarda tota la informació dues vegades, així que perd la meitat de l'espai.
- La paritat guarda les dades en 2 discos i informació de paritat en el tercer, així que només "perd" 1 de cada 3 parts.
- La paritat aprofita millor l'espai, però és més lenta escrivint perquè ha de calcular la paritat.

### Comprovació davant fallada de disc

![Disc perdut i Paritat degradada però accessible](./img/captura-18.png)

```powershell
Get-PhysicalDisk | Sort-Object DeviceId | Format-Table DeviceId, OperationalStatus, HealthStatus
Get-VirtualDisk | Format-Table FriendlyName, ResiliencySettingName, OperationalStatus, HealthStatus
Get-Content P:\prova.txt
dir P:\
```

He desconnectat `W11 C.A_3.vdi` (DeviceId 3) amb la MV apagada.

**Resultat:**
- Un disc surt com a `Lost Communication`.
- L'espai `Paritat` queda `Degraded`, però `P:` funciona i els fitxers es poden llegir (es reconstrueixen amb la paritat).
- `Mirall` també surt `Degraded` perquè tenia una part de les dades al disc 3, però `M:` continua funcionant.

```powershell
Get-VirtualDisk -FriendlyName "Paritat" | Repair-VirtualDisk
Get-VirtualDisk -FriendlyName "Mirall" | Repair-VirtualDisk
```

Després de tornar a connectar el disc, reparo els dos espais i tornen a estar `Healthy`.

---

## 2.4. Resiliència de mirall triple

### Creació de l'espai `MirallTriple`

![Pool amb cinc discos i MirallTriple](./img/captura-19.png)

```powershell
Add-PhysicalDisk -StoragePoolFriendlyName "Pool-SMX" -PhysicalDisks (Get-PhysicalDisk -CanPool $true)
New-VirtualDisk -StoragePoolFriendlyName "Pool-SMX" -FriendlyName "MirallTriple" -ResiliencySettingName Mirror -NumberOfDataCopies 3 -Size 4GB -ProvisioningType Fixed
Get-VirtualDisk -FriendlyName "MirallTriple" | Get-Disk | Initialize-Disk -PartitionStyle GPT -PassThru | New-Partition -DriveLetter T -UseMaximumSize | Format-Volume -FileSystem NTFS -NewFileSystemLabel "MirallTriple" -Confirm:$false
Set-Content T:\prova.txt "Dades del mirall triple"
Copy-Item C:\Windows\Web\Wallpaper\Windows\*.jpg T:\
Get-StoragePool -FriendlyName "Pool-SMX" | Get-PhysicalDisk | Sort-Object DeviceId | Format-Table DeviceId, @{n='Mida(GB)';e={[math]::Round($_.Size/1GB,1)}}, OperationalStatus
Get-VirtualDisk | Format-Table FriendlyName, ResiliencySettingName, NumberOfDataCopies, PhysicalDiskRedundancy, @{n='Mida(GB)';e={$_.Size/1GB}}, @{n='Ocupa al pool(GB)';e={$_.FootprintOnPool/1GB}}
```

El mirall triple necessita un mínim de 5 discos al pool, així que amb la MV apagada he afegit 2 discos més de 10 GB (`W11 C.A_4.vdi` i `W11 C.A_5.vdi`, als ports 5 i 6). Creo un espai de 4 GB amb 3 còpies (`PhysicalDiskRedundancy = 2`), que ocupa uns 12 GB al pool (3 còpies de 4 GB). L'aprofitament és del 33 %.

### Comprovació davant fallada de dos discos

![Dos discos perduts i MirallTriple accessible](./img/captura-20.png)

```powershell
Get-PhysicalDisk | Sort-Object DeviceId | Format-Table DeviceId, OperationalStatus, HealthStatus
Get-VirtualDisk | Format-Table FriendlyName, ResiliencySettingName, OperationalStatus, HealthStatus
Get-Content T:\prova.txt
dir T:\
```

`MirallTriple` fa servir els discos 3, 4 i 5. Abans he marcat els ports SATA com a connectables en calent a VirtualBox, i després he desconnectat `W11 C.A_4.vdi` i `W11 C.A_5.vdi` alhora amb la MV encesa, com si s'espatllessin dos discos.

**Resultat:**
- Dos discos surten com a `Lost Communication`.
- `MirallTriple` queda `Degraded`, però `T:` funciona i els fitxers es poden llegir.
- `Mirall` i `Paritat` també surten `Degraded` perquè també tenien dades en aquests discos, però continuen funcionant.
- El mirall triple aguanta la fallada de **dos discos** a la vegada (el mirall normal i la paritat només n'aguanten un).

```powershell
Get-VirtualDisk -FriendlyName "MirallTriple" | Repair-VirtualDisk
Get-VirtualDisk -FriendlyName "Mirall" | Repair-VirtualDisk
Get-VirtualDisk -FriendlyName "Paritat" | Repair-VirtualDisk
```

Després de tornar a connectar els discos, reparo els tres espais i tots tornen a estar `Healthy`.

---

## 2.5. Demostració de la gestió

![Estat final del pool i dels espais a la consola](./img/captura-21a.png)

![Estat final de les unitats físiques a la consola](./img/captura-21b.png)

Des de Panell de control → Espais d'emmagatzematge es veu l'estat del pool (36 GB usats de 47,4 GB), l'estat i l'espai que ocupa cada espai i el percentatge que fa servir cada disc. Ara tot surt amb «Aceptar». Quan falla un disc, la consola mostra un avís i indica quin disc s'ha de canviar (captura 15), cosa que fa el manteniment molt fàcil.
