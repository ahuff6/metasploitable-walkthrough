# metasploitable-walkthrough
A hands-on cybersecurity lab I built to learn penetration testing. A full attack chain against Metasploitable using Kali Linux, nmap, Metasploit, and John the Ripper.

## Overview
A full attack chain against Metasploitable 2, from reconnaissance to root access and password cracking:

1. **Reconnaissance** - discover open ports and services
2. **Exploitation** - abuse a vulnerable service to get a shell
3. **Post-exploitation** - extract credentials as root
4. **Password cracking** - recover plaintext passwords from hashes

## Lab Setup

| Component | Details |
|-----------|---------|
| Hypervisor | Oracle VirtualBox 7.2 |
| Attacker | Kali Linux — 192.168.190.3 |
| Target | Metasploitable 2 — 192.168.190.4 |
| Network | VirtualBox Host-Only (isolated) |

## Step 1 - Reconnaissance (nmap)

```bash
nmap -sV 192.168.190.4
```

![nmap scan]
