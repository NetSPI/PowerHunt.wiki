## Setup 
1. Download the full project with subdirectories to the system. <br><br>
<a href="https://github.com/NetSPI/PowerHunt/archive/refs/heads/main.zip">PowerHunt Download</a><br><br>
2. Disable PowerShell execution policy if required.
<pre>Set-ExecutionPolicy Bypass -Scope Process</pre>
3. Import the PowerHunt.psm1 script.
<pre>Import-Module PowerHunt.psm1</pre>
4. Run the command with the desired parameters. <a href="https://github.com/NetSPI/PowerHunt/wiki/Commands-Examples">Command examples</a>

## Requirements
* Domain user credentials
* Administrative privileges on the collection targets and local system
* PowerShell Remoting must be enabled and accessible on the target systems

