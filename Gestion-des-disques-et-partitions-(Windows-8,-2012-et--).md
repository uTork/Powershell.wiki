### Commande : Get-Partition
Pour afficher les partitions des disques. Éxécuter la commande suivante:  
```Powershell
Get-Partition
```
Pour afficher les détails d'une partition vous devez choisir le numero de la partition. Comme sur la commande suivante:  
```Powershell
Get-partition -partitionnumber "2"
```
Pour afficher la taille du disque en bytes. Éxécuter la commande suivante:  
```Powershell
(Get-partition -partitionnumber "2").size
```
Pour afficher la taille du disque en Gigabyte. Éxécuter la commande suivante:  
```Powershell
(Get-partition -partitionnumber "2").size/1gb
```
   
### Commande : New-Partition
Pour créé une nouvelle partition. Vous devez trouver les numero du disque dur que vous voulez utiliser pour créer la partition.  
La commande suivante permet d'afficher les disques dur et leurs numéro.
```Powershell
Get-Disk
```
Lorsque vous avez le numéro du disque et la taille en GB ou MB Vous éxécuter la commande suivante pour créer la partition.  
```Powershell
New-Partition -DiskNumber "0" -DriveLetter "r" -Size 1gb
```  
  
### Commande : Resize-Partition
Pour réduire ou grossir une partition. Vous devez éxécuter la commande suivante:  
```Powershell
resize-partition -DiskNumber 0 -PartitionNumber 3 -Size 2GB

```
  
### Commande : Remove-Partition
Pour supprimer une partition. Vous devez éxécuter la commande suivante:  
```Powershell
remove-partition -DiskNumber 0 -PartitionNumber 3

```
Pour supprimer une partition sans confirmation de suppression.
```Powershell
remove-partition -DiskNumber 0 -PartitionNumber 3 -confirm:$false

```
  
### Gestion des disques et partitions à distance
Pour lister les disques et partitions:
```Powershell
$serveur = "client10"

invoke-command -ComputerName $serveur -ScriptBlock {get-disk}
invoke-command -ComputerName $serveur -ScriptBlock {get-disk | foreach{$numero_disque = $_.number;Get-Partition -DiskNumber $numero_disque }}

```
Pour créer une partition:  
```Powershell
$serveur = "client10"

$nouvelle_size = 25GB
$numero_disque = "0"
$DriveLetter = "Z"

invoke-command -ComputerName $serveur -ScriptBlock {new-partition -DiskNumber $args[0] -DriveLetter $args[1] -Size $args[2]} -ArgumentList $numero_disque,$DriveLetter,$nouvelle_size  

```
Pour redimensionner une partition:  
```Powershell
$serveur = "client10"

$nouvelle_size = 25GB
$numero_disque = "0"
$partition_number = "2"

invoke-command -ComputerName $serveur -ScriptBlock {resize-partition -DiskNumber $args[0] -PartitionNumber $args[1] -Size $args[2]} -ArgumentList $numero_disque,$partition_number,$nouvelle_size  

```
Pour supprimer une partition. Vous devez éxécuter la commande suivante:  
```Powershell
$serveur = "client10"  
$numero_disque = "0"
$partition = "3"
  
invoke-command -ComputerName $serveur -ScriptBlock {remove-partition -DiskNumber $args[0] -PartitionNumber $args[1] -Confirm:$false} -ArgumentList $numero_disque,$partition 

```

