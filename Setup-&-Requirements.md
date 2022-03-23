## Setup 
1. Download PowerHunt, unzip it, and navigate to its directory. <br><br>
<a href="https://github.com/NetSPI/PowerHunt/archive/refs/heads/main.zip">Download PowerHunt</a><br><br>
2. Disable the PowerShell execution policy if required.
<pre>Set-ExecutionPolicy Bypass -Scope Process</pre>
3. Import the PowerHunt.psm1 module.
<pre>Import-Module PowerHunt.psm1</pre>
4. Run the command with the desired parameters. <br><br> <a href="https://github.com/NetSPI/PowerHunt/wiki/Commands-Examples">Command examples</a>

## Requirements
* Domain user credentials
* Administrative privileges on the collection targets and local system
* PowerShell Remoting must be enabled and accessible on the target systems

