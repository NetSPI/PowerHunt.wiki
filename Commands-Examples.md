#### Important Note
All subfolders from this project must be present in the directory you execute PowerHunt from.

#### Authentication Examples
|Description|Command
|:-------------------------------------------------------|:-----------
|Current User|Invoke-PowerHunt -OutputDirectory "c:\temp" -Threads 100 
|Provided <br> Password| Invoke-PowerHunt -OutputDirectory "c:\temp" -Threads 100 -DomainController 10.1.1.1 -Username domain\user -Password 'SecretPasswordHere!'
|Provided <br> Credential| Invoke-PowerHunt -OutputDirectory "c:\temp" -Threads 100 -DomainController 10.1.1.1 -Credential domain\user

#### Target Examples
|Description|Command
|:-------------------------------------------------------|:-----------
|Active Directory (Default)| Invoke-PowerHunt -OutputDirectory "c:\temp" -Threads 100 -DomainController 10.1.1.1 -Username domain\user -Password 'SecretPasswordHere!'
|Single Computer | Invoke-PowerHunt -OutputDirectory "c:\temp" -Threads 100 -ComputerName Desktop123 -Username domain\user -Password 'SecretPasswordHere!'
|Computer List | Invoke-PowerHunt -OutputDirectory "c:\temp" -Threads 100 -ComputerList c:\temp\computers.txt  -Username domain\user -Password 'SecretPasswordHere!'

#### Misc Examples
|Description|Command
|:-------------------------------------------------------|:-----------
|Only run collection modules.|Invoke-PowerHunt -OutputDirectory "c:\temp" -Threads 100 -CollectOnly
|Only run analysis modules.| Invoke-PowerHunt -OutputDirectory "c:\temp" -AnalyzeOnly -OfflinePath c:\temp\Hunt-032120222126

## Command Output
<pre>
 Invoke-PowerHunt -OutputDirectory "c:\temp" -Threads 100
 ===========================================
 PowerHunt
 ===========================================
 [+][03/22/2022 17:12] Output Directory: C:\temp\Hunt-03222022171225
 [+][03/22/2022 17:12] Start active testing
 -------------------------------------------
 ENABLING POWERSHELL REMOTING
 -------------------------------------------
 [+][03/22/2022 17:12] Confirmed local administrative privileges.
 [+][03/22/2022 17:12] Checking if PS Remoting is enabled...
 [+][03/22/2022 17:12] PS Remoting appears to be enabled.
 [+][03/22/2022 17:12] Local PowerShell Remoting requirements met.
 -------------------------------------------
 DISCOVERY: DOMAIN COMPUTERS - LDAP QUERY
 -------------------------------------------
 [!][03/22/2022 17:12] TARGET: Domain Computers
 [+][03/22/2022 17:12] Attempting to access domain controller...
 [+][03/22/2022 17:12] Successful connection to domain controller: WIN-72A3HMP6OLO.DEMO.LOCAL
 [+][03/22/2022 17:12] Performing LDAP query for computers associated with the DEMO.LOCAL domain
 [+][03/22/2022 17:12] - 3 computers found
 [+][03/22/2022 17:12] Output directory: C:\temp\hunt\Hunt-03222022171225
 -------------------------------------------
 DISCOVERY: PING SCANNING
 -------------------------------------------
 [+][03/22/2022 17:12] Pinging 3 computers
 [+][03/22/2022 17:12] - 3 computers responded to ping requests.
 -------------------------------------------
 DISCOVERY: PORT SCANNING (5985/5986)
 -------------------------------------------
 [+][03/22/2022 17:12] Checking if TCP Port 5985 (NonSSL) is open on 3 computers
 [+][03/22/2022 17:12] - 3 computers have TCP port 5985 open.
 [+][03/22/2022 17:12] Checking if TCP Port 5986 (SSL) is open on 3 computers
 [+][03/22/2022 17:12] - 0 computers have TCP port 5986 open.
 [+][03/22/2022 17:12] Creating PS Remoting Target List.
 [+][03/22/2022 17:12] - 3 computers will be targeted.
 -------------------------------------------
 COLLECTION: ESTABLISH PS REMOTING SESSIONS
 -------------------------------------------
 [+][03/22/2022 17:12] - Attempting to establish PS Remoting sessions with 3 systems.
 [+][03/22/2022 17:12] - 1 PS Remoting sessions were established.
 -------------------------------------------
 COLLECTION: RUN ALL MODULES
 -------------------------------------------
 [+][03/22/2022 17:12] 12 collection modules will be run against 1 sessions.
 [+][03/22/2022 17:12] - (1 of 12) collect-connections
 [+][03/22/2022 17:13] - (2 of 12) collect-events-1102
 [+][03/22/2022 17:13] - (3 of 12) collect-events-4732
 [+][03/22/2022 17:13] - (4 of 12) collect-installed-software
 [+][03/22/2022 17:13] - (5 of 12) collect-named-pipes
 [+][03/22/2022 17:13] - (6 of 12) collect-process
 [+][03/22/2022 17:13] - (7 of 12) collect-services
 [+][03/22/2022 17:13] - (8 of 12) collect-startup-files-allusers
 [+][03/22/2022 17:13] - (9 of 12) collect-startup-registry-run
 [+][03/22/2022 17:13] - (10 of 12) collect-tasks
 [+][03/22/2022 17:13] - (11 of 12) collect-wmi-providers
 [+][03/22/2022 17:13] - (12 of 12) collect-wmi-subscriptions
 -------------------------------------------
 ANALYSIS: RUN ALL MODULES
 -------------------------------------------
 [+][03/22/2022 17:13] 33 analysis modules will be run against 12 data sources.
 [+][03/22/2022 17:13] Data Source (1 of 12): connections
 [+][03/22/2022 17:13]   0 analysis modules exist for this data source.
 [+][03/22/2022 17:13] Data Source (2 of 12): events-1102
 [+][03/22/2022 17:13]   0 analysis modules exist for this data source.
 [+][03/22/2022 17:13] Data Source (3 of 12): events-4732
 [+][03/22/2022 17:13]   4 analysis modules found, loading data source.
 [+][03/22/2022 17:13]   - (1 of 4) analyze-events-4732-add-user-by-remotecomputer
 [+][03/22/2022 17:13]   - (2 of 4) analyze-events-4732-add-user-by-workgroup
 [+][03/22/2022 17:13]   - (3 of 4) analyze-events-4732-add-user-computeraccount
 [+][03/22/2022 17:13]   - (4 of 4) analyze-events-4732-add-user
 [+][03/22/2022 17:13] Data Source (4 of 12): installed-software
 [+][03/22/2022 17:13]   2 analysis modules found, loading data source.
 [+][03/22/2022 17:13]   - (1 of 2) analyze-installed-software-mgmt
 [+][03/22/2022 17:13]   - (2 of 2) analyze-installed-software-offsec
 [+][03/22/2022 17:13] Data Source (5 of 12): named-pipes
 [+][03/22/2022 17:13]   1 analysis modules found, loading data source.
 [+][03/22/2022 17:13]   - (1 of 1) analyze-named-pipes-known-bad
 [+][03/22/2022 17:13] Data Source (6 of 12): process
 [+][03/22/2022 17:13]   0 analysis modules exist for this data source.
 [+][03/22/2022 17:13] Data Source (7 of 12): services
 [+][03/22/2022 17:13]   7 analysis modules found, loading data source.
 [+][03/22/2022 17:13]   - (1 of 7) analyze-services-badpath
 [+][03/22/2022 17:13]   - (2 of 7) analyze-services-dotnet
 [+][03/22/2022 17:13]   - (3 of 7) analyze-services-lolbas
 [+][03/22/2022 17:13]   - (4 of 7) analyze-services-mgmt-software
 [+][03/22/2022 17:13]   - (5 of 7) analyze-services-offsec-software
 [+][03/22/2022 17:13]   - (6 of 7) analyze-services-outlier-file-owner
 [+][03/22/2022 17:13]   - (7 of 7) analyze-services-unsigned
 [+][03/22/2022 17:13] Data Source (8 of 12): startup-files-allusers
 [+][03/22/2022 17:13]   6 analysis modules found, loading data source.
 [+][03/22/2022 17:13]   - (1 of 6) analyze-startup-files-allusers-dotnet
 [+][03/22/2022 17:13]   - (2 of 6) analyze-startup-files-allusers-lolbas
 [+][03/22/2022 17:13]   - (3 of 6) analyze-startup-files-allusers-mgmt-software
 [+][03/22/2022 17:13]   - (4 of 6) analyze-startup-files-allusers-offsec-software
 [+][03/22/2022 17:13]   - (5 of 6) analyze-startup-files-allusers-outlier-file-owner
 [+][03/22/2022 17:13]   - (6 of 6) analyze-startup-files-allusers-unsigned
 [+][03/22/2022 17:13] Data Source (9 of 12): startup-registry-run
 [+][03/22/2022 17:13]   7 analysis modules found, loading data source.
 [+][03/22/2022 17:13]   - (1 of 7) analyze-startup-registry-run-badpath
 [+][03/22/2022 17:13]   - (2 of 7) analyze-startup-registry-run-dotnet
 [+][03/22/2022 17:13]   - (3 of 7) analyze-startup-registry-run-lolbas
 [+][03/22/2022 17:13]   - (4 of 7) analyze-startup-registry-run-mgmt-software
 [+][03/22/2022 17:13]   - (5 of 7) analyze-startup-registry-run-offsec-software
 [+][03/22/2022 17:13]   - (6 of 7) analyze-startup-registry-run-outlier-file-owner
 [+][03/22/2022 17:13]   - (7 of 7) analyze-startup-registry-run-unsigned
 [+][03/22/2022 17:13] Data Source (10 of 12): tasks
 [+][03/22/2022 17:13]   6 analysis modules found, loading data source.
 [+][03/22/2022 17:13]   - (1 of 6) analyze-tasks-dotnet
 [+][03/22/2022 17:13]   - (2 of 6) analyze-tasks-lolbas
 [+][03/22/2022 17:13]   - (3 of 6) analyze-tasks-mgmt-software
 [+][03/22/2022 17:13]   - (4 of 6) analyze-tasks-offsec-software
 [+][03/22/2022 17:13]   - (5 of 6) analyze-tasks-outlier-file-owner
 [+][03/22/2022 17:13]   - (6 of 6) analyze-tasks-unsigned
 [+][03/22/2022 17:13] Data Source (11 of 12): wmi-providers
 [+][03/22/2022 17:13]   0 analysis modules exist for this data source.
 [+][03/22/2022 17:13] Data Source (12 of 12): wmi-subscriptions
 [+][03/22/2022 17:13]   0 analysis modules exist for this data source.
 -------------------------------------------
 REPORTING: RUN ALL MODULES
 -------------------------------------------
 - HTML (pending)
 -------------------------------------------
 SHUTDOWN
 -------------------------------------------
 [+][03/22/2022 17:13]  - Stopping active testing
 [+][03/22/2022 17:13]  - Terminating 1 PowerShell Remoting sessions.
 [+][03/22/2022 17:13]  - All sessions terminated.
 [+][03/22/2022 17:13]  - Test duration: 00:01:30.8913921
</pre>