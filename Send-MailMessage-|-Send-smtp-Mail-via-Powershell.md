## Send simple email
```Powershell
$server = "relais.alcan.com"
$port = "25"
$recipient = "sebastien.maltais@alcan.com"
$sender = "client@alcan.com"
$subject = "TEST"
$MailBody = "You Receive mmy mail"


Send-MailMessage -Body $MailBody -Encoding UTF8 -From $expediteur -To $destinataire -Subject $subject -SmtpServer $server -Port $port -BodyAsHtml
```

## Send mail with attachements
```Powershell
$server = "relais.alcan.com"
$port = "25"
$recipient = "sebastien.maltais@alcan.com"
$sender = "client@alcan.com"
$subject = "TEST"
$MailBody = "You Receive mmy mail"
$Attachments "c:\download\game.zip"


Send-MailMessage -Body $MailBody -Encoding UTF8 -From $expediteur -To $destinataire -Subject $subject -SmtpServer $server -Port $port -Attachments $Attachments -BodyAsHtml
```