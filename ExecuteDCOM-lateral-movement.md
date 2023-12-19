https://github.com/BloodHoundAD/BloodHound/blob/master/docs/data-analysis/edges.rst#executedcom

`dcomexec.py -object <ShellWindows/MMC20/ShellBrowserWindow> <domain>/<username>@<target>`


```
$ComputerName = '<computer name>'
$clsid = '<CLSID>
$Type = [Type]::GetTypeFromCLSID($clsid, $ComputerName)
$ComObject = [Activator]::CreateInstance($Type)
```