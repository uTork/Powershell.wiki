Windows PowerShell Module for managing file and folder security on NTFS volumes

Prerequisites: **Powershell 5.1**

Module installation:
```Powerhsell
Install-Module -name NTFSSecurity
```
Add NTFS permission to a specific folder
```Powershell
# Folder 
$folder = "c:\power\it_share"

# Access Right (Read,Modify,FullControl)
$right = "read"

# Active Directory Users and Groups
$account = @("alec.wyatt","barrett.nunez")

# Command to Add the NTFS permission to the folder
Add-NTFSAccess –Path $folder –Account $account –AccessRights $right
```

Add NTFS permission to a specific file
```Powershell
# File 
$file = "c:\power\it_share\atome.txt"

# Access Right (Read,Modify,FullControl)
$right = "modify"

# Active Directory Users and Groups
$account = @("alec.wyatt","barrett.nunez")

# Command to change the NTFS property of the folder
Add-NTFSAccess –Path $file –Account $account –AccessRights $right
```

Copy NTFS permission from source to destination folder
```Powershell
# Source folder
$source = "c:\power\it_share"

# Destination folder
$destination = "c:\intel\it_new_share"

# Set permission from the source and apply NTFS permission to the destination
Get-NTFSAccess –Path $source | Add-NTFSAccess -path $destination
```