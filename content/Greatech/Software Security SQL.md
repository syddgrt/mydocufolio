### Implementation of SQL Server SAC (Surface Area Configuration)
- To reduce the exposed surface area by reducing the overall exposure of a setting/option/configuration/services

Follows standards from CIS benchmark

---

### Run SQL Server Vulnerability Assessment from Powershell


Get-InstalledModule -Name SqlServer -AllVersions

guna ni check version

##### 1. Temporarily allow script execution for this session  
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass -Force

##### 2. Import the correct version of the SqlServer module (the one that includes the scan cmdlet)  
Import-Module SqlServer -RequiredVersion 21.1.18256 -Force

##### 3. Run the vulnerability assessment scan and export the results  
Invoke-SqlVulnerabilityAssessmentScan `  
    -ServerInstance "CSL-0527\SQLEXPRESS" `  
    -Database "T1000AppDb" `  
    -ScanId "T1000AppDb_FirstScan" |  
Export-SqlVulnerabilityAssessmentScan `  
    -FolderPath "C:\Users\syedmuhdhaikal\Documents\T1000AppDb_Scan.xlsx"

run powershell as administrator dulu weyh dengan tukaq server instance sblum run command