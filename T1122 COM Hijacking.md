# T1122: COM Hijacking

- COM allows software components to interact 
- Handled by the registry
  - Query to the registry according to a GUID
  - Each GUID references a file implementing the classes interfaces
- HKCU
  - User-based COM objects
  - HKCU\Software\Classes
- HKLM
  - Entire machine COM objects 
  - HKLM\Software\Classes
- COM Security policy restricts access of high integrity processes to HKLM to avoid UAC bypass
- Phantom COM
  - COM object references that don't have an implementation on disk

## Technique

- Use ProcMon to identify phantom COM objects

  - Look for RegOpenKey failures
    - Look for ones that are not in HKCU

- Plant malicious dll in each missing key

- Use ProcMon to monitor the load image event to see if malicious DLL is being loaded

  

## Hijacking Event Viewer

- HKEY_LOCAL_MACHINE\SOFTWARE\Classes\mscfile\shell\open\command 
  - Change the default to point to malicious binary
- Opening apps such as event viewer , whcih open MMC will cause the malicious binary to load
  - EventViewer has Auto elevate inclouded in manifest
- Requires Administrator Privs to modify the key



### Resources

<https://enigma0x3.net/2016/08/15/fileless-uac-bypass-using-eventvwr-exe-and-registry-hijacking/>

<https://github.com/enigma0x3/Misc-PowerShell-Stuff/blob/master/Invoke-EventVwrBypass.ps1> 

<https://www.cyberbit.com/blog/endpoint-security/com-hijacking-windows-overlooked-security-vulnerability/>