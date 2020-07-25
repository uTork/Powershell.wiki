FR

Pour exécuter des scripts Powershell (i.e. fichier ps1) sur une machine, il faut que la politique d’exécution du système le permette. Cette politique n’est pas vraiment un élément de sécurité mais juste un dispositif pour éviter d’exécuter du code Powershell par inadvertance.

EN

To run Powershell scripts (i.e. ps1 file) on a machine, the system's execution policy must allow it. This policy is not really a security feature, but just a device to prevent inadvertent execution of powershell code.

#### Pour autoriser l'éxécution de script globalement sur votre serveur ou ordinateur. | To allow script execution globally on your server or computer.
```powershell
Set-ExecutionPolicy Unrestricted
```

#### Pour connaître la politique d’exécution des scripts powershell. | To know the policy for executing powershell scripts.
```powershell
Get-ExecutionPolicy -List
```
       
#### Les informations indiquées permettent de savoir quelle est la politique d’exécution suivant une portée (i.e. scope)
#### The information indicated makes it possible to know what the execution policy is according to a scope.

| Politiques | Description | 
| ------- | -------- |
| Process | portée du processus Powershell |
| CurrentUser | portée de l’utilisateur actuel |
| LocalMachine | portée pour tous les utilisateurs de la machine |
| UserPolicy | portée du groupe d’utilisateurs pour l’utilisateur actuel | 
| MachinePolicy | portée du groupe d’utilisateurs pour tous les utilisateurs de la machine.|
       
                     
#### Les valeurs possibles de la politique sont
| Valeurs | Description |
| -------- | ------- |
| Restricted | on ne peut pas exécuter des scripts Powershell |
| AllSigned | pour s’exécuter les scripts doivent être signés par un éditeur de confiance. |
| RemoteSigned | les scripts écrits localement sont autorisés en revanche les scripts téléchargés doivent être signés par un éditeur de     confiance. Il est possible d’autoriser les scripts téléchargés et non signés en utilisant la cmdlet Unblock-File.* |
| Unrestricted | tous les scripts peuvent être exécutés. Un message d’avertissement est affiché lors de l’exécution de scripts téléchargés informant des risques. |
| ByPass | aucune vérification n’est effectuée, tous les scripts peuvent être exécutés |

