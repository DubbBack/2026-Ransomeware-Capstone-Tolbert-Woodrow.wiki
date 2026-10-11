# Design:  
Design details of your project. This section can include various visualizations (e.g., user interfaces, screenshots) that depict your final project implementation.    
<img width="754" height="283" alt="image" src="https://github.com/user-attachments/assets/ff00c247-78f3-4a56-9aa7-9c34f32bbfb3" />
<img width="715" height="612" alt="Screenshot 2026-10-11 at 5 14 25 PM" src="https://github.com/user-attachments/assets/d982f1d9-de5a-45c4-a735-602fc5718b5d" />

## Architecture:

We are building our environment in Proxmox, and it consists of four virtual machines and a pfSense router. These machines include a Kali Linux attacker, a vulnerable Windows 11 workstation, a hardened Linux workstation and an Ubuntu server intended to run Wazuh for security monitoring. The network has been isolated by Champlain College's Cyber Administration team to ensure that our testing does not affect external systems. Our network design uses the 172.16.1.0/24 subnet for the organization's systems, with pfSense providing routing and firewall capabilities.

The attacker machine will simulate the initial compromise, while the vulnerable and hardened workstations will represent systems with different levels of security. Wazuh will be used to collect logs and monitor suspicious activity during the simulation.

## Algorithms:
Our project will use a controlled ransomware simulation to demonstrate several stages of a ransomware attack. These stages include gaining initial access to the vulnerable workstation, gathering information about the system, attempting lateral movement and modifying designated test files to represent ransomware activity. We originally planned to develop a custom ransomware script capable of carrying out these actions, but we are still determining the simplest and most effective way to implement the simulation.

We also plan to use Wazuh to monitor the activity generated during testing. By reviewing authentication attempts, process execution, and file modifications, we hope to identify which stages of the simulated attack can be detected and even seen in real time.

## Analytical Results:
At this stage, our group has primarily focused on planning and configuring the virtual environment, so we do not yet have enough experimental data. Once testing begins, we plan to collect information about the success of simulated attacks, suspicious activity recorded by Wazuh and the differences in behavior between our vulnerable and hardened systems.

## Features: 
Describe the planned features which were implemented. Briefly discuss the planned features that were not implemented.  

Looking into the features that we are deciding to use, we couldn't have done anything without the use of proxmox and our virtual machines(VMs). We gained access to 4 VMs that allowed us to create our environment and test our code quickly and isolated. The ensured that our code would not be able to get out from our network. 

The tool we used to monitor the process was Wazuh. This tool allowed us to better examine our testing which helped us understand the process of the attack. 

The Ransomware script was a very key feature and component to our project. ...

### Features that were not implemented:
Originally our project was planned to have 8 VMs that would be the environment for our project. After some communication with Champlain's Cyber-Admin, Our faculty advisor for this project, and each other, we decided to lower our environment down to 4 VMs and the Router.

## Testing:
A brief overview of what and how you tested your project codebase.  

We currently have nothing applicable to put here; it's not an issue, we just haven't gotten here yet.

### Other Sections as Applicable