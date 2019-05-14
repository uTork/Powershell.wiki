# Source folder
$source = "c:\power\it_share"

# Destination folder
$destination = "c:\intel\it_new_share"

# et permission from the source and apply NTFS permission to the destination
Get-NTFSAccess –Path $source | Add-NTFSAccess -path $destination