### Entrer dans la session du serveur Windows Core
```Powershell
$computer = "192.168.0.119"
$password = ConvertTo-SecureString "P"assword9999" -AsPlainText -Force
$cred= New-Object System.Management.Automation.PSCredential ("administrator",$password)

Enter-PSSession -ComputerName $computer -Credential $cred
```