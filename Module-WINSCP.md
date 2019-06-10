This module use the Winscp assembly. You dont have to install any other software. This module give all the winscp functionnality.

Prerequisites: **Powershell 5.1**

Module installation:
```Powershell
install-module -name winscp
```

Create SFTP connexion
```Powershell
# Formated date for log filename
$date_log = (get-date).tostring("ddMMyyyy")

# Log  Folder
$log_folder = "c:\power\"

# Log path with filename
$log = $log_folder + "log_" + $date_log + ".txt"

# SFTP server address or hostname
$srv = "192.168.174.134"

# Port TCP/IP
$port = "22"

# SFTP username and password
$username = "test"                                                                                              
$password = ConvertTo-SecureString "password" -AsPlainText -Force                                                 
$credential = New-Object -typename System.Management.Automation.PSCredential -argumentlist $username, $password

# FTP mode (passive,active)
$ftpmode = "passive"

# SSHHOSTKEYFINGERPRINT Extracted from a previous connexion with Winscp GUI
$sshkeyfingerprint = "ssh-ed25519 256 dXJkkP6V2VVmyfy1TxYQlbQsrhXbbayq/cws8jwMz2Q="

# Protocole (FTP,SFTP)
$protocole = "SFTP"

# Winscp Session options
$session_options = New-WinSCPSessionOption -HostName $srv -Credential $credential -FtpMode $ftpmode -PortNumber $port -Protocol $protocole -SshHostKeyFingerprint $sshkeyfingerprint 

# Active Connexion to SFTP Server
$connexion = New-WinSCPSession -SessionOption $session_options -SessionLogPath $log
```
Upload files to the server
```Powershell
# upload folder
$upload = "C:\power\upload\"

$files_list = (Get-ChildItem -path $upload -Recurse).fullname

foreach($file in $files_list){

Send-WinSCPItem -LocalPath $file -WinSCPSession $connexion

}
```
Download files from the server
```Powershell
# Download folder
$download = "C:\power\download\"

$download_list = (Get-WinSCPChildItem -WinSCPSession $connexion).FullName

foreach($file in $download_list){

Receive-WinSCPItem -RemotePath $file -WinSCPSession $connexion -LocalPath $download

}
```
Close the Winscp SFTP connexion
```Powershell
Remove-WinSCPSession -WinSCPSession $connexion
```