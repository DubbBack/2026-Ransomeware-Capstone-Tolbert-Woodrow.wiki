### Problem Statement- 
As the world of technology advances, so will cyberattacks, and as they do so, it will become more difficult to detect and mitigate them. Along with that, they will strive to stay undetected as they breach systems. This is a major problem for every company, business, and even individual who has a presence on the internet. This can lead to a loss of critical information, access to a system, and possible legal ramifications. All of these also lead to financial loss and issues. As the world changes, we must adapt to new issues.

### Proposed Solution- 
Logs can be a very useful tool for discovering issues, keeping track of data, and, importantly, maintaining a secure system. We wish to take that a step further. We plan to create an intrusion detection system that is efficient at deciphering any attacks promptly through the use of a Syslog + Windows Event Forwarding or Wazuh central log collection system. Through this, we will simulate attacks to test our detection system while maintaining that we avoid any false positives or, even worse, any false negatives. If anything is found, it will alert the dashboard with alerts and evidence to ensure that the user understands the issue. In the end, we will have an effective intrusion detection system that primarily focuses on detecting, identifying, and alerting the victim.

### Scope- 
-Create a simulated bruteforce intrusion event. 

-Examine the logs of the event by creating a custom IDS.

-Build Syslog or Wazuh server.

-Configure hosts to forward logs.

-Create detection rules and set alert quality.

-Create and set evidence trail alerts.

-Outline suspicious events.

### References- 
```
https://www.microsoft.com/en-us/security/business/security-101/what-is-siem
```
```
https://www.ibm.com/think/topics/siem
```
```
https://www.exabeam.com/explainers/log-management/what-is-log-analysis-process-techniques-and-best-practices/
```
```
https://attack.mitre.org/techniques/enterprise/
```