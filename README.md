# Security Notes

Bilingual (Thai / English) study notes from my cybersecurity training, written as I go.
Each note covers the room's key ideas, fills in gaps with extra content (marked ➕), and ends with a **Security angle** from both the attacker's and the defender's side.

## Write-ups
| Date | Topic |
|---|---|
| 2026-12-20 | [Analyzing a DNS Lookup and TCP 3-Way Handshake with Wireshark](write-ups/wireshark-dns-tcp-handshake/) |

## Contents

### TryHackMe – Pre Security path
| Date | Topic |
|---|---|
| 2026-12-01 | [Computer Fundamentals: Inside a Computer System, Computer Types, Client-Server Basics](tryhackme/2026-12-01-computer-fundamentals.md) |
| 2026-12-02 | [Computer Fundamentals: Virtualisation Basics](tryhackme/2026-12-02-computer-fundamentals.md) |
| 2026-12-03 | [Computer Fundamentals: Cloud Computing Fundamentals](tryhackme/2026-12-03-computer-fundamentals.md) |
| 2026-12-04 | [Operating Systems Basics: Introduction, Windows Basics, Linux CLI Basics](tryhackme/2026-12-04-operating-systems-basics.md) |
| 2026-12-05 | [Operating Systems Basics: Windows CLI Basics](tryhackme/2026-12-05-operating-systems-basics.md) |
| 2026-12-06 | [Operating System Security](tryhackme/2026-12-06-operating-system-security.md) |
| 2026-12-06 | [Data Representation: binary, hexadecimal, octal](tryhackme/2026-12-06-data-representation.md) |
| 2026-12-07 | [Data Encoding: ASCII, Unicode, UTF-8/16/32](tryhackme/2026-12-07-data-encoding.md) |
| 2026-12-07 | [Python: Simple Demo: variables, conditionals, loops](tryhackme/2026-12-07-python-simple-demo.md) |
| 2026-12-07 | [JavaScript: Simple Demo: const/let, input, if/else, while](tryhackme/2026-12-07-javascript-simple-demo.md) |
| 2026-12-07 | [Database SQL Basics: tables, SELECT, WHERE, ORDER BY](tryhackme/2026-12-07-database-sql-basics.md) |
| 2026-12-08 | [What is Networking?: IP vs MAC, private/public IP, IPv4 vs IPv6, MAC spoofing](tryhackme/2026-12-08-what-is-networking.md) |
| 2026-12-08 | [Intro to LAN: topologies (Star, Bus, Ring), switch vs hub vs router](tryhackme/2026-12-08-intro-to-lan.md) |
| 2026-12-09 | [OSI Model: 7 layers, encapsulation, TCP vs UDP, attacks by layer](tryhackme/2026-12-09-osi-model.md) |
| 2026-12-09 | [Packets & Frames: TCP handshake, UDP, TCP flags, common ports](tryhackme/2026-12-09-packets-and-frames.md) |
| 2026-12-09 | [Extending Your Network: port forwarding, firewalls, VPN, switches & VLAN](tryhackme/2026-12-09-extending-your-network.md) |
| 2026-12-10 | [DNS in Detail: making a request — cache, recursive, root, TLD, authoritative, TTL](tryhackme/2026-12-10-dns-in-detail.md) |
| 2026-12-10 | [HTTP in Detail: URL parts, requests & responses, headers](tryhackme/2026-12-10-http-in-detail.md) |
| 2026-12-13 | [How Websites Work: front/back end, HTML, JavaScript, Sensitive Data Exposure, HTML Injection](tryhackme/2026-12-13-how-websites-work.md) |
| 2026-12-13 | [Putting It All Together: URL-to-page flow, load balancer, CDN, WAF, virtual hosts, static vs dynamic](tryhackme/2026-12-13-putting-it-all-together.md) |
| 2026-12-14 | [The CIA Triad: confidentiality, integrity, availability, DAD triad, impact in reports](tryhackme/2026-12-14-cia-triad.md) |
| 2026-12-15 | [Cryptography Concepts: plaintext/ciphertext/key, Caesar cipher, ROT13, symmetric encryption, key distribution](tryhackme/2026-12-15-cryptography-concepts.md) |
| 2026-12-15 | [Become a Hacker: proactive security, pentest vs red team, scope, Gobuster, dictionary attack](tryhackme/2026-12-15-become-a-hacker.md) |
| 2026-12-15 | [Become a Defender: Blue Team, visibility, prevent/detect/mitigate, defense in depth, SOC/Threat Intel/DFIR](tryhackme/2026-12-15-become-a-defender.md) |

### TryHackMe – after Pre Security
| Date | Topic |
|---|---|
| 2026-12-16 | [Search Skills: official docs first, man pages, netcat basics](tryhackme/2026-12-16-search-skills.md) |
| 2026-12-16 | [Linux Fundamentals Part 1: terminal vs shell, prompt, whoami, id, echo, quotes, shortcuts](tryhackme/2026-12-16-linux-fundamentals-1.md) |
| 2026-12-16 | [Linux Fundamentals Part 2: SSH, flags, touch/mkdir/cp/mv/rm, permissions, su vs sudo, common directories](tryhackme/2026-12-16-linux-fundamentals-2.md) |
| 2026-12-16 | [Linux Fundamentals Part 3: nano/vim, wget/scp/http.server, processes & systemctl, cron, apt, logs](tryhackme/2026-12-16-linux-fundamentals-3.md) |
| 2026-12-17 | [Windows Fundamentals Part 1: editions, desktop, NTFS & permissions, ADS, System32, users & groups, UAC, Task Manager](tryhackme/2026-12-17-windows-fundamentals-1.md) |
| 2026-12-20 | [Windows Fundamentals Part 2: MSConfig, UAC levels, Computer Management, msinfo32, resmon, cmd, Registry](tryhackme/2026-12-20-windows-fundamentals-2.md) |
| 2026-12-20 | [Windows Fundamentals Part 3: Windows Update, Defender antivirus, firewall profiles, SmartScreen, TPM, BitLocker, VSS](tryhackme/2026-12-20-windows-fundamentals-3.md) |
| 2026-12-23 | [Active Directory Basics: domains, OUs vs groups, delegation, GPO & SYSVOL, Kerberos vs NetNTLM, trees, forests, trusts](tryhackme/2026-12-23-active-directory-basics.md) |

### OverTheWire
- [Bandit](overthewire/bandit.md): Linux commands I learned, grouped by topic (no level solutions, per OverTheWire rules)

## Rules I follow
- Level passwords and flags are never published.
- Techniques are practised only in labs and on platforms that allow it (TryHackMe, OverTheWire, Hack The Box, PortSwigger).

Profile: [TryHackMe](https://tryhackme.com/p/apisitnice731) · [GitHub](https://github.com/woomn)
