**Description:** ImportExcel is a module to manage and create Microsoft Excel files. ImportExcel is often used to transform an array of object to an Excel Sheet or import excel data into a script to replace import-csv command.

#### Install the module
```Powershell
install-module -name importexcel
```
#### Convert an array of object to an Excel Sheet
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