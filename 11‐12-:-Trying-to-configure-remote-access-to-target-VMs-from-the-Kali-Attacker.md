Nmap scan: This checks connectivity from the Attacker VM to the Target Systems  
This scan is for the weakened and hardened systems  
<img width="607" height="446" alt="image" src="https://github.com/user-attachments/assets/acab0397-ce1f-4ec5-ac07-202fc8294753" />  
This scan is for the Wazuh System   
<img width="548" height="213" alt="image" src="https://github.com/user-attachments/assets/09ddc99e-e0e7-47b9-b5aa-da208900ce50" />  

The PFSense Firewall has OPT1 (Attacker Network) set to default-deny, meaning packets are being dropped silently.  
Changing the Setting to Allow:  

### Enabling RDP on the Weakened Target:   
<img width="995" height="170" alt="image" src="https://github.com/user-attachments/assets/9a5cb060-8bcb-47ca-9950-2d8e14679746" />   

### Enable WinRM:   
```
Enable-PSRemoting -Force
``` 
The network connection type is set to Public and needs to be changed to Private   
<img width="1268" height="507" alt="image" src="https://github.com/user-attachments/assets/bcdf78fe-1588-45b1-a5dd-a6c1b561d495" />  

## Enabling SSH on hardened target for remote access:
```
sudo apt update
sudo apt install -y openssh-server
sudo systemctl enable --now ssh
```
Confirm it’s listening:  
```
sudo systemctl status ssh
```
<img width="659" height="344" alt="image" src="https://github.com/user-attachments/assets/2bdefbaf-457f-4db5-a5ef-7c615c606814" />  

