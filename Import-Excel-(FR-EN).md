#### EN
ImportExcel is a module to manage and create Microsoft Excel files. ImportExcel is often used to transform an array of object to an Excel Sheet or import excel data in to a script to replace import-csv command.
#### FR
ImportExcel est un module pour gérer et créer des fichiers Microsoft Excel. ImportExcel est souvent utilisé pour transformer un tableau d'objets en une feuille Excel ou importer des données Excel dans un script pour remplacer la commande import-csv.

#### Installation à partir de powershell Gallery | Install from powershell gallery.
```Powershell
install-module -name importexcel
```
- Vous devez exécuter powershell ISE en tant que administrateur | You must be running ISE powershell as administrator

#### Contruire une feuille Excel qui contient tout les dossier du disque C:\ de l'ordinateur. | Create an excel sheet containing the folder of the C:\ of the computer.
```Powershell

# Liste des dossier du disque C:\ | List of Folders on the C:\ drive
$folder_list = Get-childitem -Path "c:\" -Force
* Vous devez exécuter powershell ISE en tant que administrateur | You have to execute powershell ISE as administrator
# Fichier Excel | Excel file
$ExcelSheet = "c:\folders\excelsheet.xlsx"

# Nom de la feuille dans le fichier | Worksheet name in the excel workbook
$WorkSheet = "Folder List"

# Nom du tableau dans la feuille excel | Tablename in the excel sheet
$TableName = "Folderlisttable"

# Transforme l'array en tableau excel | Transform the array in excel sheet
$folder_list | Export-Excel -Path $ExcelSheet -WorksheetName $WorkSheet -TableName $TableName -TableStyle Medium6
```

#### Convert an array of object to an Excel Sheet (complex)
```Powershell
### Creation de l'array
$array = @()

### set to $null
$temp = $null

while($temp -lt "20"){

 
 $temp = $count++

 ### Pause 
 Start-Sleep -Seconds 1

 ### Load Process
 $process_list = get-process

   
        foreach($process in $process_list){

            ### variable creation
            $proc_name = $process.processname
            $cpu = $process.TotalProcessorTime
            $mem = [math]::Round($process.VirtualMemorySize/1mb,2)


        
            ### PSOBject creation 
            $obj = New-Object PSObject
            
            Add-Member -InputObject $obj -MemberType NoteProperty -Name "Process Name" -Value $proc_name -force
            Add-Member -InputObject $obj -MemberType NoteProperty -Name "Temp processor" -Value $cpu -force
            Add-Member -InputObject $obj -MemberType NoteProperty -Name "Memoire(MB)" -Value $mem -force

            ### Add the object to the array
            $array += $obj

        }
}

### Excel file
$excelfile  = "c:\power\excel_process.xlsx"


# excel sheet information
$worksheetname = "Process"
$tablestyle = "Medium9"
$tablename = "process"
 
### Transform the array to excel
$array | Export-Excel -Path $excelfile -WorksheetName $worksheetname -FreezeTopRow -AutoSize -TableStyle $tablestyle -TableName $tablename
```