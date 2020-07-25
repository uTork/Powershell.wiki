
***
## WIKI d'utilisation de Powershell
### Les Prérequis

- [Suivre la formation certifié Microsoft PowerShell Basic](https://www.edx.org/course/windows-powershell-basics-1)
- [Politique d'éxécution (à configurer avant de commencer à travailler en powershell)](<https://github.com/uTork/PowerShell/wiki/Politique-d%E2%80%99ex%C3%A9cution-de-Powershell>)
<br/>

| Le Wiki |
| ---------------------------------------- |
|[Les  commandes de Découverte][Découverte]|
|[Opération sur les fichiers et dossiers][operation]|
|[Le boucles Foreach Object][foreach]|
|[Le registre Windows][registre]|
|[Gestion des disques et partitions][disques]|
|[Gestion des partages][partages]|
|[Gestion des utilisateurs et groupes locaux à distance et localement][utilisateurs]|
|[Envoie de Courriel électronique via SMTP][courriel]|
<br/>
<br/>

### Les commandes de "Découverte" (très importantes)

| Commande | Description |
| -------- | ----------- |
|[Get-Command][get_command]|Informations de base sur les commandes|
|[Get-Help][get_help]|Aide sur les commandes (utiliser avec -full pour l'aide complet ou -example pour les exemples)|
|[Get-Member][get_member]|Informations sur les méthodes et propriétés des objets (la plus importantes à ce rappeler)|
|[Get-Psdrive][get_psdrive]|Informations sur les “lecteurs C: D: ....Z:\” en PowerShell|
|[Get-Module][get_module]| Liste les modules chargés en mémoire|
  
<br/>  

### Opération sur les fichiers et dossiers

| Dossier | Fichier |
| ------- | ------- |
| [Création][Création_dossier] | [Création][Création_fichier]|
| [Suppression][Suppression_dossier] | [Suppression][Suppression_fichier] |
| [Recherche][Recherche_dossier] | [Recherche][Recherche_fichier] |
| [Copie][Copie_dossier] | [Copie][Copie_fichier] |
| [Déplacement][Déplacement_dossier] |[Déplacement][Déplacement_fichier]|
<br/> 

### Le boucles Foreach Object (foreach loop)

|[Exemple 1][Exemple 1 lien] | [Exemple 2][Exemple 2 lien] | [Exemple 3][Exemple 1 lien] |
| ------- | ------- | ------- |
<br/>
  
### Le registre de Windows


|Fonctions|
| -------------------------------------------------------- |
|[Lister les clés de registre][Lister les clés de registre]|
|[Renommer une clé de registre][Renommer une clé de registre]|
|[Supprimer une clé de registre][Supprimer une clé de registre]|
|[Lecture des valeurs des propriétés d'une clé de registre (DWORD,BINAIRE,MULTI....)][Lecture des valeurs des propriétés d'une clé de registre (DWORD,BINAIRE,MULTI....)]|
|[Création d'une propriété][Création d'une propriété]|
|[Renommer une propriété][Renommer une propriété]|
|[Modification de la valeur d'une propriété][Modification de la valeur d'une propriété]|
|[Suppression d'une propriété][Suppression d'une propriété]|
|[Administration du registre à distance (remote registry)][Administration du registre à distance (remote registry)]|
  
<br/>  

### Gestion des disques et partitions (Windows 8, 2012 et +)

|[Afficher les partitions][Afficher les partitions]|[Créer une partition][Créer une partition]|[Redimensionner les partitions][Redimensionner les partitions]|[Supprimer une partitions][Supprimer une partitions]|[Partition à distance][Partition à distance]|
| ------------ | ------------ | ----------- | --------- | ------------|

<br/>  

### Gestion des partages

| Ordinateur Locale | Ordinateur Distant |
| ----------------- | ------------------ |
|[Lister les partages][Lister les partages local] |[Lister les partages][Lister les partages distant]|
|[Afficher les noms des partage][Afficher les noms des partage local]|[Afficher les noms des partage][Afficher les noms des partage distant]|
|[Afficher le nom d’un seul partage][Afficher le nom d’un seul partage local]|[Afficher le nom d’un seul partage][Afficher le nom d’un seul partage distant]|
|[Afficher les accès aux partage][Afficher les accès aux partage local]|[Afficher les accès aux partage][Afficher les accès aux partage distant]|
|[Créé un nouveau partage][Créé un nouveau partage local]|[Créé un nouveau partage][Créé un nouveau partage distant]|
|[Supression d’un partage][Supression d’un partage local]|[Supression d’un partage][Supression d’un partage distant]|
|[Ajout de permissions][Ajout de permissions local]| [Ajout de permissions][Ajout de permissions distant]|
|[Suppression de permissions][Suppression de permissions local]|[Suppression de permissions][Suppression de permissions distant]|

<br/>  

### Gestion des utilisateurs et groupes locaux à distance et localement (Windows 8, 2012 et +)

| Utilisateur | Groupe |
| ----------- | ------ |
|[Lister les utilisateurs][Lister les utilisateurs]|[Lister les groupes][Lister les groupes]|
|[Création d’un utilisateur][Création d’un utilisateur]|[Création d'un groupe][Création d'un groupe]|
|[Renommer un utilisateur][Renommer un utilisateur]|[Renommer un groupe][Renommer un groupe]|
|[Changer les propriétés d’un utilisateur][Changer les propriétés d’un utilisateur]|[Changer les propriétés d’un groupe][Changer les propriétés d’un groupe]|
|[Activer un utilisateur][Activer un utilisateur]|[Suppression d’un groupe][Suppression d’un groupe]|
|[Désactiver un utilisateur][Désactiver un utilisateur]|[Lister les membres d’un groupe][Lister les membres d’un groupe]|
|[Supprimer un utilisateur][Supprimer un utilisateur]|[Ajouter un membres à un groupe][Ajouter un membres à un groupe]|
||[Retirer un membres à un groupe][Retirer un membres à un groupe]|

<br/>  

### Envoie de Courriel électronique via SMTP
| Exemples |
| -------- |
|[Courriel simple][Courriel1]|
|[Destinataire multiple avec pièce jointe][Courriel2]|
|[Envoie courriel aux membres d'une unité d'organisation Active Directory][courriel4]|
|[Envoie de courriel aux membres d’un groupe de sécurité Active Directory][courriel5]
|[Envoie de courriel avec tableau HTML][Courriel3]|

<!---Lien pour pour le menu-->
[Découverte]: https://github.com/uTork/Powershell/wiki/WIKI-d'utilisation-de-Powershell#les-commandes-de-d%C3%A9couverte-tr%C3%A8s-importantes
[operation]: https://github.com/uTork/Powershell/wiki/WIKI-d'utilisation-de-Powershell#op%C3%A9ration-sur-les-fichiers-et-dossiers
[Foreach]: https://github.com/uTork/Powershell/wiki/WIKI-d'utilisation-de-Powershell#le-boucles-foreach-object-foreach-loop
[registre]: https://github.com/uTork/PowerShell/wiki/WIKI-d'utilisation-de-Powershell#le-registre-de-windows
[disques]: https://github.com/uTork/PowerShell/wiki/WIKI-d'utilisation-de-Powershell#gestion-des-disques-et-partitions-windows-8-2012-et-
[partages]: https://github.com/uTork/PowerShell/wiki/WIKI-d'utilisation-de-Powershell#gestion-des-partages
[utilisateurs]: https://github.com/uTork/PowerShell/wiki/WIKI-d'utilisation-de-Powershell#gestion-des-utilisateurs-et-groupes-locaux-%C3%A0-distance-et-localement-windows-8-2012-et-
[courriel]: https://github.com/uTork/PowerShell/wiki/WIKI-d'utilisation-de-Powershell#envoie-de-courriel-%C3%A9lectronique-via-smtp


<!---Lien pour pour les exemple de courriel smtp-->
[Courriel1]: https://github.com/uTork/PowerShell/wiki/Envoi-de-Courriel#pour-envoyer-un-simple-courriel
[Courriel2]: https://github.com/uTork/PowerShell/wiki/Envoi-de-Courriel#envoyer-un-courriel-avec-pi%C3%A8ces-jointe-%C3%A0-plusieurs-destinataire
[Courriel3]: https://github.com/uTork/PowerShell/wiki/Envoi-de-Courriel#envoyer-un-courriel-avec-un-tableau-html
[courriel4]: https://github.com/uTork/PowerShell/wiki/Envoi-de-Courriel#envoyer-un-courriel-aux-utilisateur-dune-unit%C3%A9-dorganisation-active-directory
[courriel5]: https://github.com/uTork/PowerShell/wiki/Envoi-de-Courriel#envoie-de-courriel-aux-membres-dun-groupe-de-s%C3%A9curit%C3%A9-active-directory


<!---Lien pour pour les exemple de boucle foreach-->
[Exemple 1 lien]: https://github.com/uTork/PowerShell/wiki/Le-boucles-Foreach-Object-%28foreach-loop%29-#exemple-1
[Exemple 2 lien]: https://github.com/uTork/PowerShell/wiki/Le-boucles-Foreach-Object-%28foreach-loop%29-#exemple-2
[exemple 3 lien]: https://github.com/uTork/PowerShell/wiki/Le-boucles-Foreach-Object-%28foreach-loop%29-#exemple-3



<!---Lien pour pour la gestion des utilisateurs et groupe locaux -->
[Lister les utilisateurs]: https://github.com/uTork/PowerShell/wiki/Gestion--des-utilisateurs-et-groupes-locaux-%28Windows-8%2C-2012-et-%2B%29#lister-les-utilisateurs-locaux
[Création d’un utilisateur]: https://github.com/uTork/PowerShell/wiki/Gestion--des-utilisateurs-et-groupes-locaux-%28Windows-8%2C-2012-et-%2B%29#cr%C3%A9ation-dun-utilisateur-local
[Renommer un utilisateur]: https://github.com/uTork/PowerShell/wiki/Gestion--des-utilisateurs-et-groupes-locaux-%28Windows-8%2C-2012-et-%2B%29#renommer-un-utilisateur-local
[Changer les propriétés d’un utilisateur]: https://github.com/uTork/PowerShell/wiki/Gestion--des-utilisateurs-et-groupes-locaux-%28Windows-8%2C-2012-et-%2B%29#changer-les-propri%C3%A9t%C3%A9s-dun-utilisateur-local
[Activer un utilisateur]: https://github.com/uTork/PowerShell/wiki/Gestion--des-utilisateurs-et-groupes-locaux-%28Windows-8%2C-2012-et-%2B%29#activer-un-utilisateur-local
[Désactiver un utilisateur]: https://github.com/uTork/PowerShell/wiki/Gestion--des-utilisateurs-et-groupes-locaux-%28Windows-8%2C-2012-et-%2B%29#d%C3%A9sactiver-un-utilisateur-local
[Lister les groupes]: https://github.com/uTork/PowerShell/wiki/Gestion--des-utilisateurs-et-groupes-locaux-%28Windows-8%2C-2012-et-%2B%29#lister-les-groupes-locaux
[Création d'un groupe]: https://github.com/uTork/PowerShell/wiki/Gestion--des-utilisateurs-et-groupes-locaux-%28Windows-8%2C-2012-et-%2B%29#cr%C3%A9ation-dun-groupe-local
[Renommer un groupe]: https://github.com/uTork/PowerShell/wiki/Gestion--des-utilisateurs-et-groupes-locaux-%28Windows-8%2C-2012-et-%2B%29#renommer-un-groupe-local
[Changer les propriétés d’un groupe]: https://github.com/uTork/PowerShell/wiki/Gestion--des-utilisateurs-et-groupes-locaux-%28Windows-8%2C-2012-et-%2B%29#changer-les-propri%C3%A9t%C3%A9s-dun-groupe-local
[Suppression d’un groupe]: https://github.com/uTork/PowerShell/wiki/Gestion--des-utilisateurs-et-groupes-locaux-%28Windows-8%2C-2012-et-%2B%29#suppression-dun-groupe-local
[Supprimer un utilisateur]: https://github.com/uTork/PowerShell/wiki/Gestion--des-utilisateurs-et-groupes-locaux-%28Windows-8%2C-2012-et-%2B%29#supprimer-un-utilisateur-local
[Lister les membres d’un groupe]: https://github.com/uTork/PowerShell/wiki/Gestion--des-utilisateurs-et-groupes-locaux-%28Windows-8%2C-2012-et-%2B%29#lister-les-membres-dun-groupe-local
[Ajouter un membres à un groupe]: https://github.com/uTork/PowerShell/wiki/Gestion--des-utilisateurs-et-groupes-locaux-%28Windows-8%2C-2012-et-%2B%29#ajouter-un-membres-%C3%A0-un-groupe-local
[Retirer un membres à un groupe]: https://github.com/uTork/PowerShell/wiki/Gestion--des-utilisateurs-et-groupes-locaux-%28Windows-8%2C-2012-et-%2B%29#retirer-un-membres-%C3%A0-un-groupe-local


<!---Lien pour pour la gestion des partage windows -->
[Lister les partages local]:https://github.com/uTork/PowerShell/wiki/Gestion-des-partages-Windows#lister-les-partages-sur-lordinateur-locale
[Lister les partages distant]:https://github.com/uTork/PowerShell/wiki/Gestion-des-partages-Windows#lister-les-partages-sur-lordinateur-distant
[Afficher les noms des partage local]:https://github.com/uTork/PowerShell/wiki/Gestion-des-partages-Windows#afficher-les-noms-des-partage
[Afficher les noms des partage distant]:https://github.com/uTork/PowerShell/wiki/Gestion-des-partages-Windows#afficher-les-noms-des-partages-%C3%A0-distant
[Afficher le nom d’un seul partage local]:https://github.com/uTork/PowerShell/wiki/Gestion-des-partages-Windows#afficher-le-nom-dun-seul-partage
[Afficher le nom d’un seul partage distant]:https://github.com/uTork/PowerShell/wiki/Gestion-des-partages-Windows#afficher-le-nom-dun-seul-partage-sur-lordinateur-distant
[Afficher les accès aux partage local]:https://github.com/uTork/PowerShell/wiki/Gestion-des-partages-Windows#afficher-les-acc%C3%A8s-aux-partage-permissions-de-partage-pas-ntfs
[Afficher les accès aux partage distant]:https://github.com/uTork/PowerShell/wiki/Gestion-des-partages-Windows#afficher-les-acc%C3%A8s-aux-partage-sur-lordinateur-distant-permissions-de-partage-pas-ntfs
[Créé un nouveau partage local]:https://github.com/uTork/PowerShell/wiki/Gestion-des-partages-Windows#cr%C3%A9%C3%A9-un-nouveau-partage-sur-lordinateur-locale-le-dossier-cpower-sera-utiliser
[Créé un nouveau partage distant]:https://github.com/uTork/PowerShell/wiki/Gestion-des-partages-Windows#cr%C3%A9%C3%A9-un-nouveau-partage-sur-lordinateur-distant-le-dossier-cpower-sera-utiliser
[Supression d’un partage local]:https://github.com/uTork/PowerShell/wiki/Gestion-des-partages-Windows#supression-dun-partage-sur-lordinateur-locale-supression-du-partage-power
[Supression d’un partage distant]:https://github.com/uTork/PowerShell/wiki/Gestion-des-partages-Windows#suppression-du-partage-power-sur-lordinateur-distant
[Ajout de permissions local]:https://github.com/uTork/PowerShell/wiki/Gestion-des-partages-Windows#ajout-de-permissions-sur-le-partage-non-ntfs
[Ajout de permissions distant]:https://github.com/uTork/PowerShell/wiki/Gestion-des-partages-Windows#ajout-de-permissions-sur-le-partage-power-de-lordinateur-distant-non-ntfs
[Suppression de permissions local]:https://github.com/uTork/PowerShell/wiki/Gestion-des-partages-Windows#supression-de-permissions-sur-le-partage-non-ntfsenl%C3%A8ve-le-groupe-everyone-de-sur-le-share
[Suppression de permissions distant]:https://github.com/uTork/PowerShell/wiki/Gestion-des-partages-Windows#suppression-de-permissions-sur-le-partage-power-de-lordinateur-distant-non-ntfs

<!---Lien pour les commandes de découvertes -->
[get_command]: https://github.com/uTork/PowerShell/wiki/Les-commandes-de-%E2%80%9CD%C3%A9couverte%E2%80%9D-
[get_help]: https://github.com/uTork/PowerShell/wiki/Les-commandes-de-%E2%80%9CD%C3%A9couverte%E2%80%9D-
[get_member]: https://github.com/uTork/PowerShell/wiki/Les-commandes-de-%E2%80%9CD%C3%A9couverte%E2%80%9D-
[get_psdrive]: https://github.com/uTork/PowerShell/wiki/Les-commandes-de-%E2%80%9CD%C3%A9couverte%E2%80%9D-
[get_module]: https://github.com/uTork/PowerShell/wiki/Les-commandes-de-%E2%80%9CD%C3%A9couverte%E2%80%9D-
               
<!---Lien pour le Registre de Windows -->
[Lister les clés de registre]: https://github.com/uTork/PowerShell/wiki/Base-de-registre-Windows#pour-acc%C3%A9der-au-registre-de-windows-vous-devez-utiliser-la-commande--get-childitem-
[Renommer une clé de registre]: https://github.com/uTork/PowerShell/wiki/Base-de-registre-Windows#renommer-une-cl%C3%A9-de-registre
[Supprimer une clé de registre]: https://github.com/uTork/PowerShell/wiki/Base-de-registre-Windows#suppression-dune-cl%C3%A9-de-registre
[Lecture des valeurs des propriétés d'une clé de registre (DWORD,BINAIRE,MULTI....)]: https://github.com/uTork/PowerShell/wiki/Base-de-registre-Windows#lecture-des-valeurs-des-propi%C3%A9t%C3%A9s-dune-cl%C3%A9-de-registre-dwordbinairemulti
[Création d'une propriété]: https://github.com/uTork/PowerShell/wiki/Base-de-registre-Windows#cr%C3%A9ation-dune-propri%C3%A9t%C3%A9-dans-une-cl%C3%A9-de-registre
[Renommer une propriété]: https://github.com/uTork/PowerShell/wiki/Base-de-registre-Windows#renommer-une-propri%C3%A9t%C3%A9
[Modification de la valeur d'une propriété]: https://github.com/uTork/PowerShell/wiki/Base-de-registre-Windows#modification-de-la-valeur-dune-propri%C3%A9t%C3%A9
[Suppression d'une propriété]: https://github.com/uTork/PowerShell/wiki/Base-de-registre-Windows#suppression-dune-propri%C3%A9t%C3%A9-dune-cl%C3%A9-de-registre
[Administration du registre à distance (remote registry)]: https://github.com/uTork/PowerShell/wiki/Base-de-registre-Windows#administration-du-registre-%C3%A0-distance-remote-registry


<!---Lien Operation sur les dossiers et fichiers -->
[Création_dossier]: https://github.com/uTork/PowerShell/wiki/Op%C3%A9ration-sur-les-fichiers-et-dossiers#cr%C3%A9ation-dun-dossier-cr%C3%A9%C3%A9-le-dossier_test-dans-le-dossier-cpower
[Suppression_dossier]: https://github.com/uTork/PowerShell/wiki/Op%C3%A9ration-sur-les-fichiers-et-dossiers#suppression-dun-dossier-exemple-cpowerdossier_test
[Recherche_dossier]: https://github.com/uTork/PowerShell/wiki/Op%C3%A9ration-sur-les-fichiers-et-dossiers#dossiers--recherche
[Copie_dossier]: https://github.com/uTork/PowerShell/wiki/Op%C3%A9ration-sur-les-fichiers-et-dossiers#dossiers--copie
[Déplacement_dossier]: https://github.com/uTork/PowerShell/wiki/Op%C3%A9ration-sur-les-fichiers-et-dossiers#dossiers--d%C3%A9placement
[Création_fichier]: https://github.com/uTork/PowerShell/wiki/Op%C3%A9ration-sur-les-fichiers-et-dossiers#fichiers--cr%C3%A9ation
[Suppression_fichier]: https://github.com/uTork/PowerShell/wiki/Op%C3%A9ration-sur-les-fichiers-et-dossiers#fichiers--suppression
[Recherche_fichier]: https://github.com/uTork/PowerShell/wiki/Op%C3%A9ration-sur-les-fichiers-et-dossiers#fichiers--recherche
[Copie_fichier]: https://github.com/uTork/PowerShell/wiki/Op%C3%A9ration-sur-les-fichiers-et-dossiers#fichiers--copie
[Déplacement_fichier]: https://github.com/uTork/PowerShell/wiki/Op%C3%A9ration-sur-les-fichiers-et-dossiers#fichiers--d%C3%A9placement

<!---Lien pour la gestion des dsiques ou partitions de Windows -->
[Afficher les partitions]: https://github.com/uTork/PowerShell/wiki/Gestion-des-disques-et-partitions-%28Windows-8%2C-2012-et-%2B%29-#commande--get-partition
[Créer une partition]: https://github.com/uTork/Powershell/wiki/Gestion-des-disques-et-partitions-(Windows-8,-2012-et--)
[Redimensionner les partitions]: https://github.com/uTork/PowerShell/wiki/Gestion-des-disques-et-partitions-%28Windows-8%2C-2012-et-%2B%29-#commande--resize-partition
[Supprimer une partitions]: https://github.com/uTork/PowerShell/wiki/Gestion-des-disques-et-partitions-%28Windows-8%2C-2012-et-%2B%29-#commande--remove-partition
[Partition à distance]: https://github.com/uTork/PowerShell/wiki/Gestion-des-disques-et-partitions-%28Windows-8%2C-2012-et-%2B%29-#gestion-des-disques-et-partitions-%C3%A0-distance




***
