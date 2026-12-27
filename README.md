# Security Assessment and Evaluation (IS-433)

Course materials for **IS-433 — Security Assessment and Evaluation**, a penetration-testing
and ethical-hacking course I taught to final-year undergraduates (BEIS) in the Department of
Information Security, Military College of Signals (MCS), National University of Sciences and
Technology (NUST), Pakistan.

This repository collects the lectures, hands-on labs, assignments, and quizzes I wrote and
used across three semesters, released so that students, teaching assistants, and other
instructors can learn from them and adapt them. Assignments and quizzes are organised by the
semester in which they were set, because they changed from year to year.

| | |
|---|---|
| **Course code** | IS-433 |
| **Title** | Security Assessment and Evaluation |
| **Credit hours** | 2 + 1 (theory + lab) |
| **Programme** | BE Information Security (BEIS) |
| **Prerequisite** | IS-241 |
| **Department** | Information Security, Military College of Signals (MCS), NUST |
| **Semesters taught** | Spring 2024, Spring 2025, Spring 2026 |
| **Instructor** | Ammar Hassan · ammar.hassan@mcs.nust.edu.pk |
| **Licence** | [CC BY-NC 4.0](LICENSE) (see notes on third-party material below) |

**[📄 Course handout](course-handout.pdf)** — syllabus, CLOs, weekly plan and grading policy.

> **Tip:** every lecture, lab, assignment and quiz below is a clickable link — click to open or
> download the PDF.

---

## Contents

```
security-assessment-and-evaluation/
├── course-handout.pdf          Syllabus, CLOs, weekly plan, grading policy
├── lectures/                   14 lecture decks (PDF)
├── labs/                       Lab manual (14 experiments) + 5 hands-on worksheets (PDF)
├── assignments/
│   ├── spring-2024/
│   ├── spring-2025/
│   └── spring-2026/
├── quizzes/
│   ├── spring-2024/
│   ├── spring-2025/
│   │   └── files/              Practice hash files for the password-cracking quiz
│   └── spring-2026/
├── LICENSE
└── README.md
```

## What is in this repository

Everything here is teaching material I authored for the course: slide decks, lab worksheets,
and the assessment questions I set. It reflects a practical, offensive-security course that
walks students through a full penetration-testing workflow — from reconnaissance to reporting —
on deliberately vulnerable, authorised lab targets.

## Course learning outcomes

By the end of the course students are able to:

1. **Explain** the basic principles and techniques by which attackers enter computer systems.
2. **Analyse** data breaches and audits of information-technology security.
3. **Evaluate** the strengths and weaknesses of IT solutions in terms of data security.
4. **Demonstrate** the acquired knowledge in practice by performing penetration tests using modern tools.
5. **Apply** ethical principles and professional responsibilities during security assessments and penetration testing.

## Lectures

The decks follow the penetration-testing lifecycle used throughout the course.

| # | Lecture | Topics |
|---|---------|--------|
| 01 | [Introduction](lectures/lecture-01-introduction.pdf) | Security assessment and pentesting methodology, engagement types, scoping, the cyber kill chain |
| 02 | [Reconnaissance and Footprinting](lectures/lecture-02-reconnaissance-and-footprinting.pdf) | Passive/active recon, OSINT, search engines, DNS/WHOIS, Shodan/Censys, people and org footprinting |
| 03 | [Staying Anonymous](lectures/lecture-03-staying-anonymous.pdf) | MAC and IP spoofing, proxies, VPNs, Tor, operational anonymity |
| 04 | [Scanning Networks](lectures/lecture-04-scanning-networks.pdf) | Host discovery, port and service scanning, OS fingerprinting with Nmap/Zenmap |
| 05 | [Enumeration](lectures/lecture-05-enumeration.pdf) | NetBIOS, SMB, SNMP, LDAP, NFS, SMTP, DNS enumeration |
| 06 | [Vulnerability Assessment](lectures/lecture-06-vulnerability-assessment.pdf) | CWE/CVE/NVD, Nessus and OpenVAS, interpreting scanner output |
| 07 | [System Hacking](lectures/lecture-07-system-hacking.pdf) | Gaining access, exploitation with Metasploit, post-exploitation basics |
| 08 | [Password Attacks](lectures/lecture-08-password-attacks.pdf) | Hashing, access control, offline and online cracking (John, Hashcat, Hydra) |
| 09 | [Software Hacking — Buffer Overflow](lectures/lecture-09-software-hacking-buffer-overflow.pdf) | Memory layout, stack-based buffer overflows, exploit development fundamentals |
| 10 | [Web Application Hacking](lectures/lecture-10-web-application-hacking.pdf) | OWASP Top 10, SQL injection, XSS, CSRF, file inclusion/upload, DVWA |
| 11 | [Linux Privilege Escalation](lectures/lecture-11-linux-privilege-escalation.pdf) | Enumeration, SUID/sudo, cron, kernel and service misconfigurations |
| 12 | [Active Directory Basics](lectures/lecture-12-active-directory-basics.pdf) | AD structure, enumeration, common attack paths |
| 13 | [Security Operations Centre (SOC)](lectures/lecture-13-security-operations-center.pdf) | Blue-team perspective, monitoring, detection, incident response |
| 14 | [Introduction to Wi-Fi Hacking](lectures/lecture-14-introduction-to-wifi-hacking.pdf) | 802.11 security, WPA handshake capture and cracking, wireless recon |

## Labs

**[`labs/lab-manual.pdf`](labs/lab-manual.pdf)** is the complete course lab manual (68 pages,
14 experiments) — the primary hands-on document, covering Kali Linux, footprinting and
reconnaissance, scanning, enumeration, vulnerability assessment, Windows exploitation,
privilege escalation, password cracking, and web attacks (DVWA). It was prepared by the lab
engineers under my supervision; it draws on third-party lab courseware (see the licence note).

Alongside the manual, the following standalone worksheets go deeper on specific sessions. They
are designed to run against local, deliberately vulnerable virtual machines (Metasploitable 2,
a Windows XP VM, and purpose-built CTF targets) inside an isolated lab network.

| # | Lab | Focus |
|---|-----|-------|
| 01 | [Linux for Hackers](labs/lab-01-linux-for-hackers.pdf) | Practical Linux for offensive security — the shell, filesystem, and core tooling |
| 02 | [Vulnerability Assessment (Metasploitable)](labs/lab-02-vulnerability-assessment-metasploitable.pdf) | Nmap vulnerability scripts, Nessus/OpenVAS, exploiting the vsftpd 2.3.4 backdoor |
| 03 | [Exploit Windows XP with Metasploit](labs/lab-03-exploit-windows-xp-with-metasploit.pdf) | msfconsole fundamentals and a guided Windows exploitation walkthrough |
| 04 | [Linux Privilege Escalation (Tomcat)](labs/lab-04-linux-privilege-escalation-tomcat.pdf) | Enumerating and exploiting an Apache Tomcat host, then escalating privileges |
| 05 | [Final CTF Lab](labs/lab-05-final-ctf-lab.pdf) | An open-ended, flag-based assessment of a vulnerable server with a full report deliverable |

## Assignments

Organised by semester, since the assignments were revised each year.

**Spring 2024**
- **[Assignment 1 — OSINT and Reconnaissance](assignments/spring-2024/assignment-1-osint-and-reconnaissance.pdf):** footprint a chosen target organisation using OSINT techniques.
- **[Assignment 2 — Anonymity, MAC and VPN](assignments/spring-2024/assignment-2-anonymity-mac-and-vpn.pdf):** MAC spoofing and randomisation, building a cloud VPN, SSH tunnelling.
- **[Assignment 3 — DVWA Web Exploitation](assignments/spring-2024/assignment-3-dvwa-web-exploitation.pdf):** exploit brute-force, CSRF, file inclusion, SQLi, XSS, and file upload on DVWA; `ffuf` directory/VHOST discovery.
- **[Complex Engineering Problem (CEP)](assignments/spring-2024/complex-engineering-problem.pdf):** a full penetration test of a bug-bounty target with a professional report.

**Spring 2025**
- **[Assignment 1 — OSINT and Reconnaissance](assignments/spring-2025/assignment-1-osint-and-reconnaissance.pdf):** footprinting a target (as 2024, updated dates).
- **[Assignment 2 — Phishing and Browser Exploitation](assignments/spring-2025/assignment-2-phishing-and-browser-exploitation.pdf):** SET + BeEF against a self-hosted cloned site on a free domain.
- **[Assignment 3 — Email Spoofing and DNS Security](assignments/spring-2025/assignment-3-email-spoofing-and-dns-security.pdf):** analyse SPF/DKIM/DMARC posture of Pakistani domains and test spoofing (group work).
- **[Complex Engineering Problem (CEP)](assignments/spring-2025/complex-engineering-problem.pdf):** penetration test of a bug-bounty target with a report.

**Spring 2026**
- **[Assignment 1 — Vulnerability Analysis and OSINT](assignments/spring-2026/assignment-1-vulnerability-analysis-and-osint.pdf):** research a disclosed CVE and apply recon/OSINT and privacy-defence analysis.
- **[Assignment 2 — DVWA and ffuf](assignments/spring-2026/assignment-2-dvwa-and-ffuf.pdf):** DVWA exploitation plus the TryHackMe `ffuf` room.
- **[Assignment 3 — Agentic OSINT Workflows](assignments/spring-2026/assignment-3-agentic-osint-workflows.pdf):** compare an autonomous agent framework against conversational LLMs for intelligence gathering.
- **[Complex Engineering Problem (CEP)](assignments/spring-2026/complex-engineering-problem.pdf):** penetration test of a bug-bounty target, extended with an autonomous-agent assessment phase.

## Quizzes

**Spring 2024** — [Quiz 1 (OSINT)](quizzes/spring-2024/quiz-1-osint.pdf),
[Quiz 2 (MAC randomisation)](quizzes/spring-2024/quiz-2-mac-randomization.pdf),
[Quiz 3 (penetration-testing two provided VMs)](quizzes/spring-2024/quiz-3-penetration-testing-vms.pdf).

**Spring 2025** — [Quiz 1 (OSINT)](quizzes/spring-2025/quiz-1-osint.pdf) and a
[make-up OSINT quiz](quizzes/spring-2025/quiz-1-makeup-osint.pdf), a
[penetration-testing VM quiz](quizzes/spring-2025/quiz-penetration-testing-vms.pdf), and a
[password-cracking quiz](quizzes/spring-2025/quiz-password-cracking.pdf). The password-cracking quiz
ships with two practice hash files in
[`quizzes/spring-2025/files/`](quizzes/spring-2025/files) — identify the algorithms and crack what you can.

**Spring 2026** — [Quiz 1 (OSINT + TryHackMe Blue)](quizzes/spring-2026/quiz-1-osint-and-tryhackme.pdf),
[Quiz 2 (CSRF tokens and brute-force defences on DVWA)](quizzes/spring-2026/quiz-2-csrf-and-brute-forcing.pdf),
[Quiz 3 (manual vs. agentic testing + a TryHackMe machine)](quizzes/spring-2026/quiz-3-manual-vs-agentic-testing.pdf).

## Suggested study path

1. Read the **[course handout](course-handout.pdf)** for the syllabus and grading.
2. Work through the **lectures** in order (01 → 14) — they follow the pentest lifecycle.
3. After each block of lectures, do the matching **lab** on isolated VMs.
4. Use the **assignments and quizzes** to test yourself; the CEP ties everything together into one engagement.

## Tools used in the course

Kali Linux · Nmap / Zenmap · Nessus · OpenVAS · Metasploit · Burp Suite · John the Ripper ·
Hashcat · Hydra · Wireshark · Recon-ng · theHarvester · Maltego · Shodan / Censys ·
Social-Engineer Toolkit (SET) · BeEF · DVWA · Metasploitable 2 · TryHackMe · VirtualBox / VMware.

## Books and resources

Recommended reading referenced in the handout:

- Phillip L. Wylie & Kim Crawley — *The Pentester Blueprint: Starting a Career as an Ethical Hacker* (2020)
- Peter Kim — *The Hacker Playbook* (2015)
- Patrick Engebretson — *The Basics of Hacking and Penetration Testing*, 2nd ed. (2013)
- Raymond Deep — *Hacking with Kali Linux* (2019)
- Michael T. Simpson & Nicholas Antill — *Hands-On Ethical Hacking and Network Defense*, 3rd ed. (2016)

## Responsible use

This material teaches offensive security techniques **for defensive, educational, and
authorised-testing purposes only**. Everything here was designed for a controlled university
lab using deliberately vulnerable, authorised targets.

Only use these techniques against systems you own or have **explicit, written permission** to
test. Practise on intentionally vulnerable environments (Metasploitable, DVWA, TryHackMe, Hack
The Box, your own VMs) or on in-scope bug-bounty programmes. Unauthorised access to computer
systems is illegal in most jurisdictions. You are responsible for your own actions.

## What is not included

To keep the repository appropriate for public release, the following are intentionally left out:

- Examination papers (midterms, finals, open-ended lab exams) and their solutions or marking keys.
- Answer keys, model solutions, and instructor marking material for assignments and quizzes.
- All student submissions, grades, marks sheets, rosters, and any personally identifying data.
- Internal continuous-quality-improvement (CQI) remedial assignments.
- Older/superseded lab documents and supplementary worksheets that reproduce third-party
  commercial courseware verbatim (the current lab manual is included; see the licence note).
- Virtual-machine images, reference books, and vendor/commercial training material (e.g. OSCP,
  SANS, and other third-party resources) used only as background references.
- Private invite/download links, target sheets, and any credentials.

## Licence and third-party material

The original course material in this repository — the slides, lab worksheets, assignment and
quiz questions I wrote — is licensed under
[**Creative Commons Attribution-NonCommercial 4.0 International (CC BY-NC 4.0)**](LICENSE).
You may share and adapt it for non-commercial purposes with attribution.

The lab manual was prepared by the lab engineers (Lab Engr. Hafiza Fareeha Jabeen and Lab
Engr. Arfeen Zahra) under my supervision, and is included here with permission. Some lecture
slides, the lab manual, and the *Linux for Hackers* lab deck include figures, screenshots,
lab exercises, command output, and concepts drawn from third parties — among them EC-Council
(CEH), Hack The Box Academy, OWASP / DVWA, TryHackMe, the OSCP/PWK syllabus, and various tool
vendors. **The CC BY-NC licence covers our own authored content only; it does not extend to
third-party material**, which remains the property of its respective owners and is included here
for educational illustration under fair-use/fair-dealing principles. If you reuse this material,
please re-verify and attribute any third-party content independently.

Suggested attribution:

> Course material from *Security Assessment and Evaluation (IS-433)* by Ammar Hassan, Military
> College of Signals (MCS), NUST, licensed under CC BY-NC 4.0.

## Contact

**Ammar Hassan** · ammar.hassan@mcs.nust.edu.pk · <https://ammarhassan.me>

Corrections and suggestions are welcome via issues or pull requests.
