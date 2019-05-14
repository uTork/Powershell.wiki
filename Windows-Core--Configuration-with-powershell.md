### Open powershell remote session Windows Core
```Powershell
$computer = "192.168.0.119"
$password = ConvertTo-SecureString "Password9999" -AsPlainText -Force
$username = "administrator"
$cred= New-Object System.Management.Automation.PSCredential ($username,$password)

Enter-PSSession -ComputerName $computer -Credential $cred
```
### Set the execution polcy to unrestricted. 
Needed to use the module from online microsoft repository. Execute only once.
```powershell
Set-ExecutionPolicy -ExecutionPolicy Unrestricted
```

### Configure static ip address
```Powershell
# ip configuration
$nic_name = "Ethernet"
$ip = "192.168.0.119"
$ip_family = "IPV4"
$subnetmask_bits = "24"
$gateway = "192.168.0.1"
$dns_server = "8.8.8.8,8.8.4.4"

# Remove old ip address
Remove-NetIPAddress -InterfaceAlias $nic_name -Confirm:$false

# Create the new ip address
New-NetIPAddress -InterfaceAlias $nic_name -IPAddress $ip -AddressFamily IPv4 -DefaultGateway $gateway -PrefixLength $subnetmask_bits

# Set DNS server
Set-DnsClientServerAddress -InterfaceAlias $nic_name -ServerAddresses $dns_server
```

### Run windows update and install update

Install windows update module from powershell Gallery Repository
```Powershell
install-module -name pswindowsupdate
```