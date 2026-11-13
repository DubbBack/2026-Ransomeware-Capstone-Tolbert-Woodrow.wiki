# These connection types allow us to remotely access and operate the Windows VM
## WinRM
This is the Quietest Method; it allows you to run commands against the target system without leaving much of a trail.  
The benefits of it are no files dropped, no service created. Nothing hits disk.
```
evil-winrm -i 172.16.1.102 -u CEO -p CEOPass123!
```
To exit the console just type ```exit```  
## FreeRDP
This allows you to open a full instance of the VM remotely  
Con: This action is very "loud"; it forces the user of the physical system to be logged off.  
Pro: gives you full access to the local system, allows you to do everything but press the power button  
```
xfreerdp3 /u:CEO /p:'CEOPass123!' /v:172.16.1.102 /cert:ignore /dynamic-resolution
```
To Exit open CMD and type ```logoff```  

## Netexec
Netexec allows you to run commands against the target system straight from the Kali Attacker Terminal  

Run a cmd command:  
```
netexec smb 172.16.1.102 -u CEO -p 'CEOPass123!' --local-auth -x 'whoami /groups'
````
Run a PowerShell command:  
```
netexec smb 172.16.1.102 -u CEO -p 'CEOPass123!' --local-auth -X 'Get-Process | Select-Object -First 5'
```
-x is lowercase for cmd, -X uppercase for PowerShell. --local-auth is there because CEO is a local account.  

Using WinRM instead of SMB:  
Possibly Quieter  
```
netexec winrm 172.16.1.102 -u CEO -p 'CEOPass123!' --local-auth -x 'hostname'
```
# This is how to remotely connect to the Hardened Target: 
```
ssh CEO@172.16.1.100
```
Pass: CEOPass123!