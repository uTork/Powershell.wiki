## This function in directly linked to the IPSTACK API Server.

Prerequesite | PowerShell 5.1 & Internet

Example : 

Group IP Address by Country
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

$GeoLocation_list = $ip_list | foreach{get-ipgeolocation -IP $_ -APIKEY "487ba0148ea691ed95652c53f217f0b3"}

$country_group = $GeoLocation_list | group-object -Property country_name | Select-Object Count,Name

$message = "IP address by Country"
clear
write-output $message
write-output $country_group

```
