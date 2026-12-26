# Cybersecurity Labs

My write-ups for the hands-on labs of a university cybersecurity course.

Most labs follow the same loop: **attack a system, understand why it worked, fix it, then replay the attack to prove the fix holds.**

> [!WARNING]
> Everything here was done on deliberately vulnerable machines running locally in Docker containers or virtual machines. All names, accounts, passwords and bank details in the screenshots are fictional lab data. Never use these techniques on a system without written authorisation.

## Credits

These labs were designed by **Pr. Mohammed NASRI** for the course
*Introduction à la Sécurité des Systèmes (GI2)*.
Original instructions and starter code:
[nasri-lab/introduction-cybersecurity](https://github.com/nasri-lab/introduction-cybersecurity)

This repository contains my own write-ups, results and fixes.

## Labs

| Lab | Topic | What I did | Tools |
|---|---|---|---|
| [1](lab01-security-models/README.md) | Formal security models | Implemented Bell-LaPadula and Biba in a document app | PHP, MySQL |
| [2](lab02-access-control/README.md) | Access control | Layered DAC, MAC, RBAC and ABAC in the same app | PHP, MySQL |
| [3 & 4](lab03-04-linux-hardening/README.md) | Linux audit and hardening | Scanned and brute-forced Metasploitable 2, then hardened it | Nmap, Hydra, Lynis, iptables |
| [5](lab05-password-storage/README.md) | Password storage | Cracked fast hashes, measured slow ones, built an Argon2id login | Hashcat, John, Python |
| [6](lab06-iam-sso/README.md) | Identity and SSO | Moved three apps from local accounts to Keycloak and LDAP | Keycloak, OpenLDAP, Docker |
| [7](lab07-network-security/README.md) | Network security | Sniffing, ARP spoofing and SYN flood, then seven defences | Wireshark, Suricata, WireGuard, iptables |
| [9](lab09-web-attacks/README.md) | Web attacks | SQL injection, XSS, command injection and brute force, then fixes | PHP, MySQL, Python |
| [10](lab10-owasp-top10/README.md) | OWASP Top 10 | Exploited and fixed A01, A05, A08 and A10 in the source code | PHP, Apache |

The course repository has no lab 8.

## What I took away

- **Keep code and data apart.** SQL injection, command injection and XSS all come from input being interpreted as code.
- **Being logged in is not being authorised.** Ownership and role must be checked on the server for every request.
- **No single defence is enough.** Each layer covers a limit of another: a VPN hides traffic, but static ARP is what stops the interception.
- **A fix is only finished once the attack has been replayed.** Caches, sessions and restarts can keep the old behaviour alive.

## About this repository

- Each lab page links to its original instructions. The lab files themselves are not copied here.
- Screenshots are in French because the lab applications are. Private keys, tokens and local usernames have been left out.
- Where a result was partial or not demonstrated, the page says so.

**Author:** Viora
