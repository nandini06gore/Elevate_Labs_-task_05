# Malware Types & Behavior Analysis

This repository contains the deliverables for **Task 5** of the Cyber Security Internship (Ministry of MSME, Govt. of India via Elevate Labs).  
The task focuses on identifying malware categories, analyzing their behaviors using sandbox tools, and recommending prevention strategies.

---

##  Task Overview

**Objective:**  
- Classify different types of malware.  
- Analyze their behavior using sandbox tools (VirusTotal, Any.Run).  
- Document lifecycle stages and spread mechanisms.  
- Provide prevention and mitigation recommendations.  

---

##  Malware Classification

- **Virus**: Attaches to legitimate programs; requires user action to spread.  
- **Worm**: Self-replicating; spreads automatically across networks.  
- **Trojan**: Disguised as legitimate software; executes malicious actions.  
- **Ransomware**: Encrypts files and demands ransom for decryption.  

---

## Analysis Methodology & Tools

- **VirusTotal**: Uploaded malware hashes/files to view detection reports across multiple AV engines.  
- **Any.Run**: Interactive sandbox used to observe real-time malware behavior safely.  

**Key Observations:**  
- Detection reports showed how many vendors flagged the sample.  
- Behavior indicators included file system changes, registry modifications, and suspicious network connections.  

---

##  Malware Lifecycle

1. **Infection/Delivery**: Phishing emails, malicious downloads, infected USB drives.  
2. **Execution**: Malware triggered on victim’s system.  
3. **Persistence**: Attempts to remain after reboot.  
4. **Propagation**: Spreads to other connected devices (worms).  

---

##  Prevention & Mitigation Recommendations

- **Antivirus Software**: Keep definitions updated.  
- **Regular Backups**: Essential for ransomware recovery.  
- **User Awareness**: Training to spot phishing and suspicious links.  
- **Patch Management**: Update OS and applications to close vulnerabilities.  

---

##  Repository Structure
