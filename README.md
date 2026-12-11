# M.S. Information Technology, Cyber Security: Coursework

**Degree:** Master of Science in Information Technology, Cyber Security
**School:** The University of Texas at San Antonio (UTSA)
**Graduated:** May 2025 (GPA 3.69)
**Coursework in this repository:** Spring 2023 to Fall 2024

## Overview

This repository collects my own work from my first master's degree, which I completed while working full time on the AWS Security team. It covers network and host security labs in a virtual cyber range, vulnerability and risk assessment, security policy writing, cyber threat hunting, and technology management. Below, each course has a short summary of what I actually did, based on my submitted work, and the strongest written pieces are included as PDFs.

My second master's degree, an M.S. in Artificial Intelligence, is in progress. Its projects are in the other repositories on my [profile](https://github.com/lplp3434).

> **What is and is not published here:** only my own writing is included. Course slides, handouts, assignment instructions, exam and quiz material, grades, instructor feedback, and classmates' work are not included, and neither are screenshots from lab environments. Lab work is described at a high level. It was performed only in the authorized, isolated lab environments provided by the course, and this repository contains no exploit code or attack tooling. Some documents were submitted under my nickname, Peter Luna.

## Featured work

| Artifact | Course | What it shows |
|---|---|---|
| [Acceptable Use Policy](policies/acceptable-use-policy-credit-union.pdf) | IS 6383 Policy Assurance for Infrastructure Assurance | A full acceptable use policy for a fictional credit union: scope, use and ownership, security rules, inappropriate use, compliance, exceptions, non-compliance, version control |
| [BYOD Policy](policies/byod-policy-credit-union.pdf) | IS 6383 Policy Assurance for Infrastructure Assurance | A bring-your-own-device policy for the same fictional credit union, tied to GLBA and SOX, with device standards, remote access, enforcement, exceptions, and a risk assessment of the pros and cons |
| [Asymmetric Nature of Cyber Operations](papers/cyber-threat-hunting-asymmetric-cyber-operations.pdf) | IS 6603 Cyber Threat Hunting | A paper on why attackers and defenders are unevenly matched and what that means for businesses, using the WannaCry ransomware outbreak and the NHS as an example |
| [Cyber Threat Hunting Framework](papers/cyber-threat-hunting-framework-phases-and-practices.pdf) | IS 6603 Cyber Threat Hunting | A paper on the phases, strategies, and practices of threat hunting, including hypothesis-driven hunts, indicators of compromise and attack, MITRE ATT&CK, and the SolarWinds supply-chain attack |
| [Virtualization, Containers, and Kubernetes](papers/virtualization-containers-kubernetes.pdf) | IS 5143 | A paper explaining virtualization, containerization, and Kubernetes and how a business can use them |

## Courses

### IS 6303 Introduction to Voice & Data Security (Spring 2023)

Hands-on labs in the SimSpace cyber range, using Windows and Kali Linux virtual machines.

- **Lab 1, cyber range basics:** used PowerShell and the Linux terminal to check addresses, test connectivity with ping, save command output to files, and run a ping scan of a lab subnet. Used Sysinternals Process Monitor to find the busiest process on a Windows host, and the FileInsight tool to decode data.
- **Lab 2, password cracking experiment:** set up a Kali Linux VM in VirtualBox and used Johnny (a graphical front end for John the Ripper) and Hashcat against password-hash files supplied with the lab. I recovered 13 of 23 passwords from a Windows SAM dump and 7 of 13 from a Linux shadow file with a dictionary attack. The write-up compares the two tools and explains why the slower hashing algorithm made the shadow file harder. It also draws the defensive lesson: knowing how these attacks work is how you defend against them.
- **Lab 3, log file analysis:** enabled Windows audit policies (account logon, account management, logon events, object access, privilege use), generated test activity on lab machines (a port scan, remote login attempts, a blocked connection, a denied file access, a Remote Desktop session), and traced each action to its Windows Event Viewer entry, including events 5152, 4673, 4672, and 4634. The first attempt produced no events because the right audit policies were not yet enabled, and the write-up explains how I found and fixed that.
- **Lab 4, Snort and Wireshark:** configured and ran Snort on Windows in its three modes (packet sniffer, packet logger, and network intrusion detection), located its configuration file and alert logs, and used Wireshark alongside it to inspect traffic.

Skills shown: Kali Linux, John the Ripper, Hashcat, Snort, Wireshark, Windows Event Viewer and audit policy, Sysinternals, PowerShell, Linux command line, virtual machines.

### IS 5143 (Spring 2023)

- Wireshark lab: installed Wireshark, captured traffic, filtered for HTTPS with capture and display filters, and analyzed a DNS lookup.
- A database exercise using MySQL and PHP.
- Paper: [Virtualization, Containers, and Kubernetes](papers/virtualization-containers-kubernetes.pdf).

Skills shown: Wireshark, DNS and HTTPS traffic analysis, MySQL, Kubernetes concepts.

### IS 5203 Telecommunication Systems (Fall 2023)

Network labs using Mininet and Wireshark, plus problem sets and short reflections. The lab topics were:

- Mininet and Wireshark setup and packet capture
- VLANs with access and trunk ports
- Throughput testing with iPerf
- TCP behavior and congestion control
- Network security: RSA key generation and encryption with OpenSSL, key strength, and the TLS handshake

One problem set covered signal encoding, error detection, and sliding-window protocols. I also wrote a tech-news reflection on how SSL/TLS works and how TLS 1.3 differs from TLS 1.2. The lab handouts are the instructor's, so they are not republished here.

Skills shown: Mininet, Wireshark, iPerf, OpenSSL, VLANs, TCP, TLS.

### IS 6383 Policy Assurance for Infrastructure Assurance (Fall 2023)

Policy-writing course. I wrote security policies for fictional organizations, with the instructor as approver in the version-control table.

- **Acceptable Use Policy** for a fictional credit union: [PDF](policies/acceptable-use-policy-credit-union.pdf).
- **BYOD Policy** for the same credit union, aligned to GLBA and SOX, with a risk assessment: [PDF](policies/byod-policy-credit-union.pdf).
- **Telework policy** for a fictional healthcare organization, aligned to HIPAA and HITECH (not published here).
- Weekly discussion posts on topics such as the NIST framework, data loss prevention, patch management, physical security, vulnerability assessment, auditing, business continuity, and the use of AI in security and compliance (not published, because the threads include other students' posts).

Skills shown: security policy writing, GLBA, SOX, HIPAA, NIST framework, compliance, governance.

### IS 6323 Security Risk Analysis (Spring 2024)

Two lab reports using a Windows 10 VM and a Kali Linux VM in the cyber range. Lab 2 was written as a security assessment for a fictional organization whose CISO is worried about compromise and data exfiltration.

- **Lab 1, vulnerability scanning tools:** surveyed vulnerability scanners, using the OWASP list of scanning tools as a starting point, and drew on my earlier experience with a commercial vulnerability scanner at a managed security provider. Used Nmap for host discovery, port and service scanning, OS detection, and vulnerability-script scans of lab hosts.
- **Lab 2, physical access and network assessment:** assessed physical access controls (a badge-reader lab door), then ran a ping sweep, a default port scan, OS fingerprinting, and service-version detection with Nmap, and a scan with the SPARTA tool, all against the course lab range. On one lab host the scans showed Windows services open (TCP ports 3389, 445, 139, and 135, and UDP 137). The report's recommendations were to confirm updates are pushed at the OS and application level and to deny ports by default unless there is a business justification for them.

Skills shown: Nmap, SPARTA, Kali Linux, vulnerability scanning, risk assessment, physical security controls, security recommendations.

### IS 6703 Introduction to Data Mining (Spring 2024)

Python notebooks in Google Colab.

- **Homework 1:** Python fundamentals: lists, indexing and slicing, comprehensions, and functions.
- **Homework 5:** a classification workflow on the public UCI red wine quality dataset (1,599 rows, 11 features). I split the data 80/20, standardized the features with scikit-learn's `StandardScaler`, trained a 300-tree `RandomForestClassifier` with 5-fold cross-validation (mean accuracy about 0.669, standard deviation about 0.029), then ran `GridSearchCV` over the number of trees (100, 300, 500, 800, 1000). The best setting was 100 trees with a cross-validated accuracy of about 0.673.

Skills shown: Python, pandas, NumPy, scikit-learn, cross-validation, hyperparameter search.

### MOT 5163 (Summer 2024)

Four technology case studies written from a technology-roadmapping textbook: the automobile, the aircraft, NASA's Deep Space Network, and DNA sequencing, plus weekly discussion posts. Not published here.

### IS 6603 Cyber Threat Hunting (Fall 2024)

- Two papers, both included: [Asymmetric Nature of Cyber Operations](papers/cyber-threat-hunting-asymmetric-cyber-operations.pdf) and [Cyber Threat Hunting Framework](papers/cyber-threat-hunting-framework-phases-and-practices.pdf).
- Weekly discussions on the four phases of the threat hunting methodology (planning, preparation of the environment, mission execution, and assessment), including how a hunter thinks like a threat actor during mission execution. These are not published, because the threads include other students' posts.

Skills shown: threat hunting methodology, MITRE ATT&CK, indicators of compromise and attack, threat intelligence, incident analysis.

### MOT 5253 Starting the High-Tech Firm (Fall 2024)

Milestone assignments on business opportunity and target market, differentiation, and trajectory and go-to-market for a cloud identity service, plus a case study on entrepreneurial innovation in health and the environment. Not published here.

## Skills across the program

- **Offensive and defensive tooling:** Kali Linux, Nmap, SPARTA, John the Ripper, Hashcat, Snort, Wireshark, Sysinternals, Mininet, OpenSSL
- **Detection and response:** Windows audit policy and Event Viewer, log analysis, threat hunting methodology, MITRE ATT&CK
- **Governance and risk:** acceptable use and BYOD policy writing, GLBA, SOX, HIPAA and HITECH, NIST framework, security risk assessment
- **Data and programming:** Python, pandas, scikit-learn, cross-validation, MySQL
- **Infrastructure:** virtualization, containers, Kubernetes concepts, VLANs, TCP and TLS

## License

Written material is released under the [MIT License](LICENSE). Course-provided materials are not included and remain the property of their authors.
