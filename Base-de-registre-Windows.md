# Base de registre Windows

### Lister les clés du registre 
Les commandes suivantes permettent d'afficher les clé des ruches. (-recurse pour afficher les sous-clés) 
    
HKEY_CURRENT_USER
```Powershell
Get-childitem -path "HKCU:\" -recurse 
```
HKEY_LOCAL_MACHINE  
```Powershell
Get-childitem -path "HKLM:\" -recurse
```

### Création d'une nouvelle clé de registre.  
Pour créé une nouvelle clé vous devez spécifié le type container lors de la création. 
```Powershell
new-item -path "HKLM:\SOFTWARE\Nouveau Logiciel" -type container
```


### Renommer une clé de registre
Pour renommer une clé vous avez besoin du chemin et du nouveau nom de la clé.
```Powershell
rename-item -path "HKLM:\SOFTWARE\Nouveau Logiciel" -newname "Seb Software"
```

### Suppression d'une clé de registre
Vous devez éxécuter les commandes suivantes pour supprimer des clés. -Force est ajoutés pour supprimer le contenue de la clé.
```Powershell
remove-item -path "HKLM:\SOFTWARE\Nouveau Logiciel"
```
```Powershell
remove-item -path "HKLM:\SOFTWARE\Nouveau Logiciel" -force
```

### Lecture des valeurs des propiétés d'une clé de registre (DWORD,BINAIRE,MULTI….)  

Pour lire la valeur d'une propriété vous devez spécifié le path et le nom de la propriété. Pour savoir les nom de propriété que possède une clé de registre. Vous devez éxécuter la commande suivante:  
```Powershell
get-itemproperty -path "HKLM:\SOFTWARE\RegisteredApplications\"
``` 
Lorsque vous avez choisit le nom de la propriété que vous voulez afficher vous l'ajoutez à la commande:
```Powershell
get-itemproperty -path "HKLM:\SOFTWARE\RegisteredApplications\" -name "wordpad"
```
### Renommer une propriété    
  
Vous devez avoir en main le nom de la propriété et la valeur de celle-ci. Vous exécuter la commande suivante:
```Powershell
rename-itemproperty -path "HKLM:\SOFTWARE\RegisteredApplications\" -name "wordpad" -newname "WordPad Windows"  
```

### Modification de la valeur d'une propriété    
  
Vous devez avoir en main le nom de la propriété et la valeur de celle-ci. Vous exécuter la commande suivante: 
```Powershell
set-itemproperty -path "HKLM:\SOFTWARE\RegisteredApplications\" -name "wordpad" -value "C:\nouvelle_valeur"
```
### Création d'une propriété dans une clé de registre  
  
Pour créé une nouvelle propriété de clé registre vous avez besoin du nom, du type et de la valeur de celle-ci.
```Powershell
new-itemproperty -path "HKLM:\SOFTWARE\RegisteredApplications\" -name "OCTOTURBO" -PropertyType DWORD -value "C:\nouvelle_valeur"
```
Il y a plusieurs type de valeurs que vous pouvez utiliser pour créé des valeurs de clés de registre.  

| Type de Propriété | Type de valeur |
| ----------------- | -------------- |
| Binary | Binary Data |
| DWORD | A number that is a valid UInt32 |
| ExpandString | A string that can contain environment variables that are dynamically expanded |
| MultiString | A multiline string |
| String | Any string value |
| Qword | 8 bytes of binary data |

### Suppression d'une propriété d'une clé de registre.
Pour supprimer une clé de registre. Vous devez avoir le nom de celle-ci et le path de la clé  
```Powershell
remove-itemproperty -path "HKLM:\SOFTWARE\RegisteredApplications\" -name "OCTOTURBO"
``` 
### Administration du registre à distance (remote registry)
Pour gérer le registre a distance vous devez invoker la commande sur le serveur distant. Lorsque vous invoquez une commande.  <
Vous devez envoyé les variables en argument sinon ça ne fonctionne pas. 
  
Voici un exemple de script pour afficher la valeur d'une propriété à distance.  
```Powershell
$Registre_path = "HKLM:\SOFTWARE\RegisteredApplications\"  
$propriete = "Wordpad"  
$serveur = "srv.domain.local"  
    
Invoke-Command -ComputerName $serveur -ScriptBlock {get-itemproperty -path $args[0] -name $args[1]} -ArgumentList $Registre_path,$propriete
```

Voici un exemple de script pour créé une clé de registre à distance.
  
```Powershell
$Nouvelle_cle = "HKLM:\SOFTWARE\Sebastien Software"
$serveur = "srv.alcan.local"

Invoke-Command -ComputerName $serveur -ScriptBlock {new-item -path $args[0]} -ArgumentList $Nouvelle_cle
```

Voici un exemple de script pour créé une propriété d'une clé de registre à distance.
  
```Powershell
$cle = "HKLM:\SOFTWARE\Sebastien Software"
$nouvelle_propriete_nom = "Uninstall"
$valeur_propritete = "C:\program files\seb\uninstall.exe"
$type_propriete = "DWORD"
$serveur = "srv.alcan.local"

Invoke-Command -ComputerName $serveur -ScriptBlock {new-itemproperty -path $args[0] -name $args[1] -PropertyType $args[2] -value $args[3]} -ArgumentList $cle,$nouvelle_propriete_nom,$type_propriete,$valeur_propritete
```
