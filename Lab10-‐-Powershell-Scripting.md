# Lab10 - Powershell Scripting

### Creating Scripts
Filename: `filename.ps1`

Simple Script: 
`$servers = cat .\servers.txt; foreach($server in $servers) { echo $server }`

In the example above, `cat` is an alias to `Get-Content`, and `echo` is an alias of `Write-Host`.

##### Parameters

Parameters in a script can be gotten using this line:
`param([type] $name)`, e.g. `param([string] $filename)` or `param([string] $filename, [string] $type)`

### Executing Scripts
In order to execute scripts, you need to tell your machine that it is safe to do so.

The command `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned` will allow for scripts to be run by the current user.

### Remote Powershell
You can run powershell on other computers, and even enter a powershell prompt like ssh.

###### SSH-like command line:

`Enter-PSSession -ComputerName [ComputerName]`
(And exit like ssh with `exit`)

###### Or you can run commands on a "remote" computer:

`Invoke-Command -ComputerName [ComputerName] -ScriptBlock { [command] }`

### Remote Powershell through firewall
On some machines, the firewall will block the connection.

You have to enable (or create) the windows firewall rules to let the connection through.

![enable-winrm-4](https://github.com/benjamin-weatherill/SYS255/assets/36055231/299da9b2-d317-4349-8837-f587392c7759)

Enter the Run menu `Win+R`, and enter `wf.msc`.

Look for the rule `Windows Remote Management (HTTP-In)`. If you cant find it, create a new rule:

Rule Type: `Predefined: Windows Remote Management`

![enable-winrm-1](https://github.com/benjamin-weatherill/SYS255/assets/36055231/90317900-fc9f-4a64-9c2b-741fe6de9ac8)

Predefined Rules: Check both the Public and Domain options

![enable-winrm-2](https://github.com/benjamin-weatherill/SYS255/assets/36055231/5ccf856f-cb13-46f8-85a6-c3645238b577)

Action: `Allow the connection`

![enable-winrm-3](https://github.com/benjamin-weatherill/SYS255/assets/36055231/cc30328b-3292-46af-b1ce-6ba04ffae621)

If you can now find the rules shown above, you have done it successfully.

###### Final Step
Run the command `Enable-PSRemoting -Force` on the machine you are trying to connect to. The service is likely not enabled yet and need to be enabled with this command.

### Powershell AD Commands
###### Get a list of computers in the domain:
`Get-ADComputer -Filter * | Select-Object Name`

###### Create new domain user:
`New-ADUser -Name "[name]"`

###### Create new domain group:
`New-ADGroup -Name "[name]" -GroupCategory [category] -GroupScope [scope]`

Categories:
- Distribution or 0
- Security or 1

Scope:
- DomainLocal or 0
- Global or 1
- Universal or 2

###### Add domain user to domain group:
`Add-ADGroupMember -Identity [group] -Members [user]`

###### Display domain group
`Get-ADGroupMember -Identity [group]`

### END