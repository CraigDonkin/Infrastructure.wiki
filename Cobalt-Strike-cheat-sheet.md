# Command execution

execute via cmd.exe

`shell <command>`

execute a command without cmd.exe

`run <command>`

Execute a command via powershell

```
powershell-import <script>
powershell <powershell command> 
```

Execute a local .NET executable as a post exploitation job. 

`execute-assembly <path to executable> <command line arguments>`


# Token impersonation

`steal_token <pid>`

When finished:

`rev2self`

## Token store

Tokens cannot be transferred between beacons.

```
token-store steal <pid>
token-store show
token-store use <token id>
token-store remove <token id>
token-store remove-all
```
When finished:

`rev2self`


