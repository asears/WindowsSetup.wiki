```
Get-Module | Select Name
```

Name                           
----                           
Azure                          
Azure.Storage                  
AzureAutomationAuthoringToolkit
AzureRM.DataFactories          
AzureRM.DataLakeAnalytics      
AzureRM.DataLakeStore          
AzureRM.Insights               
AzureRM.KeyVault               
AzureRM.OperationalInsights    
AzureRM.Profile                
ISE                            
Microsoft.PowerShell.Management
Microsoft.PowerShell.Security  
Microsoft.PowerShell.Utility   
Microsoft.WSMan.Management     
PackageManagement              
PowerShellGet                  
PSWorkflow                     
SQLASCMDLETS                   
SQLASCMDLETS                   
SQLASCMDLETS                   
Sqlps                          
SQLPS                          




| ModuleType Version    Name                                ExportedCommands                                    |                                           |                               |                               |
|---------------------------------------------------------------------------------------------------------------|-------------------------------------------|-------------------------------|-------------------------------|
| ---------- -------    ----                                ----------------                                    |                                           |                               |                               |
| Manifest   4.0.0      Azure                               {Add-AzureAccount                                   | Add-AzureApplicationGatewaySslCertificate | Add-AzureCertificate          | Add-A...                      |
| Manifest   3.0.0      Azure.Storage                       {Get-AzureStorageBlob                               | Get-AzureStorageBlobContent               | Get-AzureStorageBlobCopyState | Get-Az...                     |
| Script     0.2.3.9    AzureAutomationAuthoringToolkit     {Get-AutomationCertificate                          | Get-AutomationConnection                  | Get-AutomationVariable        | Get-AzureAu...                |
| Manifest   3.0.0      AzureRM.DataFactories               {Get-AzureRmDataFactory                             | Get-AzureRmDataFactoryActivityWindow      | Get-AzureRmDataFactoryData... |                               |
| Manifest   3.0.0      AzureRM.DataLakeAnalytics           {Add-AzureRmDataLakeAnalyticsDataSource             | Add-AzureRmDataLakeAnalyticsFirewallRule  | Get-Az...                     |                               |
| Manifest   4.0.0      AzureRM.DataLakeStore               {Add-AzureRmDataLakeStoreFirewallRule               | Add-AzureRmDataLakeStoreItemContent       | Add-AzureRmDa...              |                               |
| Manifest   3.0.0      AzureRM.Insights                    {Add-AzureRmAutoscaleSetting                        | Add-AzureRmLogAlertRule                   | Add-AzureRmLogProfile         | Add-AzureRm...                |
| Manifest   3.0.0      AzureRM.KeyVault                    {Add-AzureKeyVaultCertificate                       | Add-AzureKeyVaultCertificateContact       | Add-AzureKeyVaultKey          | ...                           |
| Manifest   3.0.0      AzureRM.OperationalInsights         {Disable-AzureRmOperationalInsightsIISLogCollection | Disable-AzureRmOperationalInsightsLi...   |                               |                               |
| Manifest   3.0.0      AzureRM.Profile                     {Add-AzureRmAccount                                 | Add-AzureRmEnvironment                    | Disable-AzureRmDataCollection | Enable-AzureR...              |
| Script     1.0.0.0    ISE                                 {Get-IseSnippet                                     | Import-IseSnippet                         | New-IseSnippet}               |                               |
| Manifest   3.1.0.0    Microsoft.PowerShell.Management     {Add-Computer                                       | Add-Content                               | Checkpoint-Computer           | Clear-Content...}             |
| Manifest   3.0.0.0    Microsoft.PowerShell.Security       {ConvertFrom-SecureString                           | ConvertTo-SecureString                    | Get-Acl                       | Get-AuthenticodeSignature...} |
| Manifest   3.1.0.0    Microsoft.PowerShell.Utility        {Add-Member                                         | Add-Type                                  | Clear-Variable                | Compare-Object...}            |
| Manifest   3.0.0.0    Microsoft.WSMan.Management          {Connect-WSMan                                      | Disable-WSManCredSSP                      | Disconnect-WSMan              | Enable-WSManCredSSP...}       |
| Binary     1.0.0.1    PackageManagement                   {Find-Package                                       | Find-PackageProvider                      | Get-Package                   | Get-PackageProvider...}       |
| Script     1.0.0.1    PowerShellGet                       {Find-Command                                       | Find-DscResource                          | Find-Module                   | Find-RoleCapability...}       |
| Manifest   2.0.0.0    PSWorkflow                          {New-PSWorkflowExecutionOption                      | New-PSWorkflowSession                     | nwsn}                         |                               |
| Manifest   1.0        SQLASCMDLETS                        {Add-RoleMember                                     | Backup-ASDatabase                         | Invoke-ASCmd                  | Invoke-ProcessCube...}        |
| Manifest   1.0        SQLASCMDLETS                        {Add-RoleMember                                     | Backup-ASDatabase                         | Invoke-ASCmd                  | Invoke-ProcessCube...}        |
| Manifest   2.0        SQLASCMDLETS                        {Add-RoleMember                                     | Backup-ASDatabase                         | Invoke-ASCmd                  | Invoke-ProcessCube...}        |
| Script     0.0        Sqlps                                                                                   |                                           |                               |                               |
| Manifest   1.0        SQLPS                               {Add-SqlAvailabilityDatabase                        | Add-SqlAvailabilityGroupListenerStaticIp  | Backup-SqlDatabas...          |                               |