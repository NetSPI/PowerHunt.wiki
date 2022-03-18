## Domain Joined System
### Example 1
The example below shows the syntax for running the script from a domain joined system without providing alternative credentials or a specific domain controller.
<pre>
Invoke-HuntPersistPR -OutputDirectory "c:\temp" -Threads 100 
</pre>

### Example 2
The example below shows the syntax for running the script from a domain joined system while providing a specific domain controller.
<pre>
Invoke-HuntPersistPR -OutputDirectory "c:\temp" -Threads 100 -DomainController 10.1.1.1
</pre> 

### Example 3
The example below shows the syntax for running the script from a domain joined system using alternative credentials.
<pre>
Invoke-HuntPersistPR -OutputDirectory "c:\temp" -Threads 100 -DomainController 10.1.1.1 -Credentials domain\user
</pre> 

## Non Domain Joined System
### Example 1
The example below shows the syntax for running the script from a system that has NOT been joined to the target domain.
<pre>
runas /netonly /user:domain\user powershell.exe
Invoke-HuntPersistPR -Threads 100 -OutputDirectory c:\temp -DomainController 10.1.1.1 -Username domain\user -password 'password'
</pre>

### Example 2
The example below shows the syntax for running the script from a domain joined system using alternative credentials.
<pre>
runas /netonly /user:domain\user powershell.exe
Invoke-HuntPersistPR -OutputDirectory "c:\temp" -Threads 100 -DomainController 10.1.1.1 -Credentials domain\user
</pre> 

## Invoke-HuntPersistPR Output
Below is a summary of the output generated from Invoke-HuntPersistPR. Each run of the script will generate its own folder that includes the domain and the associated date/timestamp.  Files generated from Invoke-HuntPersistPR can be found in the following directories.

#### Command Output Directories
|Directory|Description
|:-------------------------------------------------------|:-----------
|\discovery|Files contianing active domain computers with PS remoting enabled sampled during testing.
|\collection|Files containing collected data from targeted data sources that can be analyzed offline.
|\analysis|Invoke-HuntPersistPR will filter the collected data using the analysis modules and generate .csv files that can be analyzed offline.

#### Command Output Example
<pre>
Invoke-HuntPersistPR -Threads 100 -OutputDirectory c:\temp\now
 ===========================================
 INVOKE-HUNTPERSISTPR
 ===========================================
 [+][03/18/2022 17:35] Start active testing
 -------------------------------------------
 SETUP: ENABLE POWERSHELL REMOTING
 -------------------------------------------
 [+][03/18/2022 17:35] Confirmed local administrative privileges.
 [+][03/18/2022 17:35] Checking if PS Remoting is enabled...
 [+][03/18/2022 17:35] PS Remoting appears to be enabled.
 [+][03/18/2022 17:35] Local PowerShell Remoting requirements met.
 -------------------------------------------
 DISCOVERY: DOMAIN COMPUTERS - LDAP QUERY
 -------------------------------------------
 [+][03/18/2022 17:35] Attempting to access domain controller...
 [+][03/18/2022 17:35] Successful connection to domain controller: WIN-72A3HMP6OLO.DEMO.LOCAL
 [+][03/18/2022 17:35] Performing LDAP query for computers associated with the DEMO.LOCAL domain
 [+][03/18/2022 17:35] - 3 computers found
 [+][03/18/2022 17:35] Output directory: c:\temp\now\DEMO.LOCAL-031820221735
 -------------------------------------------
 DISCOVERY: DOMAIN COMPUTERS - PING SCANS
 -------------------------------------------
 [+][03/18/2022 17:35] Pinging 3 computers
 [+][03/18/2022 17:35] - 3 computers responded to ping requests.
 -------------------------------------------
 DISCOVERY: DOMAIN COMPUTERS - PORT SCANS
 -------------------------------------------
 [+][03/18/2022 17:35] Checking if TCP Port 5985 (NonSSL) is open on 3 computers
 [+][03/18/2022 17:35] - 3 computers have TCP port 5985 open.
 [+][03/18/2022 17:35] Checking if TCP Port 5986 (SSL) is open on 3 computers
 [+][03/18/2022 17:35] - 0 computers have TCP port 5986 open.
 [+][03/18/2022 17:35] Creating PS Remoting Target List.
 [+][03/18/2022 17:35] - 3 computers will be targeted.
 -------------------------------------------
 COLLECTION: ESTABLISH PS REMOTING SESSIONS
 -------------------------------------------
 [+][03/18/2022 17:35] - Attempting to establish PS Remoting sessions with 3 systems.
 [+][03/18/2022 17:35] - 3 PS Remoting sessions were established.
 -------------------------------------------
 COLLECTION: RUN ALL MODULES
 -------------------------------------------
 [+][03/18/2022 17:35] 11 collection modules will be run against 3 sessions.
 [+][03/18/2022 17:35] (1 of 11) collect-events-1102
 [+][03/18/2022 17:35] (2 of 11) collect-events-4732
 [+][03/18/2022 17:35] (3 of 11) collect-installed-software
 [+][03/18/2022 17:35] (4 of 11) collect-named-pipes
 [+][03/18/2022 17:35] (5 of 11) collect-process
 [+][03/18/2022 17:35] (6 of 11) collect-services
 [+][03/18/2022 17:36] (7 of 11) collect-startup-files-allusers
 [+][03/18/2022 17:36] (8 of 11) collect-startup-registry-run
 [+][03/18/2022 17:36] (9 of 11) collect-tasks
 [+][03/18/2022 17:36] (10 of 11) collect-wmi-providers
 [+][03/18/2022 17:36] (11 of 11) collect-wmi-subscriptions
 -------------------------------------------
 ANALYSIS: RUN ALL MODULES
 -------------------------------------------
 [+][03/18/2022 17:37] 33 analysis modules will be run against 11 data sources.
 [+][03/18/2022 17:37] Data Source (1 of 11): events-1102
 [+][03/18/2022 17:37] - No analysis modules exist for this data source.
 [+][03/18/2022 17:37] Data Source (2 of 11): events-4732
 [+][03/18/2022 17:37] - 4 analysis modules found, loading data source.
 [+][03/18/2022 17:37] - (1 of 4) analyze-events-4732-add-user-by-remotecomputer
 [+][03/18/2022 17:37] - (2 of 4) analyze-events-4732-add-user-by-workgroup
 [+][03/18/2022 17:37] - (3 of 4) analyze-events-4732-add-user-computeraccount
 [+][03/18/2022 17:37] - (4 of 4) analyze-events-4732-add-user
 [+][03/18/2022 17:37] Data Source (3 of 11): installed-software
 [+][03/18/2022 17:37] - 2 analysis modules found, loading data source.
 [+][03/18/2022 17:37] - (1 of 2) analyze-installed-software-mgmt
 [+][03/18/2022 17:37] - (2 of 2) analyze-installed-software-offsec
 [+][03/18/2022 17:37] Data Source (4 of 11): named-pipes
 [+][03/18/2022 17:37] - 1 analysis modules found, loading data source.
 [+][03/18/2022 17:37] - (1 of 1) analyze-named-pipes-known-bad
 [+][03/18/2022 17:37] Data Source (5 of 11): process
 [+][03/18/2022 17:37] - No analysis modules exist for this data source.
 [+][03/18/2022 17:37] Data Source (6 of 11): services
 [+][03/18/2022 17:37] - 7 analysis modules found, loading data source.
 [+][03/18/2022 17:37] - (1 of 7) analyze-services-badpath
 [+][03/18/2022 17:37] - (2 of 7) analyze-services-dotnet
 [+][03/18/2022 17:37] - (3 of 7) analyze-services-lolbas
 [+][03/18/2022 17:37] - (4 of 7) analyze-services-mgmt-software
 [+][03/18/2022 17:37] - (5 of 7) analyze-services-offsec-software
 [+][03/18/2022 17:37] - (6 of 7) analyze-services-outlier-file-owner
 [+][03/18/2022 17:37] - (7 of 7) analyze-services-unsigned
 [+][03/18/2022 17:37] Data Source (7 of 11): startup-files-allusers
 [+][03/18/2022 17:37] - 6 analysis modules found, loading data source.
 [+][03/18/2022 17:37] - (1 of 6) analyze-startup-files-allusers-dotnet
 [+][03/18/2022 17:37] - (2 of 6) analyze-startup-files-allusers-lolbas
 [+][03/18/2022 17:37] - (3 of 6) analyze-startup-files-allusers-mgmt-software
 [+][03/18/2022 17:37] - (4 of 6) analyze-startup-files-allusers-offsec-software
 [+][03/18/2022 17:37] - (5 of 6) analyze-startup-files-allusers-outlier-file-owner
 [+][03/18/2022 17:37] - (6 of 6) analyze-startup-files-allusers-unsigned
 [+][03/18/2022 17:37] Data Source (8 of 11): startup-registry-run
 [+][03/18/2022 17:37] - 7 analysis modules found, loading data source.
 [+][03/18/2022 17:37] - (1 of 7) analyze-startup-registry-run-badpath
 [+][03/18/2022 17:37] - (2 of 7) analyze-startup-registry-run-dotnet
 [+][03/18/2022 17:37] - (3 of 7) analyze-startup-registry-run-lolbas
 [+][03/18/2022 17:37] - (4 of 7) analyze-startup-registry-run-mgmt-software
 [+][03/18/2022 17:37] - (5 of 7) analyze-startup-registry-run-offsec-software
 [+][03/18/2022 17:37] - (6 of 7) analyze-startup-registry-run-outlier-file-owner
 [+][03/18/2022 17:37] - (7 of 7) analyze-startup-registry-run-unsigned
 [+][03/18/2022 17:37] Data Source (9 of 11): tasks
 [+][03/18/2022 17:37] - 6 analysis modules found, loading data source.
 [+][03/18/2022 17:37] - (1 of 6) analyze-tasks-dotnet
 [+][03/18/2022 17:37] - (2 of 6) analyze-tasks-lolbas
 [+][03/18/2022 17:37] - (3 of 6) analyze-tasks-mgmt-software
 [+][03/18/2022 17:37] - (4 of 6) analyze-tasks-offsec-software
 [+][03/18/2022 17:37] - (5 of 6) analyze-tasks-outlier-file-owner
 [+][03/18/2022 17:37] - (6 of 6) analyze-tasks-unsigned
 [+][03/18/2022 17:37] Data Source (10 of 11): wmi-providers
 [+][03/18/2022 17:37] - No analysis modules exist for this data source.
 [+][03/18/2022 17:37] Data Source (11 of 11): wmi-subscriptions
 [+][03/18/2022 17:37] - No analysis modules exist for this data source.
 -------------------------------------------
 REPORTING: RUN ALL MODULES
 -------------------------------------------
 - HTML (pending)
 -------------------------------------------
 SHUTDOWN
 -------------------------------------------
 [+][03/18/2022 17:37]  - Terminating 3 PowerShell Remoting sessions.
 [+][03/18/2022 17:37]  - Stopping active testing
 [+][03/18/2022 17:37]  - Test duration: 00:01:37.2076186
</pre>