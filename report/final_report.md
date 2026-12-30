
# CYBERSECURITY MINI PROJECT
## Vulnerability Assessment of Metasploitable 2

**Assessment Date:** 30 December 2026  
**Target IP:** 192.168.56.101  
**Platform:** Kali Linux  
**Target Machine:** Metasploitable 2

---

## 1. Introduction

This project focuses on identifying security weaknesses in a deliberately vulnerable virtual machine using cybersecurity assessment tools.

The assessment was conducted in an isolated laboratory environment using Kali Linux as the testing machine and Metasploitable 2 as the target.

## 2. Objectives

- Perform passive reconnaissance.
- Identify the target machine.
- Discover open ports and running services.
- Identify potential vulnerabilities.
- Assess security risks.
- Recommend suitable security improvements.

## 3. Tools Used

1. Nmap – Network scanning and service detection.
2. WhatWeb – Web technology identification.
3. Nikto – Web server vulnerability assessment.
4. WHOIS – Domain registration research.
5. Dig and Nslookup – DNS information gathering.
6. Cert Spotter – Certificate transparency research.

## 4. Lab Environment

Testing machine: Kali Linux  
Target machine: Metasploitable 2  
Target IP address: 192.168.56.101

The target was accessed through an isolated host-only virtual network.

## 5. Passive Reconnaissance

Passive reconnaissance was performed on nmap.org using public information sources.

Activities included:
- WHOIS information gathering.
- DNS record lookup.
- Public search engine research.
- Certificate transparency research.

This information demonstrated how publicly available records can reveal domain and infrastructure details.

## 6. Network Scanning

Nmap was used to identify the target and its running services.

The top 1,000 TCP ports scan identified services including:

- FTP – Port 21
- SSH – Port 22
- Telnet – Port 23
- SMTP – Port 25
- HTTP – Port 80
- SMB – Port 445
- MySQL – Port 3306
- PostgreSQL – Port 5432

Service detection identified:
- vsftpd 2.3.4
- OpenSSH 4.7p1
- Apache 2.2.8
- Samba 3.0.20

The full TCP port scan did not finish because it reached the configured host timeout.

## 7. Web Server Analysis

WhatWeb identified:
- Apache 2.2.8
- PHP 5.2.4
- Ubuntu Linux
- WebDAV functionality

Nikto reported several potential weaknesses:
- Outdated Apache and PHP versions.
- Directory indexing.
- Exposed PHP information.
- Missing recommended HTTP security headers.
- HTTP TRACE method enabled.
- Exposed phpMyAdmin documentation and changelog.

## 8. Vulnerability Findings and Recommendations

### Finding 1: Anonymous FTP Login
**Severity:** Medium

Anonymous FTP login was allowed on port 21.

**Risk:** Unauthorised users may access files available through FTP.

**Recommendation:** Disable anonymous FTP access and restrict access to authorised users.

### Finding 2: Outdated Apache Version
**Severity:** High

Apache 2.2.8 was detected.

**Risk:** Outdated software may contain known security weaknesses.

**Recommendation:** Upgrade to a supported Apache version.

### Finding 3: Outdated PHP Version
**Severity:** High

PHP 5.2.4 was detected.

**Risk:** Older PHP versions may contain security vulnerabilities.

**Recommendation:** Upgrade PHP to a supported version.

### Finding 4: Directory Indexing
**Severity:** Medium

Directory indexing was reported on web directories.

**Risk:** Visitors may view directory contents and discover exposed files.

**Recommendation:** Disable directory indexing and restrict access to sensitive directories.

### Finding 5: PHP Information Exposure
**Severity:** Medium

An accessible PHP information page was detected.

**Risk:** Server configuration details may be disclosed.

**Recommendation:** Remove the PHP information page or restrict access.

## 9. Additional Observations

- HTTP TRACE was reported as enabled.
- Recommended HTTP security headers were missing.
- WebDAV functionality was detected.
- phpMyAdmin documentation and changelog files were exposed.

These observations require configuration review and verification.

## 10. Conclusion

The vulnerability assessment identified multiple security weaknesses in the Metasploitable 2 laboratory machine.

The project demonstrated the use of reconnaissance, network scanning, service detection and web vulnerability assessment tools.

Security improvements include updating outdated software, disabling unnecessary services, restricting directory access and applying secure web server configurations.

No exploitation was performed. The work was limited to reconnaissance and vulnerability assessment in an isolated laboratory environment.
