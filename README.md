# 🔐 Cybersecurity Internship — Task 2

Documenting my hands-on path through reconnaissance, vulnerability scanning,
packet analysis, and firewall fundamentals. Each topic has its own repo with
notes, screenshots, and exercises.

## 📚 Repositories

| Repo | Topic | Status |
|---|---|---|
| [Reconnaissance](https://github.com/mantukumar22/01-Reconn) | Passive recon (Whois, Nslookup, Google Dorking, Shodan) and active recon (ping sweep, banner grabbing) | ✅ Complete |
| [Nmap-scanning](https://github.com/mantukumar22/02-scanning-network/blob/main/05-nmap-mastery.md) | Port & service scanning, TCP/UDP scans (-sS, -sU), service version detection (-sV), OS detection (-O), scan reports | ✅ Complete |
| [Vulnerability-scanning](https://github.com/mantukumar22/02-scanning-network) | OpenVAS/Nessus Essentials setup, scanning Metasploitable2, analyzing Critical/High/Medium/Low findings | ✅ Complete |
| [Packet-analysis](https://github.com/mantukumar22/02-scanning-network) | Wireshark capture of HTTP/FTP/DNS traffic, filtering FTP credentials, SYN flood analysis with hping3 | ✅ Complete |
| [Firewall-basics](https://github.com/mantukumar22/02-scanning-network/blob/main/07-firewall-evasion.md) | iptables allow/deny rules, blocking port scan attempts | ✅ Complete |

## 🧠 What I'm Building Toward

- Practical fluency in the recon → scan → exploit → report workflow
- Ability to run and interpret vulnerability scans against a home lab
- Confidence reading and analyzing packet captures for security issues
- Basic firewall configuration and hardening skills

## 🎯 Task 2 Scope

### 1. Reconnaissance
- **Passive Recon:** Whois, Nslookup, Google Dorking, Shodan
- **Active Recon:** Ping Sweep, Banner Grabbing

### 2. Port & Service Scanning (Nmap)
- TCP & UDP Scans (`-sS`, `-sU`)
- Service Version Detection (`-sV`)
- OS Detection (`-O`)
- Create a scan report for target systems

### 3. Vulnerability Scanning
- Setup OpenVAS or Nessus Essentials
- Scan test VM (Metasploitable2)
- Analyze Vulnerability Reports (Critical / High / Medium / Low)

### 4. Packet Analysis with Wireshark
- Capture HTTP, FTP, DNS traffic
- Filter credentials from unencrypted FTP traffic
- Analyze a SYN flood attack (simulated with hping3)

### 5. Firewall Basics
- Create simple `iptables` rules (allow/deny specific ports)
- Demonstrate blocking a port scan attempt

## 🖥️ Lab Environment

- **Hypervisor:** VirtualBox
- **Attacker machine:** Kali Linux
- **Target machines:** Metasploitable2, DVWA
- **Network:** Isolated host-only adapter

> All labs run in an isolated virtual network against intentionally
> vulnerable machines I own — for educational purposes only.

## 📌 Notes

This is a living index — I update it as each topic repo grows.
