* If LDAP signing and Channel binding are enabled it is not possible. 
* Can be exploited to local privilege escalate to system.

# High level attack path

* You need to control a computer object. So for example adding a new computer object to the domain. 
* Coerce the local machine account into authentication
* Relay the Kerberos to LDAP. 
* Perform RBCD attack, to get the TGT and then do S4U to get a service ticket.
* Use the service ticket to authenticate to the local service control manager and create a new service that elevates privileges to SYSTEM.

# Links
* https://googleprojectzero.blogspot.com/2021/10/using-kerberos-for-authentication-relay.html
* https://github.com/Dec0ne/KrbRelayUp
* https://github.com/cube0x0/KrbRelay
* https://gist.github.com/tothi/bf6c59d6de5d0c9710f23dae5750c4b9

# Automated attack - KrbRelayUp

https://github.com/Dec0ne/KrbRelayUp

```
KrbRelayUp.exe relay -Domain <domain> -CreateNewComputerAccount -ComputerName <computername> -ComputerPassword <password>
```

# Manual attack 

