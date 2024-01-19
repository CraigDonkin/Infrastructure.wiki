* RBCD allows delegation on the target rather then the source.

`ms-DS-AllowedToActOnBehalfOfOtherIdentity`

* To modify this attribute you need a privilege on the computer object
    * WriteProperty
    * GenericAll
    * GenericWrite
    * WriteDacl

* A user might be able to create a new computer object in Active Directory and then set a SPN.
    * If they can't create a new computer, but are local admin to a machine, then this can be used.
* The write privileges the user has on the new computer can be used to configure RBCD to allow the SPN to impersonate any user against the victim computer. 
* A full S4U attack is conducted from the SPN to the new computer object for a user that has privileged access to the new computer object. Such as a DA. 
* Then perform a PTT and impersonate the user. 


# Enumerating domain computers and their ACL

* With PowerView:

```
powershell Get-DomainComputer | Get-DomainObjectAcl -ResolveGUIDs | ? { $_.ActiveDirectoryRights -match "WriteProperty|GenericWrite|GenericAll|WriteDacl" -and $_.SecurityIdentifier -match "S-1-5-21-569305411-121244042-2357301523-[\d]{4,10}" }
```

# Enumerating if you can add computers to domain

```
powershell Get-DomainObject -Identity "DC=dev,DC=cyberbotic,DC=io" -Properties ms-DS-MachineAccountQuota
```


