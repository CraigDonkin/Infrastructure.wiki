`Trust this computer for delegation to specified services only`

* Delegation allows a user or computer to impersonate another account, so they can access resources.
* You can restrict what services the user or computer can impersonate. This is constrained delegation. If you don't use this option then it is unconstrained delegation.
* For example, a server (A) could be trusted to delegate for the CIFS service on another server (B) . So server A could impersonate any user to the cifs service on Server B.
* Server A does not cache TGTs of users, but it can request a TGS for another user with its own TGT. 
* It is not possible to impersonate users who are marked as `Account is sensitive and cannot be delegated` in AD. 
* From a red team perspective, if you compromise a machine with constrained delegation, you can impersonate any user to the service that is being delegated.

# Enumerate computers permitted for constrained delegation

* Powerview:

```
Get-DomainUser -TrustedToAuth
Get-DomainComputer -TrustedToAuth
```

* ADSearch

```
ADSearch.exe --search "(&(objectCategory=computer)(msds-allowedtodelegateto=*))" --attributes cn,dnshostname,samaccountname,msds-allowedtodelegateto --json
```
