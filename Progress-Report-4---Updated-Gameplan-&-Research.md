# Progress Report 4 - Updated Gameplan & Research
We have updated the hardware requirements for doing the project down to about 4 machines, however, Cyber Admin still does not have the resources to setup an environment for us due to it being so late in the semester. Our next possible plan is to use a mix of VMware and cloud virtualization to create a sterile environment to conduct our testing in. We should be able to setup an environment in the meantime, if not, we will have to do detailed network planning and research into how to create our own ransomware to test with. This will ensure that next semester we are ready to begin testing.

## Updated Gameplan
What we're going to do:
- Setup the VMs and ensure connectivity between them
- Create credentials and IP addresses for all machines
   - The potential firewall, workstations, and Wazuh machines will all be on the LAN
   - The attacker Kali Linux will be on the WAN network
- Setup firewall rules and a LAN and WAN network
   - WAN should be able to access the internet
   - Wazuh should not be able to browse the internet and only connect to the two workstations
   - Only one workstation should be able to browse the internet (the weakened workstation)
- Setup Wazuh to monitor both the Linux and Windows machine on the LAN
   - Create details before setting this up
   - Wazuh should be setup to only listen to the Linux machine and look for any suspicious activity regarding files
- Ensure that one machine is hardened, and another is weakened
   - Create details for what is hardened and where the weaknesses are
   - The Windows machine should be weakened
      - Credentials are not secured (rockyou password)
      - Can access root privileges
      - Should be able to access suspicious links
   - The Linux machine should be hardened
      - Credentials should be sufficiently secured (try to avoid rockyou passwords)
      - SSH into root should be disabled

The Process:
- The attacker will create a simple ransomware script and exploit the weakened system to move laterally through the network
- Each machine on the network will have a flag file that the ransomware will need to target to simulate valuable data
   - The flag file may hold credentials to go to the next target
- Wazuh will be monitoring the attack and taking documentation on what happens during it
   - Reporting logs on file modifications on the secure workstation
- Once the ransomware has reached the hardened target and encrypted the final files, the simulation will be stopped
- Findings will be documented in this Github
- Repeat the attack several times
- From there, the data will be analyzed to see how an attacker may target an organization, and how an organization may respond to such an attack.

What The Attacker Will Do:
- The attack will exploit weaknesses by obtaining credentials through social engineering
   - The email will be conducted similar to phishing, faking an email from someone higher in the organization hierarchy to gain trust
- Deploy a program through an email link that the target will click on
   - The user should not notice and immediate change to their workstation
   - Potentially add a timer to the malware to initiate after a certain amount of time or at a specific time of day (ex; executing itself at 7 PM when all workers are not in the office)
- The program will be used to gather information so that the attacker may breach the weakened computer to release the ransomware onto the network.
   - The information should be stored in the flag files

## Project Plan
Documentation:
[Methodology](https://github.com/K-Trujillo/CapstoneDesign410-ITS-01/wiki/Methodology)