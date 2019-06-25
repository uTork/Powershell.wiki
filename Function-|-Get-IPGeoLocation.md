**Prerequesite | PowerShell 5.1 & Internet**

Example : 

### Group IP Address by Country
```Powershell
$ip_list = @(
             "5.153.63.162"
             "159.8.223.72"
             "169.38.84.49"
             "169.46.49.132"
             "23.246.195.8"
             "184.173.213.195"
             "159.122.100.42"
             "119.81.134.226"
             "5.10.105.200"
             "158.176.86.249"
             "168.1.68.251"
             )

$GeoLocation_list = $ip_list | foreach{get-ipgeolocation -IP $_ -APIKEY "487ba014a691ed95652c53f217f0b3"}

$country_group = $GeoLocation_list | group-object -Property country_name | Select-Object Count,Name

$message = "IP address by Country"
clear
write-output $message
write-output $country_group

```



### The code of the Get-IpGeoLocation | Copy them to powershell ISE and run it
```Powershell
function Get-ipGeoLocation{
<#
.SYNOPSIS
Get geolocation of an ip address. You need an FREE API Key from IPSTACK https://ipstack.com/product
.DESCRIPTION
Use the free api from IPSTACK to resolve the location of ip address
.PARAMETER IP
The ip address to resolve.
.PARAMETER APIKEY
 FREE API Key from IPSTACK https://ipstack.com/product
.PARAMETER isPowershell
Open the isPowerShell Wiki with example on the function
.LINK
Sebastien Maltais
sebastien_maltais@hotmail.com
GIT: https://github.com/uTork/Powershell/
LinkedIn: https://www.linkedin.com/in/sebastienmaltais/
FaceBook: http://www.facebook.com/isPowerShell
#>

[CmdletBinding()]

param(
      [string]$IP,
      [string]$APIKEY,
      [switch]$isPowerShell
     )

if($isPowerShell -eq $true){start-process "https://github.com/uTork/Powershell/wiki/Function-%7C-Get-IPGeoLocation";break}

# Api address
$api = "http://api.ipstack.com/" + $ip + "?access_key=$APIKEY"

# Query IPSTACK server
Invoke-RestMethod -Uri $api
}
```
