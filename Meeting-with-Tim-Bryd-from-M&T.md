Questions:
How to prevent data loss when your system is under attack?


What efforts do you go through to prevent ransomware?


What software do you have to detect potential attacks?


What type of documentation do you take after an attack?


How do you network your systems to prevent an attack?


What are the most common industry practices in terms of addressing ransomware as a threat?
Preparation - table tops
Preparation for teams
Fake scenarios for team communication
How does information escalate
Threat hunts
What practices are employees expected to follow if they believe a ransomware attack is upon their system? Do you have a protocol in place for when a ransomware attack occurs?
Training on who to report to
Email phishing, contact info
Notify SoC to take action
Annual training
What would you say is the most difficult part of detecting ransomware?


What frameworks do you rely on for ransomware preparedness?
CRI - Cyber Risk Institute
Compliance
Tactical things
What the threat actors are going to target
Sophisticated questions
What the employee has
Do you have any advice for preventing ransomware attacks on personal machines?


How to create a vulnerability?
Default passwd
Scattered Spider (look into these guys) - impersonation of employee (social engineering)
Access to admin privs
Monitoring networks?
Failed attempts logged - warning sign if there is a spike
Look for indications of the perimeter being attacked
Crowdstrike + FalconComplete
Elastic Search dashboard
Installed security controls or out of the box?
Pfsense firewall

M&T 
Elevator pitch:
Constraints of our project. What it is and what it isn’t.
This cannot be a research project, we have to make something
So we are creating ransomware to conduct an “Adversary Simulation of Ransomware.”
With the intent of studying the “how” of a ransomware attack, not so much the effects or impacts.
Environment setup
A group of devices on a LAN that represent different systems in an organization
One of these devices will have access to the outside of the LAN
Adversary device located outside the LAN
Adversary Simulation of our ransomware
Create a script that the adversary can use to do a ransomware attack on the organisation
Our current scope of the script is undetermined
Analyze, review and document the results of our Adversary Simulation
Conduct a demonstration of our Adversary Simulation

Suggestions:
Avoid DDoS path
Not going to interrupt business
Locked files OR Elevate Privileges (Admin rights to exfiltrate data to somewhere else)
Create a flag file that the attack has to find and then exfiltrate out (FTP or email) to hold for ransome
Attacker needs to get into env, elevate, execute script for encryption to display ransom - add link to communicate w/ threat actor
What happens afterwards - how does the threat actor respond. “How do I (victim) handle the situation?”
How to get the data back  
Working through systems to get a takedown of the data and lock them out of the env - proof of life. 
Lateral Movement + Social Engineering. 
Potential path we’re choosing  
Vulnerabilities:  
Social engineering.