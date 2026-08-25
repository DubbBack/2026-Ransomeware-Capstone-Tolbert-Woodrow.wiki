### Problem Statement - 
Ransomware attacks are one of the most common threats to cybersecurity across the world. In 2025, the average payment for ransomware attacks was just over one million dollars and in 2023, the world as a whole recorded over 310 million ransomware attacks. What is a ransomware attack? What happens to an organisation while it is undergoing a ransomware attack? How can an organisation stop or prevent ransomware attacks? 

### Proposed Solution - 
A research project on the history of ransomware attacks that will allow us to develop enough of an understanding of ransomware attacks that our group is able to create a closed simulation of a ransomware attack. The simulation of an attack is the least important part because what we are trying to do is encounter and come up with a solution for the ransomware attack. The true test will be how we go about dealing with the ransomware attack, just as a company would in the real situation. 

### Scope 
- Simulate a benign ransomware attack on a user's device. 
- Rapid file enumeration on a shared drive (Simulates a closed network that can contains a uninvited user who has access to data that they shouldn’t have)
- Randsome note/alert
- Rapid I/O log detection (this is an alert that warns the organization that it belongs to that there are rapid file changes being made which is a clear sign of ransomware or malicious activity)

### References- 
```
https://www.sentinelone.com/blog/build-your-own-ransomware-project-root-behind-enemy-lines-part-2/
```
```
https://github.com/JoseAngelGarciaSanchez/ransomware
```
```
https://objectfirst.com/guides/ransomware/ransomware-defense-strategy/
```
```
https://www.varonis.com/blog/ransomware-statistics
```
What you simulate:  
- Rapid file enumeration on a shared drive  
- “Encryption-like” change (safe version): copy files to a new folder and rename extensions (no real cryptography), then leave originals intact OR remove them knowing you’ll revert via snapshot
- Drop a ransom note on desktop + share
- Create a burst of file I/O + process activity your detectors can catch

What your team learns:  
- Baseline vs incident file activity
- Detecting mass rename/write events, suspicious child processes, and note drop patterns
- Incident response steps: isolate host, restore from snapshot, validate backups
