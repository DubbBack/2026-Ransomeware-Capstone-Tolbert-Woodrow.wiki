# Progress Report 2 - Getting Resources
This past week, we went over the resources that we needed in order to create an environment to create our attack in.

* Machines needed:
   - One Kali Linux machine to act as an attacker
   - Two Firewall routers to create two networks (management 1 and management 2)
   - A machine running Ubuntu to use as a monitoring system to log any attempts at an attack
   - A machine running Windows to act as a user's basic workstation (MGMT1)
   - A machine running Rocky to act as a simple web server
   - A machine running Arch to act as a user's basic workstation (MGMT2)
* What networks we will have:
   - A LAN network
   - A WAN network (where our attacker will be)
   - A DMZ network
   - A MGMT network (for our other main network)

## Gameplan
Create two main management networks: MGMT1 and MGMT2. MGMT2 will contain most of the vulnerabilities compared to MGMT1. The attacker machine will send an attack through MGMT2 to get to MGMT1 and lock up the files on MGMT1. This will demonstrate movement through the networks from the ransomware to harm both of the networks and serve as the main demo for the attack.

There will be one member monitoring the attack and watching the logs being created during it. These logs will be parsed to see what the attacker is doing and which systems they are going through. Then, a software will be created after the attack to harden the network security for both MGMT1 and MGMT2. Afterwards, a second attack with the ransomware will be demonstrated with the new hardening system to see how far the attack is able to go before being stopped. Documentation will be created during both procedures.

## Project Plan
Documentation:
[Methodology](https://github.com/K-Trujillo/CapstoneDesign410-ITS-01/wiki/Methodology)