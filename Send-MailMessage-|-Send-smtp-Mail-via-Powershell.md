Prerequesites: SMTP Server | Powershell ISE/Powershell

## Office 365 simple mail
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

## Send simple email
```Powershell
$server = "relais.alcan.com"
$port = "25"
$recipient = "sebastien.maltais@alcan.com"
$sender = "client@alcan.com"
$subject = "TEST"
$MailBody = "You Receive mail"


Send-MailMessage -Body $MailBody -Encoding UTF8 -From $sender -To $recipient -Subject $subject -SmtpServer $server -Port $port -BodyAsHtml
```

## Send mail with attachements
```Powershell
$server = "relais.alcan.com"
$port = "25"
$recipient = "sebastien.maltais@alcan.com"
$sender = "client@alcan.com"
$subject = "TEST"
$MailBody = "You Receive powershell mail"
$Attachments "c:\download\game.zip"


Send-MailMessage -Body $MailBody -Encoding UTF8 -From $recipient -To $sender -Subject $subject -SmtpServer $server -Port $port -Attachments $Attachments -BodyAsHtml
```

## Send mail with HTML Body created custom.
```Powershell
# Server list to analyze
$server_list = get-content -Path C:\power\server.txt

#Event Log name
$nom_journaux = "application"

#Event ID
$event_id = "16384"

#HMTL Table Header
$body = '
<head>
<style>
table, th, td {
  border: 1px solid black;
}
</style>
</head>
<body>
<p align="center"> Events Reports</p>
<table>
  <tr>
    <th>Server</th>
    <th>Date</th> 
    <th>Message</th>
  </tr>
  '
  
foreach($srv in $server_list){

    #Event List
    $event_list = Get-WinEvent -ComputerName $srv -LogName $nom_journaux | ? {$_.id -eq $event_id}

    foreach($event in $event_list){

    #Variable creation
    $id = $event.id
    $date = $event.TimeCreated
    $message = $event.Message

    # Table Cell creation
    $body += "<tr><th>" + $srv +"</th><th>" + $date + "</th><th>" + $message + "</th></tr>"

    }
}

#Close HTML Table
$body += '</table></boby>'


$date_send = get-date


$server = "relais.alcan.com"
$port = "25"
$recipient = "sebastien.maltais@alcan.com","administrator@alcan.com","bob_larouche@alcan.com"
$sender = "client@alcan.com"
$subject = "Event Report " + $event_id + " " + $date_send 
$MailBody = $body


#send mail
Send-MailMessage -Body $MailBody -Encoding UTF8 -From $sender -To $recipient -Subject $subject -SmtpServer $server -Port $port -BodyAsHtml
```

## Send Mail to users of AD Organization Unit
```Powershell
# Mail address of the user of the Orgasnization Unit
$to = (get-aduser -Filter * -SearchBase "OU=employer,OU=alcan,DC=alcan,DC=com" -Properties *).EmailAddress

$server = "relais.alcan.com"
$port = "25"
$subject = "Mail Active Directory"
$MailBody = "Mail to OU member"
$from = "powershell@alcan.com"


Send-MailMessage -Body $MailBody -Encoding UTF8 -From $from -To $to -Subject $subject -SmtpServer $server -Port $port -BodyAsHtml
```

## Send Mail to member of an AD Security Group
```Powershell
# Ad group name
$group = "Primary Teacher"

# Mail address of the user of the Orgasnization Unit
$to = (Get-ADGroupmember -Identity $group | get-aduser -Properties *).EmailAddress

$server = "relais.alcan.com"
$port = "25"
$subject = "Mail Active Directory"
$MailBody = "Mail to the security group"
$from = "powershell@alcan.com"


Send-MailMessage -Body $MailBody -Encoding UTF8 -From $from -To $to -Subject $subject -SmtpServer $server -Port $port -BodyAsHtml
``` 
