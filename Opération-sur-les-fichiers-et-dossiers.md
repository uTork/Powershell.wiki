### Dossiers | Création

#### Création d'un dossier. Créé le dossier_test dans le dossier c:\power 
```powershell
New-Item -path "c:\power\dossier_test" -ItemType container
```
#### Création d'un dossier et écraser le dossier existant en ajoutant -force
```powershell
New-Item -path "c:\power\dossier_test" -ItemType container -Force
```

### Dossiers | Suppression

#### Suppression d'un dossier. Exemple: c:\power\dossier_test
```powershell
Remove-Item -path "c:\power\dossier_test"
```
#### Suppression d'un dossier sans confirmation de suppression. Exemple: c:\power\dossier_test
```powershell
Remove-Item -path "c:\power\dossier_test" -confirm:$false
```
#### Suppression d'un dossier en forcant ça suppression Exemple: c:\power\dossier_test
```powershell
Remove-Item -path "c:\power\dossier_test" -force
```

### Dossiers | Recherche

#### Rechercher le dossier windows sur le disque C:\ et dans les sous dossier.
```powershell
Get-ChildItem -Path "c:\" -recurse | where-object {$_.Name -eq "windows"}
```
#### Rechercher le dossier windows sur le disque c:\ et affiche le chemin complet du sossier le ().fullname
```powershell
(Get-ChildItem -Path "c:\" -recurse | where-object {$_.Name -eq "windows"}).fullname 
```

### Dossiers | Copie
#### Copie un dossier de la source vers la destination. Exemple: c:\power\AD vers c:\
```powershell
copy-Item -Path "C:\power\AD" -Destination "c:\"
```
#### Copie un dossier de la source vers la destination. Force l'écrasement du dossier de destination. Exemple: c:\power\AD vers c:\
```powershell
copy-Item -Path "C:\power\AD" -Destination "c:\" -force
```

### Dossiers | Déplacement
#### Déplace un dossier de la source vers la destination. Exemple: c:\power\AD vers c:\
```powershell
move-Item -Path "C:\power\AD" -Destination "c:\"
```
#### déplace un dossier de la source vers la destination. Force l'écrasement du dossier de destination. Exemple: c:\power\AD vers c:\
```powershell
move-Item -Path "C:\power\AD" -Destination "c:\" -force
```


### Fichiers | Création

#### Création d'un fichier. Créé le fichier texte test.txt dans le dossier c:\power  
```powershell
New-Item -path "c:\power\test.txt" -ItemType file
```
#### Création d'un fichier et écraser un fichier existant en ajoutant -force
```powershell
New-Item -path "c:\power\text.txt" -ItemType file -Force
```

### Fichiers | Suppression

#### Suppression d'un fichier. Exemple: c:\power\test.txt
```powershell
Remove-Item -path "c:\power\test.txt"
```
#### Supression en forcant la supression. Exemple: c:\power\test.txt
```powershell
remove-Item -path "c:\power\text.txt" -Force
```

### Fichiers | Recherche

#### Rechercher le fichier windows sur le disque C:\ et dans les sous dossier. Exemple: c:\test.txt
```powershell
Get-ChildItem -Path "c:\" -recurse | where-object {$_.Name -eq "text.txt"}
```
#### Rechercher le fichier windows sur le disque C:\ et dans les sous dossier. ().Fullname affiche le chemin complet Exemple: c:\test.txt
```powershell
(Get-ChildItem -Path "c:\" -recurse | where-object {$_.Name -eq "test.txt"}).fullname
```

### Fichiers | Copie
#### Copie un fichier de la source vers la destination. Exemple: c:\power\test.txt vers c:\
```powershell
copy-Item -Path "C:\power\test.txt" -Destination "c:\"
```
#### Copie un dossier de la source vers la destination. Force l'écrasement du dossier de destination. Exemple: c:\power\test.txt vers c:\
```powershell
copy-Item -Path "C:\power\test.txt" -Destination "c:\" -force
```

#### Exemple de script
```powershell
### Copie les contenue d'un dossier vers le dossier de destination


### Dossiers
$dossier_source = "c:\source"
$dossier_destination = "c:\destination"


### Liste des objets
$liste = Get-ChildItem -Path $dossier_source ### Liste les objet du dossier
$liste_fichier = $liste.fullname   ### Affiche le chemin complet de tout les fichiers

foreach($fichier in $liste_fichier){
    
   #Message afficher après la copie du fichier.
   $value = "Le fichier $fichier est copié ver le dossier $dossier_destination"

   ### Copie des fichiers dans le dossier de destination.
   Copy-Item -Path $fichier -Destination $dossier_destination

   ### Affiche le message de succès dans la fenetre de la console.
   write-host $value


}
```



### Fichiers | Déplacement
#### Déplace un fichier de la source vers la destination. Exemple: c:\power\test.txt vers c:\
```powershell
move-Item -Path "C:\power\test.txt" -Destination "c:\"
```
#### déplace un fichier de la source vers la destination. Force l'écrasement du dossier de destination. Exemple: c:\power\test.txt vers c:\
```powershell
move-Item -Path "C:\power\test.txt" -Destination "c:\" -force
```
#### Exemple de script
```powershell
#####################################################
#####################################################
#####  Script déplacement du contenue d'un dossier ############
#####################################################
#####################################################

### Dossiers
$dossier_source = "c:\source"
$dossier_destination = "c:\destination"


### Liste des objets
$liste = Get-ChildItem -Path $dossier_source ### Liste les objet du dossier
$liste_fichier = $liste.fullname   ### Affiche le chemin complet de tout les fichiers

foreach($fichier in $liste_fichier){
    
   #Message afficher après la copie du fichier.
   $value = "Le fichier $fichier est copié ver le dossier $dossier_destination"

   ### Copie des fichiers dans le dossier de destination.
   move-Item -Path $fichier -Destination $dossier_destination

   ### Affiche le message de succès dans la fenetre de la console.
   write-host $value


}
```
Get-ChildItem -Path "c:\" -recurse | where-object {$_.Name -eq "windows"}
```
#### Rechercher le dossier windows sur le disque c:\ et affiche le chemin complet du sossier le ().fullname
```powershell
(Get-ChildItem -Path "c:\" -recurse | where-object {$_.Name -eq "windows"}).fullname 
```

### Dossiers | Copie
#### Copie un dossier de la source vers la destination. Exemple: c:\power\AD vers c:\
```powershell
copy-Item -Path "C:\power\AD" -Destination "c:\"
```
#### Copie un dossier de la source vers la destination. Force l'écrasement du dossier de destination. Exemple: c:\power\AD vers c:\
```powershell
copy-Item -Path "C:\power\AD" -Destination "c:\" -force
```
[*Menu principale*](https://git.cgi.com/sebastien.maltais/PowerShell/wiki/Home)
### Dossiers | Déplacement
#### Déplace un dossier de la source vers la destination. Exemple: c:\power\AD vers c:\
```powershell
move-Item -Path "C:\power\AD" -Destination "c:\"
```
#### déplace un dossier de la source vers la destination. Force l'écrasement du dossier de destination. Exemple: c:\power\AD vers c:\
```powershell
move-Item -Path "C:\power\AD" -Destination "c:\" -force
```
[*Menu principale*](https://git.cgi.com/sebastien.maltais/PowerShell/wiki/Home)

### Fichiers | Création

#### Création d'un fichier. Créé le fichier texte test.txt dans le dossier c:\power  
```powershell
New-Item -path "c:\power\test.txt" -ItemType file
```
#### Création d'un fichier et écraser un fichier existant en ajoutant -force
```powershell
New-Item -path "c:\power\text.txt" -ItemType file -Force
```
[*Menu principale*](https://git.cgi.com/sebastien.maltais/PowerShell/wiki/Home)
### Fichiers | Suppression

#### Suppression d'un fichier. Exemple: c:\power\test.txt
```powershell
Remove-Item -path "c:\power\test.txt"
```
#### Supression en forcant la supression. Exemple: c:\power\test.txt
```powershell
remove-Item -path "c:\power\text.txt" -Force
```
[*Menu principale*](https://git.cgi.com/sebastien.maltais/PowerShell/wiki/Home)
### Fichiers | Recherche

#### Rechercher le fichier windows sur le disque C:\ et dans les sous dossier. Exemple: c:\test.txt
```powershell
Get-ChildItem -Path "c:\" -recurse | where-object {$_.Name -eq "text.txt"}
```
#### Rechercher le fichier windows sur le disque C:\ et dans les sous dossier. ().Fullname affiche le chemin complet Exemple: c:\test.txt
```powershell
(Get-ChildItem -Path "c:\" -recurse | where-object {$_.Name -eq "test.txt"}).fullname
```
[*Menu principale*](https://git.cgi.com/sebastien.maltais/PowerShell/wiki/Home)
### Fichiers | Copie
#### Copie un fichier de la source vers la destination. Exemple: c:\power\test.txt vers c:\
```powershell
copy-Item -Path "C:\power\test.txt" -Destination "c:\"
```
#### Copie un dossier de la source vers la destination. Force l'écrasement du dossier de destination. Exemple: c:\power\test.txt vers c:\
```powershell
copy-Item -Path "C:\power\test.txt" -Destination "c:\" -force
```

#### Exemple de script
```powershell
### Copie les contenue d'un dossier vers le dossier de destination


### Dossiers
$dossier_source = "c:\source"
$dossier_destination = "c:\destination"


### Liste des objets
$liste = Get-ChildItem -Path $dossier_source ### Liste les objet du dossier
$liste_fichier = $liste.fullname   ### Affiche le chemin complet de tout les fichiers

foreach($fichier in $liste_fichier){
    
   #Message afficher après la copie du fichier.
   $value = "Le fichier $fichier est copié ver le dossier $dossier_destination"

   ### Copie des fichiers dans le dossier de destination.
   Copy-Item -Path $fichier -Destination $dossier_destination

   ### Affiche le message de succès dans la fenetre de la console.
   write-host $value


}
```


[*Menu principale*](https://git.cgi.com/sebastien.maltais/PowerShell/wiki/Home)
### Fichiers | Déplacement
#### Déplace un fichier de la source vers la destination. Exemple: c:\power\test.txt vers c:\
```powershell
move-Item -Path "C:\power\test.txt" -Destination "c:\"
```
#### déplace un fichier de la source vers la destination. Force l'écrasement du dossier de destination. Exemple: c:\power\test.txt vers c:\
```powershell
move-Item -Path "C:\power\test.txt" -Destination "c:\" -force
```
#### Exemple de script
```powershell
#####################################################
#####################################################
#####  Script déplacement du contenue d'un dossier ############
#####################################################
#####################################################

### Dossiers
$dossier_source = "c:\source"
$dossier_destination = "c:\destination"


### Liste des objets
$liste = Get-ChildItem -Path $dossier_source ### Liste les objet du dossier
$liste_fichier = $liste.fullname   ### Affiche le chemin complet de tout les fichiers

foreach($fichier in $liste_fichier){
    
   #Message afficher après la copie du fichier.
   $value = "Le fichier $fichier est copié ver le dossier $dossier_destination"

   ### Copie des fichiers dans le dossier de destination.
   move-Item -Path $fichier -Destination $dossier_destination

   ### Affiche le message de succès dans la fenetre de la console.
   write-host $value


}
```

