Les commandes ne sont supportés que par Windows 8, 2012 et +.
<br/>

### Lister les utilisateurs locaux

**Localement**

```Powershell
Get-LocalUser
```
**À distance**

```Powerhsell
$serveur = "srv.domain.local"
invoke-command -computername $serveur -scriptblock {get-LocalUser}
```
<br/>

### Création d'un utilisateur local

**Localement**
```Powershell
$nom_utilisateur =  "George"
$mot_de_passe = "Welcome1"
$mot_de_passe = ConvertTo-SecureString $mot_de_passe -AsPlainText -Force
$description = "Compte de gestion des péripherique local"
$nom_complet = "George Tremblay"

New-LocalUser -name $nom_utilisateur -Password $mot_de_passe -FullName $nom_complet -Description $nom_complet -AccountNeverExpires
```
**À distance**
```Powershell
$serveur = "srv.alcan.local"
$nom_utilisateur =  "George"
$mot_de_passe = "Welcome1"
$mot_de_passe = ConvertTo-SecureString $mot_de_passe -AsPlainText -Force
$description = "Compte de gestion des péripherique local"
$nom_complet = "George Tremblay"



invoke-command -computername $serveur -scriptblock {New-LocalUser -name $args[0] -Password $args[1] -FullName $args[2] -Description $args[3] -AccountNeverExpires} -argumentlist $nom_utilisateur,$mot_de_passe,$nom_complet,$description
```
<br/>

### Renommer un utilisateur local

**Localement**
```Powershell
$utilisateur = "george"
$nouveau_nom = "Patrick"

rename-LocalUser -name $utilisateur -newname $nouveau_nom
```
**À distance**
```Powershell
$serveur = "srv.domain.local"
$utilisateur = "george"
$nouveau_nom = "Patrick"

invoke-command -computername $serveur -scriptblock {rename-LocalUser -name $args[0] -newname $args[1]} -argumentlist $utilisateur,$nouveau_nom
```
<br/>

### Changer les propriétés d'un utilisateur local

**Localement**
```Powershell
$nouvelle_description = "Agent de Renseignement"
$nouveau_nom_complet = "James Bond"
$nouveau_mot_de_passe = "Welcome2"
$nouveau_mot_de_passe = ConvertTo-SecureString $mot_de_passe -AsPlainText -Force
$nom_utilisateur = "george"
$nouvelle_date_expiration_1an = (get-date).AddYears(1)

set-LocalUser -name $nom_utilisateur -AccountExpires $nouvelle_date_expiration_1an -Description $nouvelle_description -FullName $nouveau_nom_complet -Password $nouveau_mot_de_passe

```
**À distance**
```Powershell
$serveur = "srv.domain.local"
$nouvelle_description = "Agent de Renseignement"
$nouveau_nom_complet = "James Bond"
$nouveau_mot_de_passe = "Welcome2"
$nouveau_mot_de_passe = ConvertTo-SecureString $mot_de_passe -AsPlainText -Force
$nom_utilisateur = "george"
$nouvelle_date_expiration_1an = (get-date).AddYears(1)

invoke-command -computername $serveur -scriptblock {set-LocalUser -name $args[0] -AccountExpires $args[1]  -Description $args[2] -FullName $args[3]  -Password $args[4]} -ArgumentList $nom_utilisateur,$nouvelle_date_expiration_1an,$nouvelle_description,$nouveau_nom_complet,$nouveau_mot_de_passe
```

<br/>

### Activer un utilisateur local

**Localement**
```Powershell
$utilisateur = "george"
enable-LocalUser -name $utilisateur 
```

**À Distance**
```Powershell
$serveur = "srv.domain.local
$utilisateur = "george"
invoke-command -computername $serveur -scriptblock {enable-LocalUser -name $args[0]} -argumentlist $utilisateur
```

<br/>

### Désactiver un utilisateur local

**Localement**
```Powershell
$utilisateur = "george"
disable-LocalUser -name $utilisateur 
```

**À Distance**
```Powershell
$serveur = "srv.domain.local
$utilisateur = "george"
invoke-command -computername $serveur -scriptblock {disable-LocalUser -name $args[0]} -argumentlist $utilisateur
```

<br/>

### Supprimer un utilisateur local

**Localement**
```Powershell
$utilisateur = "george"
remove-LocalUser -name $utilisateur 
```

**À Distance**
```Powershell
$serveur = "srv.domain.local
$utilisateur = "george"
invoke-command -computername $serveur -scriptblock {remove-LocalUser -name $args[0]} -argumentlist $utilisateur
```

<br/>

### Lister les groupes locaux

**Localement**

```Powershell
Get-LocalGroup
```
**À distance**

```Powerhsell
$serveur = "srv.domain.local"
invoke-command -computername $serveur -scriptblock {get-LocalGroup}
```

<br/>

### Création d'un groupe local

**Localement**
```Powershell
$nom_du_groupe = "Débosseleur"
$description = "Groupe des gestions de la peinture"
new-localgroup -Name $nom_du_groupe -Description $description
```

**À distance**
```Powershell
$serveur = "srv.domain.local"
$nom_du_groupe = "Débosseleur"
$description = "Groupe des gestions de la peinture"
invoke-command -computername $serveur -scriptblock {new-localgroup -Name $args[0] -Description $args[1]} -argumentlist $nom_du_groupe,$description
```

<br/>

### Renommer un groupe local

**Localement**
```Powershell
$nom_du_groupe = "Débosseleur"
$nouveau_nom = "Caissier"
rename-localgroup -Name $nom_du_groupe -newname $nouveau_nom
```

**À distance**
```Powershell
$serveur = "srv.domain.local"
$nom_du_groupe = "Débosseleur"
$nouveau_nom = "Caissier"
invoke-command -computername $serveur -scriptblock {rename-localgroup -Name $args[0] -Description $args[1]} -argumentlist $nom_du_groupe,$nouveau_nom
```

<br/>

### Changer les propriétés d'un groupe local

**Localement**
```Powershell
$nom_du_groupe = "Débosseleur"
$nouvelle_description = "Nouvelle description du groupe"
set-localgroup -name $nom_du_groupe -description $nouvelle_description
```
**À distance**
```Powershell
$serveur = "srv.doamin.local"
$nom_du_groupe = "Débosseleur"
$nouvelle_description = "Nouvelle description du groupe"
invoke-command -computername $serveur -scriptblock {set-localgroup -name $args[0] -description $args[1]} -argumentlist $nom_du_groupe,$nouvelle_description
```

<br/>

### Suppression d'un groupe local

**Localement**
```Powershell
$nom_du_groupe = "Débosseleur"
remove-localgroup -Name $nom_du_groupe
```

**À distance**
```Powershell
$serveur = "srv.domain.local"
$nom_du_groupe = "Débosseleur"
invoke-command -computername $serveur -scriptblock {remove-localgroup -Name $args[0] -Description $args[1]} -argumentlist $nom_du_groupe
```

<br/>

### Lister les membres d'un groupe local

**Localement**
```Powershell
$nom_du_groupe = "Débosseleur"
get-localgroupmember -Name $nom_du_groupe
```

**À distance**
```Powershell
$serveur = "srv.domain.local"
$nom_du_groupe = "Débosseleur"
invoke-command -computername $serveur -scriptblock {get-localgroupmember -Name $args[0]} -argumentlist $nom_du_groupe
```

<br/>

### Ajouter un membres à un groupe local

**Localement**
```Powershell
$nom_du_groupe = "Débosseleur"
$utilisateur = "george"
add-localgroupmember -Name $nom_du_groupe -member $utilisateur
```

**À distance**
```Powershell
$serveur = "srv.domain.local"
$nom_du_groupe = "Débosseleur"
$utilisateur = "george"
invoke-command -computername $serveur -scriptblock {add-localgroupmember -Name $args[0] -member $args[1]} -argumentlist $nom_du_groupe,$utilisateur
```

<br/>

### Retirer un membres à un groupe local

**Localement**
```Powershell
$nom_du_groupe = "Débosseleur"
$utilisateur = "george"
remove-localgroupmember -Name $nom_du_groupe -member $utilisateur
```

**À distance**
```Powershell
$serveur = "srv.domain.local"
$nom_du_groupe = "Débosseleur"
$utilisateur = "george"
invoke-command -computername $serveur -scriptblock {remove-localgroupmember -Name $args[0] -member $args[1]} -argumentlist $nom_du_groupe,$utilisateur
```