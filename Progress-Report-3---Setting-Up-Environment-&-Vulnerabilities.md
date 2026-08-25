# Progress Report 3 - Setting Up Environment & Vulnerabilities
These past two weeks, we experienced some trouble trying to get resources to begin the tests. We were informed by Cyber Admin that the resources we needed were too heavy for this semester, and to get the VMs that we wanted, we would have to wait for next semester. We now need to downsize from our original plan if we want to setup the test environment soon.

## Gameplan - 1
Create a new list of VMs, ideally around 3-4 machines with basic settings. These should consist of one attacker machine, one firewall, and a Windows and Linux machine to act as the victims in the test. One machine will have hardened security, while the other will have inherent vulnerabilities to exploit. The attacker will find a way into the weaker machine, and deploy a laterally moving ransomware attack. After the attack, we will document our findings and attempt to create solutions or a program to prevent further attacks. Afterwards, we will attempt another attack with the now hardened weaker machine and see how the program fares.

## Gameplan - 2
What we're going to do:
- Setup the VMs and ensure connectivity between them
- Create credentials and IP addresses for all machines
- Setup firewall rules and a LAN and WAN network
- Setup Wazuh to monitor both the Linux and Windows machine on the LAN
   - Create details before setting this up
- Ensure that one machine is hardened, and another is weakened
   - Create details for what is hardened and where the weaknesses are

The attacker will create a simple ransomware script and exploit the weakened system to move laterally through the network. Each machine on the network will have a flag file that the ransomware will need to target to simulate valuable data. From there, the Wazuh will be monitoring the attack and taking documentation on what happens during it. Once the ransomware has reached the hardened target and encrypted the final files, the simulation will be stopped. The findings will be documented and the experiment will be repeated a few more times. From there, the data will be analyzed to see how an attacker may target an organization, and how an organization may respond to such an attack.

The attack will exploit weaknesses by obtaining credentials through social engineering, deploying a program through an email link that the target will click on. From there, that program will be used to gather information so that the attacker may breach the weakened computer to release the ransomware onto the network.

## Project Plan
Documentation:
[Methodology](https://github.com/K-Trujillo/CapstoneDesign410-ITS-01/wiki/Methodology)