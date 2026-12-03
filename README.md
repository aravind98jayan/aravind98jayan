# Aravind Jayan

**Aspiring Cybersecurity Professional | SOC & VAPT**

My background spans hands-on SOC training and practical penetration testing through Offenso Hackers Academy’s OCSP program. I’ve built my experience through labs on TryHackMe, Hack The Box, PortSwigger Web Security Academy, and BTLO. I use Splunk, Wazuh, Kibana/Elastic, and Microsoft Sentinel for security monitoring and log analysis, and have used CrowdStrike Falcon and Elastic Defend for endpoint monitoring, alert investigation, and incident response. My offensive security experience includes web application, network, and Active Directory penetration testing, as well as mobile security testing with Postman and Ghidra. I built StaticGuard as part of the OCSP program.

## Focus Areas

### Defensive security

**SOC operations and log analysis**

Alert triage and investigation; analysis of Windows, Linux, Sysmon, network, and authentication logs; event correlation and threat detection using Splunk, Wazuh, Microsoft Sentinel, Kibana/Elastic, and LogRhythm. Experience with IBM QRadar, alert creation, and timeline building is more limited.

**Endpoint security and incident response**

Endpoint monitoring and alert investigation using CrowdStrike Falcon and Elastic Defend. Learning SentinelOne and Microsoft Defender. Practiced incident investigation, evidence collection, and documentation; studied containment, eradication, and recovery.

**Threat hunting and intelligence**

Threat hunting, IOC enrichment, phishing analysis, and mapping suspicious activity to MITRE ATT&CK. Experience with VirusTotal, AbuseIPDB, URLScan.io, AlienVault OTX, MISP, Cisco Talos, CyberChef, and Shodan.

**Network, malware, and vulnerability analysis**

Network traffic analysis with Wireshark and tcpdump; vulnerability scanning and review using Nessus and OpenVAS. Some experience with static malware triage and sandbox analysis.

### Offensive security

**Web application and API testing**

Hands-on experience testing web applications and APIs, including authentication and session handling, access control and IDOR, SQL injection, XSS, CSRF, SSRF, path traversal, and file upload vulnerabilities. Tools include Burp Suite, OWASP ZAP, ffuf, Gobuster, Nmap, SQLmap, Nuclei, and Postman. 

**Network and Active Directory testing**

Experience with network discovery, enumeration, vulnerability assessment, and exploitation, as well as Active Directory enumeration, attack techniques, and credential testing. Tools include Nmap, Nessus, OpenVAS, Metasploit, Wireshark, tcpdump, Hydra, Netcat, BloodHound, Impacket, CrackMapExec, Mimikatz, Hashcat, and John the Ripper.

**Mobile application testing**

Experience with mobile application inspection, reverse engineering, and security testing using tools such as JADX, APKTool, Ghidra, MobSF, adb, Burp Suite, and Postman.

**Methodology and reporting**

Applied OWASP and PTES guidance in labs and OCSP coursework; wrote assessment reports documenting findings and recommendations.

## Featured Projects

**[Ryzage](https://github.com/aravind98jayan/Ryzage)**
The successor to StaticGuard: a local-first static malware triage interactive tool for Windows and Linux. It reads suspicious files without executing them and combines PE analysis, entropy, strings and IOCs, YARA and optional VirusTotal lookups into one explainable 0–100 risk score, with a PySide6 desktop dashboard and a CLI.
- Combines PE structure, entropy, strings/IOCs, YARA and MITRE ATT&CK mapping into one scored report
- Explains each finding with evidence and a plain-language "Explain this" view
- Includes a PySide6 dashboard with folder watching, scan history, quarantine and JSON/CSV/HTML export
- Optional VirusTotal hash lookup that never uploads the file itself
- CLI and watch-folder mode with JSON/CSV output and CI-friendly exit codes

**[Slatewire](https://github.com/aravind98jayan/slatewire)**
A local-first Windows desktop app that brings cybersecurity news from global sources into one dashboard. It sorts and enriches stories to help users track emerging threats, with optional AI-generated briefs.
- Aggregates live updates from 41 RSS/Atom feeds across 30 countries, including government CERTs and security research sources
- Organizes stories by severity and category, groups coverage of the same story, and displays where reports originate
- Enriches stories with CISA Known Exploited Vulnerabilities information, including ransomware links and remediation due dates
- Provides full-text search, filters, saved presets, and a local archive for notes and reviewed stories
- Offers optional Gemini-powered briefs and daily digests, plus custom feeds, notifications, and Markdown, CSV, or JSON export

**[StaticGuard](https://github.com/aravind98jayan/StaticGuard)**
A Python tool I built for static malware triage. It analyses suspicious files without executing them and gives a risk score and verdict for each file.
- Heuristic risk scoring based on multiple file parameters
- Watch-folder mode that continuously monitors a directory once started
- Desktop notification when a critical file is detected
- Supports multiple file types, with more being added
- Lightweight terminal tool with a minimal footprint



## In Progress

- **Thaalamm** - a PCAP analyzer that identifies recurring beaconing patterns in network traffic - In development
- **LogViz Suite** - personal SIEM-style tool for log collection and analysis, for single or multiple users - In development
- **PhishLens** - flags phishing and suspicious emails based on multiple parameters - In development

## Certifications

- Offenso Certified Security Professional (OCSP)
- CompTIA Security+ - Planned
- IBM Cybersecurity Analyst Professional Certificate - In progress
- Microsoft SC-200 - In progress

## Practical Experience

- Completed more than 300 rooms, labs, and machines across TryHackMe, Hack The Box, PortSwigger Web Security Academy, and BTLO.
- Completed TryHackMe SOC rooms involving alert triage, SIEM investigations, Windows and Linux logging, phishing analysis, and threat intelligence.
- Conducted a threat-hunting lab in Elastic/Kibana, using Sysmon events and KQL to investigate LOLBin activity.
- Completed web application, network, and Active Directory assessment exercises as part of OCSP coursework.
- Practiced mobile application security testing through hands-on labs and coursework.
- Worked through incident-response scenarios in labs, from alert investigation to documenting findings.
- Participated in Offenso CTF, Hackathon Monopoly, Bug Bounty Bootcamp and Hacknetics, and completed the TryHackMe holiday challenge.

## Tools and Technologies

**SIEM and monitoring:** `Splunk` `Elastic (ELK)` `Wazuh` `Microsoft Sentinel (KQL)` `Sysmon` `CrowdStrike Falcon` `IBM QRadar` `LogRhythm` `Elastic Defend`

**Threat intelligence:** `VirusTotal` `AbuseIPDB` `URLScan.io` `AlienVault OTX` `MISP` `Cisco Talos` `CyberChef` `Shodan`

**Network and vulnerability:** `Wireshark` `tcpdump` `Snort` `Nmap` `Netcat` `Nessus` `OpenVAS` `Nikto`

**Offensive:** `Kali Linux` `Burp Suite` `Metasploit` `SQLmap` `Hydra` `John the Ripper` `Hashcat` `Gobuster` `ffuf` `BloodHound` `Impacket` `CrackMapExec` `Mimikatz` `Postman` `Ghidra`

**Scripting and development:** `Python` `Bash` `PowerShell` `Git` `Docker` `Flask` `pywebview` 

**Malware Analysis:**  `YARA` `capa`

## Contact

Based in Kerala, India. Open to relocation.
[LinkedIn](https://www.linkedin.com/in/aravindjayan98)
