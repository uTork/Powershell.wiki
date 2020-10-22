Pour envoyer des courriels vous devez disposer d’un serveur SMTP pour les relayer vers le destinataire. Vous devez utiliser le serveur SMTP interne de votre client et faire autoriser le serveur sur laquelle vous exécuter le script.

### Pour envoyer un courriel Office 365 SMTP

```Powershell  
$user = "pinatubo@hawai.com"
$password = ConvertTo-SecureString "Coconut3243!" -AsPlainText -Force
$cred= New-Object System.Management.Automation.PSCredential ($user,$password)

$smtp = "smtp.office365.com"
$port = "587"
$subject = "Le sujet du jour"
$body = "text in the message"
$from = $user
$to = "tondeuse@mail.com"

Send-MailMessage -To $to -from $from -Subject $subject -Body $body -BodyAsHtml -smtpserver $smtp -usessl -Credential $cred -Port $port 
```
<br/>

### Pour envoyer un simple courriel

```Powershell
$serveur = "relais.alcan.com"
$port = "25"
$destinataire = "sebastien.maltais@alcan.com"
$expediteur = "client@alcan.com"
$sujet = "Courriel de TEST"
$corp_du_message = "Ceci est le corp du message"


Send-MailMessage -Body $corp_du_message -Encoding UTF8 -From $expediteur -To $destinataire -Subject $sujet-SmtpServer $serveur -Port $port -BodyAsHtml
```
<br/>

### Envoyer un courriel avec pièce jointe à plusieurs destinataire
```Powershell
$serveur = "relais.alcan.com"
$port = "25"
$destinataire = "sebastien.maltais@alcan.com","administrator@alcan.com","bob_larouche@alcan.com"
$expediteur = "client@alcan.com"
$sujet = "Courriel de TEST"
$corp_du_message = "Ceci est le corp du message"
$piece_jointe = "C:\power\fichier.zip"


Send-MailMessage -Body $corp_du_message -Encoding UTF8 -From $expediteur -To $destinataire -Subject $sujet-SmtpServer $serveur -Port $port -Attachments $piece_jointe -BodyAsHtml
```
<br/>

### Envoyer un courriel avec un tableau HTML 

Dans cette exemple. Le script analyse les journaux des serveurs pour retrouver le numero d'évènement précis et de construire un tableau HTML.
```Powershell
# Liste des serveurs à analyser
$server_list = get-content -Path C:\power\server.txt

#Nom du journaux et numero de l'evenement
$nom_journaux = "application"

#Numero de l'événement rechercher
$event_id = "16384"

#Entête du tableaux avec les titre des colonnes
$body = '
<head>
<style>
table, th, td {
  border: 1px solid black;
}
</style>
</head>
<body>
<p align="center"> Rapport des évènements</p>
<table>
  <tr>
    <th>Serveur</th>
    <th>Date</th> 
    <th>Message</th>
  </tr>
  '
  
foreach($srv in $server_list){

    #Liste des evenements
    $event_list = Get-WinEvent -ComputerName $srv -LogName $nom_journaux | ? {$_.id -eq $event_id}

    foreach($event in $event_list){

    #Création des variables
    $id = $event.id
    $date = $event.TimeCreated
    $message = $event.Message

    #Création des cellules du tableau à partir de la liste des éevènements
    $body += "<tr><th>" + $srv +"</th><th>" + $date + "</th><th>" + $message + "</th></tr>"

    }
}

#Fermeture du tableau et de la page HTML
$body += '</table></boby>'


$date_envoie = get-date

$serveur = "relais.alcan.com"
$port = "25"
$destinataire = "sebastien.maltais@alcan.com","administrator@alcan.com","bob_larouche@alcan.com"
$expediteur = "client@alcan.com"
$sujet = "Rapport de l'évènement " + $event_id + " " + $date_envoie 
$corp_du_message = $body

#Envoie du Courriel
Send-MailMessage -Body $corp_du_message -Encoding UTF8 -From $expediteur -To $destinataire -Subject $sujet-SmtpServer $serveur -Port $port -Attachments $piece_jointe -BodyAsHtml
```
<br/>

### Envoyer un courriel aux utilisateur d'une unité d'organisation Active Directory
```Powershell

#Liste des courriels des utilisateurs basé sur l'OU
$destinataire = (get-aduser -Filter * -SearchBase "OU=employer,OU=alcan,DC=alcan,DC=com" -Properties *).EmailAddress

$serveur = "relais.alcan.com"
$port = "25"
$sujet = "Courriel Active Directory"
$corp_du_message = "Ceci est le corp du message"
$expediteur = "powershell@alcan.com"


Send-MailMessage -Body $corp_du_message -Encoding UTF8 -From $expediteur -To $destinataire -Subject $sujet-SmtpServer $serveur -Port $port -BodyAsHtml

```
<br/>

### Envoie de courriel aux membres d'un groupe de sécurité Active Directory
```Powershell
#Liste des utilisateur d'un groupe

$goupe = "GR_EMP_SECURITER"

$destinataire = (Get-ADGroupmember -Identity $goupe | get-aduser -Properties *).EmailAddress

$serveur = "relais.alcan.com"
$port = "25"
$sujet = "Courriel Active Directory"
$corp_du_message = "Ceci est le corp du message"
$expediteur = "powershell@alcan.com"


Send-MailMessage -Body $corp_du_message -Encoding UTF8 -From $expediteur -To $destinataire -Subject $sujet-SmtpServer $serveur -Port $port -BodyAsHtml
```