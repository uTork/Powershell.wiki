Windows PowerShell Module for managing file and folder security on NTFS volumes

Prerequisites: **Powershell 5.1**

#### Module installation:
```Powerhsell
Install-Module -name NTFSSecurity
```
#### Add NTFS permission on a specific folder
```Powershell
# Folder 
$folder = "\\server01\it_share"

# Access Right (Read,Modify,FullControl)
$right = "read"

# Active Directory Users and Groups
$account = @("alec.wyatt","barrett.nunez")

# Add the NTFS permission to the folder and -appliesto is dynamic when you type the command
Add-NTFSAccess –Path $folder –Account $account –AccessRights $right -AppliesTo SubfoldersOnly
```
###Remove NTFS permission on a Folder
```Powershell
# Folder 
$folder = "\\server04\it_share"

# Access Right (Read,Modify,FullControl)
$right = "read"

# Active Directory Users and Groups
$account = @("alec.wyatt","barrett.nunez")

# Remove NTFS Right
Add-NTFSAccess –Path $folder –Account $account –AccessRights $right
```

#### Add NTFS permission on a specific file
```Powershell
# File 
$file = "\\server01\it_share\atome.txt"

# Access Right (Read,Modify,FullControl)
$right = "modify"

# Active Directory Users and Groups
$account = @("alec.wyatt","barrett.nunez")

# Command to change the NTFS property of the folder
Add-NTFSAccess –Path $file –Account $account –AccessRights $right
```

#### Remove NTFS permission on a specific file
```Powershell
# File 
$file = "\\server01\it_share\atome.txt"

# Access Right (Read,Modify,FullControl)
$right = "modify"

# Active Directory Users and Groups
$account = @("alec.wyatt","barrett.nunez")

# Command to change the NTFS property of the folder
remove-NTFSAccess –Path $file –Account $account –AccessRights $right
```

#### Copy NTFS permission from source to destination folder
```Powershell
# Source folder
$source = "c:\power\it_share"

# Destination folder
$destination = "c:\intel\it_new_share"

# Set permission from the source and apply NTFS permission to the destination
Get-NTFSAccess –Path $source | Add-NTFSAccess -path $destination
```

## Scripts exemples

**Disaster recovery**: This script restore the NTFS permission to default owner on the home folder of the user.
                   I get the username from the name of the user home folder. 
```Powershell
# Home folder root
$home_folder = "\\server01\home\"

# Create a list of user home folder
$users_home_list = Get-ChildItem -path $home_folder 

# Set the ownership
foreach($user_home in $users_home_list){
    
    # Extract the username from the folder name
    $user =   $user_home.name
    # Path of the user home folder
    $user_home_path =  $user_home.fullname

    # Add user as the owner of the folder
    Set-NTFSOwner -Account $user -Path $user_home_path

    # Add the user Full control permission on the folder
    Add-NTFSAccess –Account $user –path $user_home_path –AccessRights FullControl
}
```
