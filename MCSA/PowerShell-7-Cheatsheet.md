---
tags: [powershell, ubuntu, cheatsheet, automation, sysadmin]
aliases: [PowerShell Command Reference]
---
# PowerShell 7 — Master Cheatsheet

> [!info] Scope
> PowerShell 7 on Ubuntu, with Windows and optional module commands clearly separated. This is a broad practical reference, not a guaranteed exhaustive inventory of every installed module or executable. Commands vary by version and platform. Run the inventory commands at the end for your exact installation.

> [!warning] Safety
> Review commands that delete files, stop services, change permissions, or modify infrastructure. Use `-WhatIf` where supported. Replace example paths, hosts and IDs with your own.

## Contents
- [[#Command discovery and help]]
- [[#Files and directories]]
- [[#Objects and pipelines]]
- [[#System administration]]
- [[#Networking and security]]
- [[#Data and reporting]]
- [[#Scripting and automation]]
- [[#Modules and development]]
- [[#Linux native administration]]
- [[#Windows administration]]
- [[#Cloud and optional modules]]
- [[#Generate your complete local command inventory]]

## Command discovery and help

| Command | Purpose |
|---|---|
| `Get-Command` | Discover commands |
| `Get-Help` | Read documentation |
| `Get-Member` | Inspect object members |
| `Get-Verb` | List approved verbs |
| `Get-Alias` | List aliases |
| `New-Alias` | Create alias |
| `Set-Alias` | Set alias |
| `Remove-Alias` | Remove alias |
| `Export-Alias` | Export aliases |
| `Import-Alias` | Import aliases |
| `Update-Help` | Download help |
| `Save-Help` | Save help offline |
| `Show-Command` | Graphical command help (Windows GUI) |

```powershell
Get-Command -Noun Process
Get-Help Get-Process -Examples
Get-Member -InputObject (Get-Date)
Get-Verb
Get-Alias
New-Alias ll Get-ChildItem
Set-Alias ll Get-ChildItem
Remove-Alias ll
Export-Alias ./aliases.csv
Import-Alias ./aliases.csv
Update-Help -ErrorAction Continue
Save-Help -DestinationPath /tmp
Show-Command Get-Process
```

## Files and directories

| Command | Purpose |
|---|---|
| `Get-Location` | Current directory |
| `Set-Location` | Change directory |
| `Push-Location` | Save location and change |
| `Pop-Location` | Restore location |
| `Get-ChildItem` | List files |
| `Get-Item` | Inspect item |
| `New-Item` | Create item |
| `Copy-Item` | Copy |
| `Move-Item` | Move |
| `Rename-Item` | Rename |
| `Remove-Item` | Delete |
| `Test-Path` | Check existence |
| `Resolve-Path` | Resolve path |
| `Join-Path` | Combine paths |
| `Split-Path` | Extract parent or leaf |
| `Convert-Path` | Convert provider path |
| `Get-Content` | Read file |
| `Set-Content` | Replace content |
| `Add-Content` | Append content |
| `Clear-Content` | Empty file |
| `Get-ItemProperty` | Read properties |
| `Get-ItemPropertyValue` | Read property |
| `Set-ItemProperty` | Set supported property |
| `Get-FileHash` | Compute hash |
| `New-TemporaryFile` | Create temporary file |
| `Compress-Archive` | Create ZIP |
| `Expand-Archive` | Extract ZIP |
| `Get-PSDrive` | List drives |
| `New-PSDrive` | Create provider drive |
| `Remove-PSDrive` | Remove provider drive |
| `Get-PSProvider` | List providers |

```powershell
Get-Location
Set-Location /tmp
Push-Location /tmp
Pop-Location
Get-ChildItem -Path . -Force
Get-Item ./file.txt
New-Item ./demo -ItemType Directory
Copy-Item ./file.txt ./copy.txt
Move-Item ./file.txt ./demo/
Rename-Item ./copy.txt renamed.txt
Remove-Item ./demo -Recurse -WhatIf
Test-Path ./file.txt
Resolve-Path .
Join-Path /tmp demo
Split-Path /tmp/demo -Leaf
Convert-Path .
Get-Content ./file.txt -Tail 10
Set-Content ./file.txt -Value 'hello'
Add-Content ./file.txt -Value 'world'
Clear-Content ./file.txt -WhatIf
Get-ItemProperty ./file.txt
Get-ItemPropertyValue ./file.txt -Name Length
Set-ItemProperty ./file.txt -Name LastWriteTime -Value (Get-Date)
Get-FileHash ./file.txt -Algorithm SHA256
New-TemporaryFile
Compress-Archive -Path ./demo -DestinationPath ./demo.zip
Expand-Archive ./demo.zip -DestinationPath ./extracted
Get-PSDrive
New-PSDrive -Name Temp -PSProvider FileSystem -Root /tmp
Remove-PSDrive Temp
Get-PSProvider
```

## Objects and pipelines

| Command | Purpose |
|---|---|
| `Where-Object` | Filter objects |
| `Select-Object` | Select properties |
| `Sort-Object` | Sort objects |
| `Group-Object` | Group objects |
| `Measure-Object` | Count or calculate |
| `ForEach-Object` | Process each object |
| `Compare-Object` | Compare collections |
| `Tee-Object` | Duplicate output |
| `Select-String` | Search text |
| `Get-Unique` | Remove adjacent duplicates |
| `Format-Table` | Format table |
| `Format-List` | Format list |
| `Format-Wide` | Format one property |
| `Format-Custom` | Custom formatting |
| `Out-String` | Convert formatted output to text |
| `Out-File` | Write formatted output |
| `Out-Null` | Discard output |
| `Out-Host` | Display output |
| `Write-Output` | Emit pipeline objects |
| `Add-Member` | Add object member |

```powershell
Get-Process | Where-Object CPU -gt 10
Select-Object -InputObject (Get-Date) -Property Year, Month
Get-Process | Sort-Object CPU -Descending
Get-Process | Group-Object ProcessName
1,2,3 | Measure-Object -Sum -Average
1,2,3 | ForEach-Object { $_ * 2 }
Compare-Object -ReferenceObject (1,2) -DifferenceObject (2,3)
Get-Date | Tee-Object -FilePath ./date.txt
Select-String -Path ./file.txt -Pattern error
1,1,2 | Get-Unique
Get-Process | Format-Table Name, Id
Get-Date | Format-List *
Get-Process | Format-Wide Name
Get-Date | Format-Custom
Get-Date | Out-String
Get-Date | Out-File ./date.txt
Get-Date | Out-Null
Get-Date | Out-Host
Write-Output 'hello'
Add-Member -InputObject ([pscustomobject]@{}) -NotePropertyName Name -NotePropertyValue Demo
```

## System administration

| Command | Purpose |
|---|---|
| `Get-Process` | List processes |
| `Start-Process` | Launch program |
| `Stop-Process` | Stop process |
| `Wait-Process` | Wait for process |
| `Get-Date` | Current date |
| `New-TimeSpan` | Calculate interval |
| `Get-Culture` | Current culture |
| `Get-UICulture` | UI culture |
| `Get-Host` | Host information |
| `Get-History` | Command history |
| `Invoke-History` | Repeat history entry |
| `Clear-History` | Clear session history |
| `Add-History` | Import history objects |
| `Get-Variable` | List variables |
| `New-Variable` | Create variable |
| `Set-Variable` | Change variable |
| `Clear-Variable` | Clear value |
| `Remove-Variable` | Remove variable |
| `Get-Event` | List queued events |
| `Register-EngineEvent` | Subscribe to engine event |
| `Register-ObjectEvent` | Subscribe to object event |
| `New-Event` | Create event |
| `Wait-Event` | Wait for event |
| `Remove-Event` | Remove queued event |
| `Get-EventSubscriber` | List subscriptions |
| `Unregister-Event` | Remove subscription |

```powershell
Get-Process
Start-Process /usr/bin/sleep -ArgumentList 10
Stop-Process -Id 1234 -WhatIf
Wait-Process -Id 1234
Get-Date -Format yyyy-MM-dd
New-TimeSpan -Hours 2
Get-Culture
Get-UICulture
Get-Host
Get-History
Invoke-History 1
Clear-History
Import-Clixml ./history.xml | Add-History
Get-Variable
New-Variable -Name Demo -Value 10
Set-Variable -Name Demo -Value 20
Clear-Variable Demo
Remove-Variable Demo
Get-Event
Register-EngineEvent -SourceIdentifier PowerShell.Exiting -Action { }
See Get-Help Register-ObjectEvent -Examples
New-Event -SourceIdentifier Demo
Wait-Event -SourceIdentifier Demo -Timeout 5
Remove-Event -SourceIdentifier Demo
Get-EventSubscriber
Unregister-Event -SourceIdentifier Demo
```

## Networking and security

| Command | Purpose |
|---|---|
| `Invoke-WebRequest` | HTTP request |
| `Invoke-RestMethod` | REST API request |
| `Get-Credential` | Prompt for credentials |
| `Read-Host` | Read input securely |
| `ConvertTo-SecureString` | Create secure string |
| `ConvertFrom-SecureString` | Convert secure string |
| `Get-Random` | Random number |
| `Get-SecureRandom` | Cryptographically secure random (7.4+) |
| `Get-PSSession` | List remote sessions |
| `New-PSSession` | Create SSH session |
| `Enter-PSSession` | Interactive SSH remoting |
| `Exit-PSSession` | Exit remote session |
| `Invoke-Command` | Execute remote command |
| `Remove-PSSession` | Close remote session |
| `New-PSSessionOption` | Configure session options |
| `Get-FileHash` | Verify file integrity |

```powershell
Invoke-WebRequest https://example.com
Invoke-RestMethod https://api.github.com
Get-Credential
Read-Host -Prompt Password -AsSecureString
Read-Host -AsSecureString (preferred for input)
See Get-Help ConvertFrom-SecureString -Examples
Get-Random -Minimum 1 -Maximum 100
Get-SecureRandom -Maximum 100
Get-PSSession
New-PSSession -HostName server -UserName admin
Enter-PSSession -HostName server -UserName admin
Exit-PSSession
Invoke-Command -HostName server -UserName admin -ScriptBlock { hostname }
Get-PSSession | Remove-PSSession
New-PSSessionOption
Get-FileHash ./file.txt
```

## Data and reporting

| Command | Purpose |
|---|---|
| `Import-Csv` | Read CSV |
| `Export-Csv` | Write CSV |
| `ConvertFrom-Csv` | Parse CSV text |
| `ConvertTo-Csv` | Create CSV text |
| `ConvertFrom-Json` | Parse JSON |
| `ConvertTo-Json` | Create JSON |
| `Import-Clixml` | Read serialized objects |
| `Export-Clixml` | Serialize objects |
| `ConvertTo-Xml` | Convert objects to XML |
| `Select-Xml` | Query XML |
| `ConvertTo-Html` | Create HTML report |
| `ConvertFrom-StringData` | Parse key-value text |
| `ConvertFrom-Markdown` | Parse Markdown |
| `Show-Markdown` | Render Markdown in terminal |
| `Get-MarkdownOption` | Show Markdown settings |
| `Set-MarkdownOption` | Configure Markdown rendering |
| `Format-Hex` | Inspect bytes |
| `Join-String` | Join pipeline strings (7+) |
| `ConvertTo-Yaml` | YAML conversion (optional powershell-yaml module) |

```powershell
Import-Csv ./data.csv
Get-Process | Export-Csv ./processes.csv -NoTypeInformation
'Name,Age','Ali,25' | ConvertFrom-Csv
Get-Date | ConvertTo-Csv
Get-Content ./data.json -Raw | ConvertFrom-Json
Get-Process | Select-Object Name,Id | ConvertTo-Json
Import-Clixml ./data.xml
Get-Date | Export-Clixml ./data.xml
Get-Date | ConvertTo-Xml
Select-Xml -Path ./data.xml -XPath '//item'
Get-Process | ConvertTo-Html | Out-File ./report.html
ConvertFrom-StringData "Name=Demo"
ConvertFrom-Markdown -Path ./README.md
Show-Markdown ./README.md
Get-MarkdownOption
Set-MarkdownOption -Theme Dark
Format-Hex -Path ./file.txt
'a','b' | Join-String -Separator ','
See module documentation
```

## Scripting and automation

| Command | Purpose |
|---|---|
| `Start-Job` | Start background job |
| `Get-Job` | List jobs |
| `Receive-Job` | Retrieve results |
| `Wait-Job` | Wait for job |
| `Stop-Job` | Stop job |
| `Remove-Job` | Remove job |
| `Start-ThreadJob` | Start thread job |
| `Start-Sleep` | Delay |
| `Measure-Command` | Measure runtime |
| `Invoke-Expression` | Evaluate code string (never untrusted input) |
| `Write-Host` | Display message |
| `Write-Error` | Emit error |
| `Write-Warning` | Emit warning |
| `Write-Verbose` | Verbose message |
| `Write-Debug` | Debug message |
| `Write-Information` | Information stream |
| `Write-Progress` | Progress display |
| `Get-Error` | Detailed recent error |
| `Set-StrictMode` | Enable strict scripting |
| `Start-Transcript` | Record terminal session |
| `Stop-Transcript` | Stop recording |
| `Clear-Host` | Clear screen |
| `New-Object` | Instantiate object |
| `Get-TraceSource` | List trace sources |
| `Trace-Command` | Trace execution |
| `Set-PSBreakpoint` | Set breakpoint |
| `Get-PSBreakpoint` | List breakpoints |
| `Disable-PSBreakpoint` | Disable breakpoint |
| `Enable-PSBreakpoint` | Enable breakpoint |
| `Remove-PSBreakpoint` | Remove breakpoint |
| `Get-PSCallStack` | Inspect call stack |
| `Debug-Job` | Debug job |

```powershell
Start-Job -ScriptBlock { Get-Date }
Get-Job
Receive-Job -Id 1 -Keep
Wait-Job -Id 1
Stop-Job -Id 1
Remove-Job -Id 1
Start-ThreadJob -ScriptBlock { Get-Date }
Start-Sleep -Seconds 2
Measure-Command { Get-ChildItem }
Invoke-Expression 'Get-Date'
Write-Host 'hello'
Write-Error 'example error'
Write-Warning 'example warning'
Write-Verbose 'details' -Verbose
Write-Debug 'details' -Debug
Write-Information 'details' -InformationAction Continue
Write-Progress -Activity Demo -PercentComplete 50
Get-Error
Set-StrictMode -Version Latest
Start-Transcript -Path ./session.log
Stop-Transcript
Clear-Host
New-Object System.Text.StringBuilder
Get-TraceSource
Trace-Command -Name ParameterBinding -Expression { Get-Date } -PSHost
Set-PSBreakpoint -Script ./script.ps1 -Line 3
Get-PSBreakpoint
Disable-PSBreakpoint -Id 1
Enable-PSBreakpoint -Id 1
Remove-PSBreakpoint -Id 1
Get-PSCallStack
Debug-Job -Id 1
```

## Modules and development

| Command | Purpose |
|---|---|
| `Get-Module` | List modules |
| `Import-Module` | Load module |
| `Remove-Module` | Unload module |
| `New-Module` | Create dynamic module |
| `New-ModuleManifest` | Create manifest |
| `Test-ModuleManifest` | Validate manifest |
| `Export-ModuleMember` | Export module functions |
| `Import-PowerShellDataFile` | Read data file |
| `Find-Module` | Search gallery (PowerShellGet) |
| `Install-Module` | Install module (PowerShellGet) |
| `Update-Module` | Update module (PowerShellGet) |
| `Uninstall-Module` | Uninstall module (PowerShellGet) |
| `Get-InstalledModule` | List installed modules (PowerShellGet) |
| `Get-PSRepository` | List repositories (PowerShellGet) |
| `Find-PSResource` | Search gallery (PSResourceGet) |
| `Install-PSResource` | Install resource (PSResourceGet) |
| `Get-InstalledPSResource` | List resources (PSResourceGet) |
| `Update-PSResource` | Update resource (PSResourceGet) |
| `Uninstall-PSResource` | Remove resource (PSResourceGet) |
| `Get-PSResourceRepository` | List repositories (PSResourceGet) |
| `Add-Type` | Load .NET type |
| `Get-FormatData` | Inspect formatting data |
| `Update-FormatData` | Load formatting definitions |
| `Update-TypeData` | Extend object types |
| `Get-TypeData` | Inspect type extensions |
| `Remove-TypeData` | Remove type extensions |
| `Register-ArgumentCompleter` | Register tab completion |
| `Get-PSReadLineOption` | Read terminal editing options (PSReadLine) |
| `Set-PSReadLineOption` | Set terminal editing options (PSReadLine) |
| `Get-PSReadLineKeyHandler` | List key bindings (PSReadLine) |
| `Set-PSReadLineKeyHandler` | Set key binding (PSReadLine) |

```powershell
Get-Module -ListAvailable
Import-Module Microsoft.PowerShell.Utility
Remove-Module Microsoft.PowerShell.Utility
New-Module -ScriptBlock { function Get-Demo { 'demo' } }
New-ModuleManifest -Path ./Demo.psd1
Test-ModuleManifest ./Demo.psd1
Export-ModuleMember -Function Get-Demo
Import-PowerShellDataFile ./Demo.psd1
Find-Module Pester
Install-Module Pester -Scope CurrentUser
Update-Module Pester
Uninstall-Module Pester
Get-InstalledModule
Get-PSRepository
Find-PSResource Pester
Install-PSResource Pester -Scope CurrentUser
Get-InstalledPSResource
Update-PSResource Pester
Uninstall-PSResource Pester
Get-PSResourceRepository
Add-Type -AssemblyName System.Net.Http
Get-FormatData
Update-FormatData -PrependPath ./Demo.format.ps1xml
Update-TypeData -TypeName System.String -MemberType ScriptProperty -MemberName DemoLength -Value { $this.Length }
Get-TypeData
Remove-TypeData -TypeName Demo.Type
See Get-Help Register-ArgumentCompleter -Examples
Get-PSReadLineOption
Set-PSReadLineOption -EditMode Emacs
Get-PSReadLineKeyHandler
Set-PSReadLineKeyHandler -Chord Ctrl+d -Function DeleteChar
```

## Linux native administration

These are Ubuntu executables, not PowerShell cmdlets. Run them directly inside `pwsh`.

| Category | Commands |
|---|---|
| Files | `ls`, `find`, `stat`, `file`, `du`, `df`, `tree`, `ln`, `rsync`, `tar`, `gzip` |
| Text | `grep`, `sed`, `awk`, `cut`, `sort`, `uniq`, `wc`, `head`, `tail`, `less`, `diff` |
| Processes | `ps`, `top`, `htop`, `pgrep`, `kill`, `nice`, `renice`, `free`, `uptime`, `vmstat` |
| Services | `systemctl`, `journalctl`, `service` |
| Packages | `apt`, `apt-cache`, `dpkg`, `snap` |
| Storage | `lsblk`, `blkid`, `findmnt`, `mount`, `umount`, `fdisk`, `parted`, `lvs`, `vgs`, `pvs` |
| Network | `ip`, `ss`, `ping`, `traceroute`, `dig`, `host`, `curl`, `wget`, `nmcli`, `resolvectl` |
| Remote | `ssh`, `scp`, `sftp`, `rsync` |
| Users | `id`, `who`, `whoami`, `groups`, `getent`, `passwd`, `useradd`, `usermod`, `groupadd` |
| Permissions | `chmod`, `chown`, `chgrp`, `getfacl`, `setfacl`, `sudo` |
| Security | `ufw`, `nft`, `openssl`, `gpg`, `sha256sum`, `auditctl`, `ausearch`, `lynis`, `nmap`, `tcpdump` |
| Hardware | `lscpu`, `lspci`, `lsusb`, `uname`, `hostnamectl`, `dmesg` |
| Scheduling | `crontab`, `at`, `systemctl list-timers` |
| Databases | `sqlite3`, `psql`, `mysql`, `pg_dump`, `mysqldump` |
| Containers | `docker`, `podman`, `kubectl`, `helm` |
| Virtualization | `virsh`, `virt-install`, `VBoxManage` |
| DevOps | `git`, `terraform`, `ansible`, `ansible-playbook`, `make`, `gh` |

```powershell
& /usr/bin/ls -lah
systemctl list-units --type=service
journalctl -p err -n 50
ip addr
ss -tuln
apt list --installed
lsblk
sudo -l
crontab -l
git status
docker ps
kubectl get pods
```

Some executables require separate installation. Only inspect or scan systems you are authorized to administer. PowerShell aliases may shadow native commands; use an absolute path or `Get-Command name -All` to resolve conflicts.

## Windows administration

> [!note] Platform-specific
> These commands require Windows or appropriate Windows modules. They are not native Ubuntu administration commands.

| Category | Commands |
|---|---|
| Services | `Get-Service`, `Start-Service`, `Stop-Service`, `Restart-Service`, `Set-Service`, `New-Service`, `Remove-Service`, `Suspend-Service`, `Resume-Service` |
| Events | `Get-WinEvent`, `New-WinEvent` |
| Security | `Get-Acl`, `Set-Acl`, `Get-AuthenticodeSignature`, `Set-AuthenticodeSignature`, `Get-ExecutionPolicy`, `Set-ExecutionPolicy` |
| CIM | `Get-CimInstance`, `New-CimInstance`, `Set-CimInstance`, `Remove-CimInstance`, `Invoke-CimMethod`, `Get-CimClass`, `New-CimSession`, `Remove-CimSession` |
| Networking | `Get-NetIPAddress`, `Get-NetAdapter`, `Get-NetRoute`, `Get-NetTCPConnection`, `Test-NetConnection`, `Resolve-DnsName` |
| Firewall | `Get-NetFirewallRule`, `New-NetFirewallRule`, `Set-NetFirewallRule`, `Remove-NetFirewallRule` |
| Storage | `Get-Disk`, `Get-Partition`, `Get-Volume`, `Get-PhysicalDisk` |
| Accounts | `Get-LocalUser`, `New-LocalUser`, `Set-LocalUser`, `Get-LocalGroup`, `Add-LocalGroupMember` |
| Scheduled tasks | `Get-ScheduledTask`, `Register-ScheduledTask`, `Start-ScheduledTask`, `Stop-ScheduledTask`, `Unregister-ScheduledTask` |
| Active Directory | `Get-ADUser`, `Get-ADComputer`, `Get-ADGroup`, `New-ADUser`, `Set-ADUser`, `Add-ADGroupMember` |
| System | `Get-ComputerInfo`, `Restart-Computer`, `Stop-Computer`, `Get-HotFix`, `Get-Counter` |

## Cloud and optional modules

Install only the modules you need. Check each module's platform support and authentication requirements.

| Use case | Module | Commands |
|---|---|---|
| Azure | Az | `Connect-AzAccount`, `Get-AzSubscription`, `Set-AzContext`, `Get-AzResource`, `Get-AzVM`, `Start-AzVM`, `Stop-AzVM`, `Get-AzStorageAccount`, `Get-AzResourceGroup` |
| AWS | AWS.Tools.* | `Get-EC2Instance`, `Start-EC2Instance`, `Stop-EC2Instance`, `Get-S3Bucket`, `Get-S3Object`, `Get-IAMUser` |
| Microsoft 365 | Microsoft.Graph | `Connect-MgGraph`, `Get-MgUser`, `Get-MgGroup`, `Get-MgDevice`, `Get-MgSubscribedSku` |
| Exchange | ExchangeOnlineManagement | `Connect-ExchangeOnline`, `Get-EXOMailbox`, `Get-Mailbox`, `Get-DistributionGroup`, `Disconnect-ExchangeOnline` |
| SQL Server | SqlServer | `Invoke-Sqlcmd`, `Get-SqlDatabase`, `Backup-SqlDatabase`, `Restore-SqlDatabase` |
| Excel reporting | ImportExcel | `Import-Excel`, `Export-Excel` |
| Testing | Pester | `Invoke-Pester`, `Describe`, `Context`, `It`, `Should`, `Mock`, `BeforeAll`, `AfterAll` |
| Static analysis | PSScriptAnalyzer | `Invoke-ScriptAnalyzer`, `Get-ScriptAnalyzerRule`, `Invoke-Formatter` |
| Secrets | Microsoft.PowerShell.SecretManagement | `Register-SecretVault`, `Get-SecretVault`, `Set-Secret`, `Get-Secret`, `Get-SecretInfo`, `Remove-Secret` |
| VMware | VMware.PowerCLI | `Connect-VIServer`, `Get-VM`, `Get-VMHost`, `Get-Datastore`, `Start-VM`, `Stop-VM` |

## Scripting language quick reference

```powershell
$name = 'Ubuntu'
$numbers = @(1,2,3)
$map = @{ Name = 'Ubuntu'; Version = 24 }
$obj = [pscustomobject]$map
if ($numbers.Count -gt 0) { 'Not empty' } else { 'Empty' }
foreach ($n in $numbers) { $n * 2 }
for ($i=0; $i -lt 3; $i++) { $i }
while ($false) { 'loop' }
switch ($name) { 'Ubuntu' { 'Linux' } default { 'Other' } }
try { Get-Item ./missing -ErrorAction Stop } catch { $_.Exception.Message } finally { 'Done' }
function Get-Square { param([int]$Number) $Number * $Number }
Get-Square 5
$numbers | ForEach-Object -Parallel { $_ * 2 } -ThrottleLimit 2
$env:PATH
$PSVersionTable
$IsLinux
$HOME
$PWD
```

| Operators | Purpose |
|---|---|
| `-eq`, `-ne`, `-gt`, `-ge`, `-lt`, `-le` | Comparison |
| `-like`, `-notlike`, `-match`, `-notmatch` | Wildcard and regex matching |
| `-contains`, `-in`, `-notcontains`, `-notin` | Membership |
| `-and`, `-or`, `-not`, `-xor` | Logic |
| `-replace`, `-split`, `-join` | Strings |
| `-is`, `-isnot`, `-as` | Types |
| `??`, `??=` | Null coalescing |
| `&`, `.`, `|` | Invocation, dot sourcing, pipeline |
| `>`, `>>`, `2>`, `2>&1` | Redirection |

## Generate your complete local command inventory

Run this on Ubuntu to create a second Obsidian note containing the commands discoverable in your actual installation, grouped by type and module. Run again after installing modules.

```powershell
$commands = Get-Command -CommandType All -All
$lines = @('# Local PowerShell Command Inventory', '')
$lines += "Generated: $(Get-Date -Format s)"
$lines += "PowerShell: $($PSVersionTable.PSVersion)"
foreach ($group in ($commands | Group-Object CommandType | Sort-Object Name)) {
    $lines += '', "## $($group.Name)", ''
    foreach ($module in ($group.Group | Group-Object Source | Sort-Object Name)) {
        $source = if ($module.Name) { $module.Name } else { 'No source' }
        $lines += "### $source", ''
        foreach ($cmd in ($module.Group | Sort-Object Name)) {
            $lines += ('- `{0}`' -f $cmd.Name)
        }
        $lines += ''
    }
}
$lines | Set-Content -Path ./PowerShell-Local-Inventory.md -Encoding utf8
```

### Discover and learn any command

```powershell
Get-Command -Noun Process
Get-Command -Verb Get
Get-Command -ParameterName Path
Get-Command -CommandType Application
Get-Command Get-Process -Syntax
Get-Help Get-Process -Full
Get-Help Get-Process -Examples
Get-Process | Get-Member
Get-Module -ListAvailable
Get-Help about_Operators
Get-Help about_CommonParameters
```

## References

- [PowerShell documentation](https://learn.microsoft.com/powershell/)
- [PowerShell Gallery](https://www.powershellgallery.com/)
- [Ubuntu manpages](https://manpages.ubuntu.com/)
