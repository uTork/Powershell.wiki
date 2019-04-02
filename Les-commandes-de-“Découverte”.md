**Get-Command** | *Permet d’afficher les informations sur les commandes. Comme la syntaxe pour l’exécuter etc…*  

```Powershell
get-command -Name New-Item -ShowCommandInfo
```
**Get-Help** | Aide de base sur les commandes (utiliser avec -full pour l’aide complet ou -example pour les exemples)

```Powershell
Get-Help New-Item -full
```  
**Get-Member** | Informations sur les méthodes et propriétés des objets (la plus importantes à ce rappeler) 

```Powershell
Get-childitem "c:\" -recurse | get-member
```
**Get-PSDrive** | Informations sur les lecteurs C: D: ….Z:\ en PowerShell 

```Powershell
get-psdrive -Name "c"
```
**Get-Module** | Affiche la liste des “modules” actuellement chargés
 
```Powershell
Get-Module
```