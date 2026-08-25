# Topic Proposals for Capstone 2026

***

## “Intrusion from logs” mini-SIEM case study

### Problem Statement
As the world of technology advances, so will cyberattacks and as they do so, it will become more difficult to detect and mitigate them. Along with that they will strive to stay undetected as they breach systems. This is a major problem for every company, business, and even individual who has a presence on the internet. This can lead to a loss of critical information, access to a system, and possible legal ramifications. All of these also lead to financial loss and issues. As the world changes we must adapt to new issues.

### Solution
Logs can be a very useful tool for discovering issues, keeping track of data, and importantly maintaining a secure system. We wish to take that a step further. We plan to create an intrusion detection system that is efficient at deciphering any attacks in a timely manner through the use of an Syslog + Window Event Forwarding or Wazuh central log collection system. Through this we will simulate attacks to test our detection system while maintaining that we avoid any false positives or even worse any false negatives. If anything is found it will alert the dashboard with alerts and evidence to ensure that the user understands the issue. In the end we will have an effective intrusion detection system that primarily focuses on detecting, identifying, and alerting the victim.

### Scope
* Create a simulated bruteforce intrusion event.
* Examine the logs of the event by creating a custom IDS.
* Build Syslog or Wazuh server.
* Configure hosts to forward logs.
* Create detection rules and set alert quality.
* Create and set evidence trail alerts.
* Outline suspicious events.

### References
* https://www.microsoft.com/en-us/security/business/security-101/what-is-siem
* https://www.ibm.com/think/topics/siem
* https://www.exabeam.com/explainers/log-management/what-is-log-analysis-process-techniques-and-best-practices/
* https://attack.mitre.org/techniques/enterprise/


***


## Ransomware behavior monitoring (safe simulation)

### Problem Statement
Ransomware attacks are one of the most common threats to cybersecurity across the world. In 2025, the average payment for ransomware attacks was just over one million dollars and in 2023, the world as a whole recorded over 310 million ransomware attacks. What is a ransomware attack? What happens to an organisation while it is undergoing a ransomware attack? How can an organisation stop or prevent ransomware attacks?

### Solution
A research project on the history of ransomware attacks that will allow us to develop enough of an understanding of ransomware attacks that our group is able to create a closed simulation of a ransomware attack. The simulation of an attack is the least important part because what we are trying to do is encounter and come up with a solution for the ransomware attack. The true test will be how we go about dealing with the ransomware attack, just as a company would in the real situation.

### Scope
* Simulate a benign ransomware attack on a user's device. 
* Rapid file enumeration on a shared drive (Simulates a closed network that can contains a uninvited user who has access to data that they shouldn’t have)
* Randsome note/alert
* Rapid I/O log detection (this is an alert that warns the organization that it belongs to that there are rapid file changes being made which is a clear sign of ransomware or malicious activity)

### References
* https://www.sentinelone.com/blog/build-your-own-ransomware-project-root-behind-enemy-lines-part-2/
* https://github.com/JoseAngelGarciaSanchez/ransomware
* https://objectfirst.com/guides/ransomware/ransomware-defense-strategy/
* https://www.varonis.com/blog/ransomware-statistics