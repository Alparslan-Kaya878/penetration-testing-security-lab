# Penetration Testing Security Lab

## Project Overview

This hands-on cybersecurity project focuses on penetration testing, vulnerability validation, Linux security, password security assessment, and authenticated vulnerability scanning within an authorized educational laboratory environment.

The project was completed as part of the OAK Academy Cyber Security Bootcamp between November 20 and November 22, 2026.

## Project Objectives

- Perform network reconnaissance and service enumeration.
- Identify and assess security vulnerabilities.
- Validate vulnerabilities within a controlled laboratory environment.
- Analyze Linux permissions and privilege escalation risks.
- Evaluate password security and authentication weaknesses.
- Compare credentialed and uncredentialed vulnerability assessments.
- Develop practical remediation recommendations.

## Tools and Technologies

| Tool / Technology | Purpose |
| --- | --- |
| Nmap | Network reconnaissance and service enumeration |
| Tenable Nessus | Vulnerability assessment |
| Metasploit Framework | Controlled vulnerability validation |
| Meterpreter | Laboratory session verification |
| Ubuntu Linux | Target and testing environment |
| John the Ripper | Password security assessment |
| SSH | Authentication and credentialed scanning |
| CVE | Vulnerability identification |
| CVSS | Vulnerability severity assessment |
| VPR | Vulnerability prioritization |
| EPSS | Exploit probability assessment |

## Lab Environment

All activities were conducted exclusively within an authorized OAK Academy educational laboratory environment.

## 1. Reconnaissance and Information Gathering

- Host discovery
- Network port scanning
- Service version detection
- Anonymous FTP access assessment
- Uncredentialed vulnerability scanning
- Shellshock vulnerability identification
- Attack surface analysis

The assessment identified exposed network services, insecure configurations, and critical vulnerabilities requiring further validation.

### Host Discovery

![Host Discovery](./screenshots/01_reconnaissance/02_Host_Discovery.png)

### Port and Service Enumeration

![Nmap Port Service Scan](./screenshots/01_reconnaissance/03_Nmap_Port_Service_Scan.png)

### Anonymous FTP Discovery

![Anonymous FTP Discovery](./screenshots/01_reconnaissance/04_Anonymous_FTP_Discovery.png)

### Uncredentialed Nessus Scan Results

![Nessus Scan Summary](./screenshots/01_reconnaissance/07_Nessus_Uncredentialed_Summary.png)

### Vulnerability Assessment

![Nessus Vulnerabilities](./screenshots/01_reconnaissance/08_Nessus_Uncredentialed_Vulnerabilities.png)

### GNU Bash Vulnerability Analysis

![GNU Bash Findings](./screenshots/01_reconnaissance/09_Nessus_GNU_Bash_Findings.png)

### Critical Shellshock Finding

![Shellshock Critical Finding](./screenshots/01_reconnaissance/10_Nessus_Shellshock_Critical.png)

### Web Service Verification

![Web Service Verification](./screenshots/01_reconnaissance/12_Attack_Vector_Verification.png)

## 2. Vulnerability Analysis and Initial Access

- Shellshock vulnerability validation (CVE-2014-6271)
- Controlled exploitation within the laboratory
- Session establishment and verification
- User identity and access level analysis

The assessment demonstrated the security impact of remote code execution through a vulnerable web service.

### Shellshock Vulnerability Verification

![Shellshock Verification](./screenshots/02_initial_access/03_Shellshock_Vulnerability_Verification.png)

### Controlled Laboratory Session

![Meterpreter Session](./screenshots/02_initial_access/04_Shellshock_Meterpreter_Session.png)

### User Identity Verification

![User Identity](./screenshots/02_initial_access/05_Meterpreter_User_Identity.png)

## 3. Privilege Escalation

- Linux file permission analysis
- SUID misconfiguration identification
- Effective root privilege verification
- Assessment of excessive permissions

This phase demonstrated how insecure Linux permissions can increase the impact of an initial security compromise.

### SUID Misconfiguration Identification

![SUID File Enumeration](./screenshots/03_privilege_escalation/01_SUID_File_Enumeration.png)

### Effective Root Privilege Verification

![Root Privilege Verification](./screenshots/03_privilege_escalation/02_Root_Privilege_Verification.png)

## 4. Post-Exploitation and Password Security

- Offline password security assessment
- Dictionary-based password weakness analysis
- Authentication security verification
- Evaluation of weak password risks

The assessment demonstrated the importance of strong password policies and secure credential management.

### Password Security Assessment

![John the Ripper Results](./screenshots/04_post_exploitation/05_John_Password_Cracking.png)

### Password Weakness Verification

![Password Security Verification](./screenshots/04_post_exploitation/06_Wordlist_Password_Verification.png)

## 5. Credentialed Vulnerability Assessment

- SSH-based authenticated vulnerability scanning
- Internal Linux security assessment
- Operating system and kernel vulnerability analysis
- Security patch evaluation
- Credentialed and uncredentialed scan comparison

### Credentialed Scan Overview

![Credentialed Scan Overview](./screenshots/05_credentialed_scan/02_Credentialed_Scan_Overview.png)

### Authenticated Vulnerability Analysis

![Credentialed Scan Vulnerabilities](./screenshots/05_credentialed_scan/03_Credentialed_Scan_Vulnerabilities.png)

### Credentialed vs. Uncredentialed Scan

![Scan Comparison](./screenshots/05_credentialed_scan/04_Scan_Comparison.png)

### Kernel Patch Recommendation

![Kernel Patch Recommendation](./screenshots/05_credentialed_scan/07_Kernel_Patch_Recommendation.png)

## Scan Results Comparison

| Assessment | Uncredentialed | Credentialed |
| --- | ---: | ---: |
| Finding Groups | 29 | 56 |
| Critical | 10 | 4 |
| High | 17 | 3 |
| Medium | 8 | 4 |
| Low | 1 | 0 |
| Successful Authentication | 0 | 1 |

The differences reflect changes in vulnerability visibility, grouping, and assessment methodology. They do not demonstrate successful remediation.

## Remediation Recommendations

- Apply security patches to vulnerable applications and operating systems.
- Disable unnecessary or insecure network services.
- Restrict anonymous FTP access.
- Review SUID permissions and enforce least privilege.
- Implement strong password policies.
- Strengthen authentication and access controls.
- Monitor suspicious authentication and privilege escalation events.
- Conduct follow-up assessments after remediation.

## Defensive Security Perspective

The findings demonstrate the importance of:

- Attack surface management
- Vulnerability management
- Endpoint monitoring
- Authentication security
- Privileged access management
- Security event detection
- Incident response readiness

## Key Skills Demonstrated

- Penetration Testing
- Network Reconnaissance
- Vulnerability Assessment
- Linux Security
- Security Risk Analysis
- Privilege Escalation Analysis
- Password Security Assessment
- Credentialed Scanning
- Remediation Planning
- Technical Documentation

## Key Learnings

- Exposed services increase the potential attack surface.
- Vulnerability scanner findings require careful validation.
- Insecure file permissions can significantly increase security risks.
- Weak passwords remain an important authentication risk.
- Authenticated scanning provides additional system-level visibility.
- Offensive security knowledge supports defensive security operations.

## Assessment Limitations

The credentialed scan was performed using a non-administrative account, limiting certain privileged security checks.

Full remediation and retesting were outside the scope of this educational assessment.

## Project Report

The complete project report provides detailed documentation of the assessment methodology, practical findings, results, and limitations.

[View Full Project Report (PDF)](./Penetration_Testing_Project_Report.pdf)

## Security and Privacy

All activities were conducted exclusively within an authorized educational laboratory environment.

This repository is intended for educational and professional development purposes. Sensitive credentials, password hashes, recovered passwords, and confidential information are excluded from public documentation.

## Author

**Alparslan Kaya**

Cybersecurity | Penetration Testing | Vulnerability Management | SOC & SIEM

OAK Academy Cyber Security Bootcamp
