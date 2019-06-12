**Description:** ImportExcel is a module to manage and create Microsoft Excel files. ImportExcel is often used to transform an array of object to an Excel Sheet or import excel data into a script to replace import-csv command.

#### Install the module
```Powershell
install-module -name importexcel
```
#### Convert an array of object to an Excel Sheet (simple)
```Powershell

# List of Folders on the c: drive
$folder_list = Get-childitem -Path "c:\" -Force

# Excel file
$ExcelSheet = "c:\folders\excelsheet.xlsx"

# Worksheet name in the excel workbook
$WorkSheet = "Folder List"

# Worksheet name in the excel workbook
$TableName = "Folderlisttable"

# Export the object to the excel sheet and transform the data to table.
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
 
### Verse l'array dans le pipe vers import excel
$array | Export-Excel -Path $excelfile -WorksheetName $worksheetname -FreezeTopRow -AutoSize -TableStyle $tablestyle -TableName $tablename
```