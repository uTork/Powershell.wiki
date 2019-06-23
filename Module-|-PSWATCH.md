Description: This module audit the operation on file and folder.
## Module installation
```Powershell
# Download from developer repository
iex ((new-object net.webclient).DownloadString("http://bit.ly/Install-PsWatch"))

# To use the module you have to import it.
Import-Module pswatch
```

## Usage Example
```Powershell
# Chargement du module PSWATCH
Import-Module pswatch

# Surveillance du dossier C:\POWER sur mon disque C:. Cela permet d'auditer un dossier la creation,supression, modification de fichier dans un dossier.
watch -includeChanged -includeCreated -includeDeleted -includeRenamed -includeSubdirectories -location c:\power
```