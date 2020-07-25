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
       
#### Les informations indiquées permettent de savoir quelle est la politique d’exécution suivant une portée (i.e. scope) | The information indicated makes it possible to know what the execution policy is according to a scope.

| Politiques | Description | 
| ------- | -------- |
| Process | Powershell process |
| CurrentUser | User actually connected to the computer |
| LocalMachine | Local Machine used |
| UserPolicy | All local user policy | 
| MachinePolicy | All Machine policy |
       
                     
#### Les valeurs possibles de la politique / Possible values of politics
| Valeurs | Description |
| -------- | ------- |
| Restricted | on ne peut pas exécuter des scripts Powershell / we cannot run Powershell scripts |
| AllSigned | pour s’exécuter les scripts doivent être signés par un éditeur de confiance. / To run scripts must be signed by a trusted editor. |
| RemoteSigned | les scripts écrits localement sont autorisés en revanche les scripts téléchargés doivent être signés par un éditeur de confiance. Il est possible d’autoriser les scripts téléchargés et non signés en utilisant la cmdlet Unblock-File.* / Scripts written locally are allowed, however, downloaded scripts must be signed by a trusted editor. Downloaded and unsigned scripts can be authorized using the Unblock-File cmdlet. * |
| Unrestricted | tous les scripts peuvent être exécutés. Un message d’avertissement est affiché lors de l’exécution de scripts téléchargés informant des risques. / All scripts can be executed. A warning message is displayed when running downloaded scripts advising of the risks. |
| ByPass | Aucune vérification n’est effectuée, tous les scripts peuvent être exécutés. / No verification is performed, all scripts can be executed.|

