### Lister les partages sur L'ordinateur locale
  
```Powershell
Get-SmbShare
```

### Afficher les noms des partage
  
```Powershell
(Get-SmbShare).name
```

### Afficher le nom d'un seul partage
  
```Powershell

(Get-SmbShare -Name ADMIN$).name
```
  
### Afficher les accès aux partage (permissions de partage. Pas NTFS)
  
```Powershell
Get-SmbShareAccess -Name admin$
```
```text
Name   ScopeName AccountName              AccessControlType AccessRight
----   --------- -----------              ----------------- -----------
ADMIN$ *         BUILTIN\Administrators   Allow             Full       
ADMIN$ *         BUILTIN\Backup Operators Allow             Full       
ADMIN$ *         NT AUTHORITY\INTERACTIVE Allow             Full      
```

### Créé un nouveau partage sur l'ordinateur locale. Le dossier c:\power sera utiliser

```Powershell
New-SmbShare -Name power$ -Path c:\power -Description "Partage Powershell" -FullAccess "Domain.local\sebastien.maltais"
```

### Supression d'un partage sur l'ordinateur locale. Supression du partage POWER$

```Powershell
Remove-SmbShare -Name power$ -Force
```

### Ajout de permissions sur le partage (non ntfs)
```Powershell
Grant-SmbShareAccess -Name power$ -AccessRight FULL -AccountName "alcan.local\sebastien.maltais" -Confirm -Force
```
```text
Name   ScopeName AccountName             AccessControlType AccessRight
----   --------- -----------             ----------------- -----------
power$ *         Everyone                Allow             Read       
power$ *         ALCAN\sebastien.maltais Allow             Full 
```

### Supression de permissions sur le partage (non ntfs)(enlève le groupe everyone de sur le share)

```Powershell
Revoke-SmbShareAccess -Name power$ -AccountName Everyone -Confirm -Force
```
```text
Name   ScopeName AccountName             AccessControlType AccessRight
----   --------- -----------             ----------------- -----------
power$ *         ALCAN\sebastien.maltais Allow             Full       
```

# Gestion des partages à distance
### Lister les partages sur L'ordinateur distant
  
```Powershell
$ordinateur = "client" 
Invoke-Command -ComputerName $ordinateur -ScriptBlock {Get-SmbShare}
```

### Afficher les noms des partages à distant
  
```Powershell
$ordinateur = "client"
Invoke-Command -ComputerName $ordinateur -ScriptBlock {(Get-SmbShare).name}
```

### Afficher le nom d'un seul partage sur l'ordinateur distant
  
```Powershell
$ordinateur = "client"
Invoke-Command -ComputerName $ordinateur -ScriptBlock {(Get-SmbShare -Name ADMIN$).name}
```

### Afficher les accès aux partage sur l'ordinateur distant (permissions de partage. Pas NTFS)
  
```Powershell
$ordinateur = "client"
Invoke-Command -ComputerName $ordinateur -ScriptBlock {Get-SmbShareAccess -Name admin$}
```
```text
Name   ScopeName AccountName              AccessControlType AccessRight
----   --------- -----------              ----------------- -----------
ADMIN$ *         BUILTIN\Administrators   Allow             Full       
ADMIN$ *         BUILTIN\Backup Operators Allow             Full       
ADMIN$ *         NT AUTHORITY\INTERACTIVE Allow             Full      
```

### Créé un nouveau partage sur l'ordinateur distant. Le dossier c:\power sera utiliser

```Powershell
$ordinateur = "client"
$share_name = "power$"
$share_path = "c:\power"
$description = "Partage Powershell"
$access = "Domain.local\sebastien.maltais"

Invoke-Command -ComputerName $ordinateur -ScriptBlock {New-SmbShare -Name $args[0] -Path $args[1] -Description $args[2] -FullAccess $args[3]} -argumentlist $share_name,$share_path,$description,$access
```

### Suppression du partage POWER$ sur l'ordinateur distant.

```Powershell
$ordinateur = "client"
$share_name = "power$"
Invoke-Command -ComputerName $ordinateur -ScriptBlock {Remove-SmbShare -Name $args[0] -Force} -argumentlist $share_name
```

### Ajout de permissions sur le partage POWER$ de l'ordinateur distant (non ntfs)

```Powershell
$ordinateur = "client"
$share_name = "power$"
$access_right = "FULL"
$account = "domain.local\sebastien.maltais"
Invoke-Command -ComputerName $ordinateur -ScriptBlock {Grant-SmbShareAccess -Name $args[0] -AccessRight $args[1] -AccountName $args[2] -Confirm -Force} -argumentlist $share_name,$access_right,$account
```

### Suppression de permissions sur le partage POWER$ de l'ordinateur distant (non ntfs)

```Powershell
$ordinateur = "client"
$share_name = "power$"
$account = "everyone"
Invoke-Command -ComputerName $ordinateur -ScriptBlock {Revoke-SmbShareAccess -Name $args[0] -AccountName $args[1] -Confirm -Force} -argumentlist $share_name,$account
```
