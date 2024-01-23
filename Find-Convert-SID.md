# Powershell

```
powershell convertFrom-sid <sid> 
```
```
$sid = '<sid>'
Get-ADObject -IncludeDeletedObjects -Filter "objectSid -eq '$sid'" | Select-Object name, objectClass
```

# WMIC

```
wmic useraccount where sid='<sid>' get name
wmic group where sid='<sid>' get name
```

# NetExec

```
nxc ldap <target> -u <user> -p <password> -k --get-sid
```
