# Chapter 5 - Enumeration

**Course:** IKB21403 - Vulnerability Analysis  
**Student:** [Add your name]  
**Class:** [Add your class]  
**Submission:** Chapter 5 - Enumeration

This repository contains a technical report and screenshot evidence for ten selected enumeration challenges using a Kali attacker VM and a Metasploitable 2 victim VM.

## Table of Contents

1. [Lab Environment](#1-lab-environment)
2. [Selected Challenges](#2-selected-challenges)
3. [Evidence Screenshots](#3-evidence-screenshots)
4. [Supplemental Full TCP Inventory](#4-supplemental-full-tcp-inventory)
5. [Findings Summary](#5-findings-summary)
6. [Interpretation and Analysis](#6-interpretation-and-analysis)
7. [Additional Checks and Limitations](#7-additional-checks-and-limitations)
8. [Files and References](#8-files-and-references)

## 1. Lab Environment

| Item | Value |
|---|---|
| Attacker | Kali Linux in Oracle VirtualBox, `192.168.56.102` |
| Target | Metasploitable 2, `192.168.56.101` |
| Virtual network | VirtualBox host-only adapter |
| Nmap | 7.95 |
| Assessment date shown in terminal captures | 15 December 2026 |

All active scans documented here were directed at the lab VM on the host-only network. No public or third-party target was scanned. The report uses the observed outputs in the screenshots; OS and service version results are scanner fingerprints and may be estimates.

## 2. Selected Challenges

The lab asks for a report on at least ten challenges. This report covers the ten selected below. The complete PDF report is in [`files/C5-Enumeration-Technical-Report.pdf`](files/C5-Enumeration-Technical-Report.pdf).

| Challenge | Observed result |
|---|---|
| 2 - Fast Nmap Scan | 18 common TCP ports open; major services included FTP, SSH, SMTP, DNS, HTTP, SMB, NFS, MySQL, and PostgreSQL. |
| 10 - Anonymous FTP Login | Anonymous login succeeded; the listing was empty. |
| 11 - SMB NSE Enumeration | Samba 3.0.20-Debian; host METASPLOITABLE; domain localdomain; user accounts enumerated. |
| 12 - Enum4linux | SMB shares, users, and groups returned; `tmp` was listable, while several other shares were denied/unavailable. |
| 13 - NFS Exports | `/` exported to `*`. |
| 16 - Version Detection | Service banners included vsftpd 2.3.4, OpenSSH 4.7p1, Apache 2.2.8, Samba 3.x-4.x, MySQL 5.0.51a, and PostgreSQL 8.3.0-8.3.7. |
| 17 - OS Detection | Linux; Nmap estimated kernel 2.6.9-2.6.33. |
| 19 - RPC Info | Portmapper, NFS, mountd, status, and nlockmgr appeared in the RPC map. |
| 24 - Wireshark OS Detection | Target SYN/ACK captured; TTL 64 and TCP window 5840 were consistent with Linux. |
| 27 - IPv6 Discovery | Link-local IPv6 responded; ports 22, 53, 2121, and 5432 were open; Linux OS estimate. |

## 3. Evidence Screenshots

### Challenge 2 - Fast Nmap Scan

Command: `nmap -F 192.168.56.101`

![Fast Nmap scan](images/C02-fast-nmap.png)

### Challenge 10 - Anonymous FTP Login

Anonymous login succeeded. The listing returned no entries.

![Anonymous FTP login](images/C10-anonymous-ftp-login.png)

![Empty FTP listing](images/C10-ftp-directory-listing.png)

### Challenge 11 - SMB NSE Enumeration

Commands: `nmap --script smb-os-discovery -p445 192.168.56.101` and `nmap --script smb-enum-users -p445 192.168.56.101`.

The OS-discovery capture preserves a stray-hyphen warning from command entry; Nmap still returned the script results. The user enumeration capture is from the corrected command.

![SMB OS discovery](images/C11-smb-os-discovery.png)

![SMB user enumeration](images/C11-smb-enum-users.png)

### Challenge 12 - Enum4linux

![Enum4linux share enumeration](images/C12-enum4linux-shares.png)

![Enum4linux user and group enumeration](images/C12-enum4linux-users-groups.png)

### Challenge 13 - NFS Exports

![NFS export listing](images/C13-nfs-exports.png)

### Challenge 16 - Version Detection

![Nmap version detection](images/C16-version-detection.png)

### Challenge 17 - OS Detection

![Nmap OS detection](images/C17-os-detection.png)

### Challenge 19 - RPC Info

![RPC program listing](images/C19-rpcinfo.png)

### Challenge 24 - Wireshark OS Detection

![Filtered TCP handshake](images/C24-wireshark-filtered-handshake.png)

![SYN ACK packet details](images/C24-wireshark-synack-details.png)

### Challenge 27 - IPv6 Discovery

![IPv6 scan](images/C27-ipv6-discovery.png)

## 4. Supplemental Full TCP Inventory

The final all-TCP-port scan is included as supporting context. It found 30 open TCP ports and estimated Linux kernel 2.6.9-2.6.33. This is supplemental evidence and is not counted as one of the ten selected challenges.

![Supplemental final full TCP port scan](images/C30-full-port-scan-supplement.png)

## 5. Findings Summary

| Finding | Evidence | Interpretation |
|---|---|---|
| The target exposed many legacy services | Challenges 2, 16, and supplemental all-port scan | Keep the inventory scoped to the host-only lab and verify service versions before drawing vulnerability conclusions. |
| Anonymous FTP login was accepted, with an empty listing | Challenge 10 | Anonymous access was confirmed; no files or directories were listed. |
| SMB exposed host, account, share, and group information | Challenges 11 and 12 | Enumeration returned useful system and share details; several share mappings were denied. |
| NFS listed `/` for client pattern `*` | Challenge 13 | Broad export scope was observed; the listing alone does not prove file read/write access. |
| Linux fingerprints were consistent across packet and Nmap results; IPv6 services responded | Challenges 24 and 27 | TTL/window and OS-detection values are indicators, not definitive OS proof. |

## 6. Interpretation and Analysis

The strongest confirmed results were service exposure, anonymous FTP authentication, SMB information disclosure, the NFS export listing, RPC registrations, and IPv6 reachability. The scan results describe what the tools observed on this lab image; they do not establish that each service is exploitable.

Several examples in the handout were not present on this VM. SNMP, LDAP, and NTP returned no service data, DNS queries and zone transfer were unsuccessful, and the SMTP and IKE results were inconclusive or negative. The report keeps these outcomes separate from the successful enumeration findings.

## 7. Additional Checks and Limitations

- Nmap OS and service-version detections are estimates based on network responses.
- NFS reported `/` exported to `*`; this listing alone does not establish read/write access to all files.
- The selected ten challenges do not claim that every expected service in the handout was available.
- Other checks also recorded NetBIOS host/workgroup information (Challenge 1), TTL 64 (Challenge 5), and a correlation table from multiple sources (Challenge 22). The full TCP inventory is included as supplementary evidence for Challenge 30.
- In the wider lab walkthrough, SNMP, LDAP, and NTP checks did not return service data; DNS queries returned `SERVFAIL` or a failed transfer; SMTP user enumeration was inconclusive. These results were not substituted with the handout's example findings.
- Challenge 26's full profile was only partially assembled: the available service results are summarized, but not every expected section has independent screenshot evidence because several services were unavailable.

## 8. Files and References

- [`files/C5-Enumeration-Technical-Report.pdf`](files/C5-Enumeration-Technical-Report.pdf) - formatted report with evidence screenshots.
- `images/` - original terminal and Wireshark screenshots, copied from the lab session.

### References

- [Nmap Reference Guide](https://nmap.org/book/man.html)
- [Wireshark User's Guide](https://www.wireshark.org/docs/wsug_html_chunked/)
- [Metasploitable 2 on VulnHub](https://www.vulnhub.com/entry/metasploitable-2,29/)

