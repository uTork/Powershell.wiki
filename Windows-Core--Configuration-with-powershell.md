### Entrer dans la session du serveur Windows Core
```Powershell
$computer = "192.168.0.119"
$password = ConvertTo-SecureString "P"assword9999" -AsPlainText -Force
$cred= New-Object System.Management.Automation.PSCredential ("administrator",$password)

Enter-PSSession -ComputerName $computer -Credential $cred
```

### Configurer l'adresse IP statique du serveur.
```Powershell
# Configurer l'adresse IP comme statique.

$nic_name = "Ethernet"
$ip = "192.168.0.119"
$ip_family = "IPV4"
$subnetmask_bits = "24"
$gateway = "192.168.0.1"
$dns_server = "8.8.8.8,8.8.4.4"

# Supression de l'ancienne adresse IP/DHCP
Remove-NetIPAddress -InterfaceAlias $nic_name -Confirm:$false

# Configuration de l'adresse ip, du masque de sous réseau et de la gateway
New-NetIPAddress -InterfaceAlias $nic_name -IPAddress $ip -AddressFamily IPv4 -DefaultGateway $gateway -PrefixLength $subnetmask_bits

# Configuration des serveurs DNS 
Set-DnsClientServerAddress -InterfaceAlias $nic_name -ServerAddresses $dns_server
```