## Les boucles FOREACH
#### Ils servent à effectuer des opérations sur des collections d'élément. 
### Exemple: Une liste de serveur dans un fichier texte.

<br/>
#### Exemple 1

Nous voulons vérifier que le dossier Windows existe bien sur le disque c:\ des serveurs.

Fichier texte contenant le nom des serveur. c:\power\Serveur.txt
```Text
SDRTFR-DC01
SDRTFR-DC02
SDRTFR-WS01
SDRTFR-SF03
```
Boucle Foreach pour tester le dossier sur chaques serveurs de liste

```Powershell

### Dossier que l'on veut valider sur le disque c:\
$dossier_windows = "c:\windows"

### Fichier qui contient la liste des serveurs
$fichier_nom_serveur = "C:\POWER\server.txt"

### Importation de la liste des serveurs en mémoire dans la variable
$liste_de_serveur = get-content -Path $fichier_nom_serveur

foreach($serveur in $liste_de_serveur){


    ### Dossier que l'on veut valider sur le disque c:\
     $dossier_windows = "\\$serveur\c$\windows"
    
    ### Place dans la virable le résultat de la commande test-path sur le dossier. Retourne soit '$True' ou '$False'
    $test_dossier = Test-Path $dossier_windows

    ### IF pour valider si le résultat est vrai ou faux et affiche le message en fonction du resultat de la variable '$test_dossier'
    if($test_dossier -eq $true){

    $value = "Le dossier existe sur le serveur $serveur"

    Write-host $value

    }else{

    $value = "Le dossier n'éxiste pas sur le serveur $serveur"

    Write-host $value
    }
}

```
<br/>
#### Exemple 2

Nous allons créé un dossier pour chaque utilisateur basé sur son nom d'utilisateur dans le fichier texte.

Fichier texte contenant les données des utilisateurs
```text
Nom,prenom,courriel,username
Bob,Lemay,blemay@ddd.com,blemay
Yvette,Tremblay,ytremblay@ddd.com,ytremblay
Phil,Laprise,plaprise@ddd.com,plaprise
Julie,Maltais,jmaltais@ddd.com,jmaltais
```

Boucle pour la création des dossiers

```Powershell
### Fichier des utilisateurs
$fichier_utilisateur = "C:\power\utilisateurs.txt"

### Importation en mémoire du fichier CSV
$liste_utilisateurs = import-csv -path $fichier_utilisateur -Encoding UTF8

### Nom du partage dans laquerlle nous allons créé les dossiers.
$partage_reseau = "\\client\data$\"

### Boucle pour la création des dossiers
foreach($utilisateur in $liste_utilisateurs){
      
      
      ### Spécifié le nom de la colonne username  
      $nom_utilisateur = $utilisateur.username
      
      ### Nouveau dossier de l'utilisateur. Fusion des 2 variables.
      $nouveau_dossier = $partage_reseau + $nom_utilisateur
      
      
      ### Création des dossiers
      New-Item -Path $nouveau_dossier -ItemType container -Force


}
```
<br/>
#### Exemple 3

Nous allons créé des dossiers utilisateurs basé sur la samaccount name de l'usager AD
```Powershell
### Liste des usagers de l'unité d'organisation "employer"
$liste_utilisateurs = Get-ADUser -Filter * -SearchBase "OU=employer,OU=alcan,DC=alcan,DC=com"

### Nom du partage dans laquerlle nous allons créé les dossiers.
$partage_reseau = "\\client\data$\"

### Boucle de traitement

foreach($utilisateur in $liste_utilisateurs){

      ### Spécifié l'attribut SAMACCOUNTNAME  
      $nom_utilisateur = $utilisateur.SamAccountName
      
      ### Nouveau dossier de l'utilisateur. Fusion des 2 variables.
      $nouveau_dossier = $partage_reseau + $nom_utilisateur
      
      
      ### Création des dossiers
      New-Item -Path $nouveau_dossier -ItemType container -Force


}

```