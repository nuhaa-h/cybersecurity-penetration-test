# cybersecurity-penetration-test
Penetration testing project conducted in a controlled lab environment using Kali Linux. Identified critical vulnerabilities including RCE, privilege escalation, and full system compromise.
# Cybersecurity Penetration Testing Project

## Overview

This project presents a comprehensive penetration testing assessment conducted in a controlled lab environment. The الهدف was to identify security vulnerabilities that could lead to unauthorized access, privilege escalation, or full system compromise.

The assessment was performed on multiple systems including:

* Windows Server (Active Directory environment)
* Metasploitable 3
* MiniWebServer

---

## Objectives

* Identify exploitable vulnerabilities
* Analyze system misconfigurations
* Demonstrate real-world attack scenarios
* Provide security recommendations

---

## Tools & Technologies

* Kali Linux
* Nmap (network scanning)
* Metasploit (exploitation framework)
* MySQL client
* Linux command-line tools

---

## Key Findings

### 1. Remote Code Execution (RCE)

* Exploited Shellshock vulnerability (CVE-2014-6271)
* Achieved remote command execution on target system


---

### 2. Privilege Escalation

* Exploited misconfigured Nmap binary
* Escalated privileges from user to root access


---

### 3. Weak Authentication & Credential Exposure

* Discovered weak password storage using MD5 hashing
* Retrieved plaintext passwords (e.g., "password", "123456")


---

### 4. Insecure Services & Misconfigurations

* Unauthenticated NFS access allowed file exposure
* Weak SSH configuration with deprecated algorithms


---

## Results

By chaining multiple vulnerabilities, full system compromise was achieved, including:

* Root-level access
* Unauthorized database access
* Remote command execution

This demonstrates how weak configurations and outdated systems can lead to critical security failures.


---

## Recommendations

* Apply regular security patches
* Use strong authentication mechanisms
* Replace insecure hashing algorithms (e.g., MD5 → bcrypt)
* Restrict unnecessary services and access
* Follow least-privilege principles

---

## Note

This project was conducted strictly in a **controlled lab environment** for educational purposes only.

---

## Full Report

You can find the full penetration testing report here:
https://drive.google.com/drive/folders/14HXToNb7dSakNgeuPqPNuhB7G9qeb47o?usp=drive_link
