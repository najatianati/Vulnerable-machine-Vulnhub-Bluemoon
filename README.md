# Lab 2: System Hacking Report — Bluemoon (2021)

**Course:** IKB21403 Vulnerability Analysis  
**Target Machine:** Bluemoon (2021) — Debian GNU/Linux 10.8 (Buster)  
**Student:** Najati Anati Binti Mohd Yunus (`5222610054`) (`L01_B02`)
**Status:** Completed  

---

## Overview

This repository contains the system hacking documentation for the **Bluemoon (2021)** vulnerable virtual machine conducted using **Kali Linux** inside an isolated **Oracle VirtualBox** Host-Only network. The practical exercise covers environment configuration, reconnaissance and enumeration, credential discovery and initial access, privilege escalation, maintaining access, and covering tracks.

---

## Lab Environment & Network Setup

| Component | Details |
|---|---|
| **Host Operating System** | Windows |
| **Virtualization Platform** | Oracle VirtualBox 7.2.22 |
| **Attacker Machine** | Kali Linux (`192.168.44.100`) |
| **Target Machine** | Bluemoon (2021) (`192.168.44.101`) |
| **Network Mode** | Host-Only Adapter (`192.168.44.0/24`) |
| **Tools Used** | Nmap, Gobuster, FTP client, Hydra, SSH client, Docker, `chroot` |

---

## System Hacking Stages & Key Findings

1. **Reconnaissance & Scanning:** Identified open ports `21` (FTP), `22` (SSH), and `80` (HTTP) using Nmap, inspected HTTP headers and `/hidden_text` via Gobuster, and extracted FTP credentials (`userftp`) from the hidden QR code image.
2. **Gaining Access:** Connected to FTP to retrieve `information.txt` and `p_lists.txt`, used Hydra to identify the `robin` SSH password, and logged in via SSH as `robin`.
3. **Privilege Escalation:** Found `sudo` permission allowing `robin` to run `/home/robin/project/feedback.sh` as `jerry` (`NOPASSWD`) and abused command execution (`$feedback`) to run commands as `jerry` (a member of the `docker` group).
4. **Docker & Chroot Root Access:** Found existing Alpine container `suspicious_lamport` (`21474b9931f0`) with a read-write bind mount (`/` mounted at `/mnt`), confirmed root access inside the container and via `chroot /mnt /bin/bash`, and retrieved both `user2.txt` and `/root/root.txt`.
5. **Maintaining Access & Covering Tracks:** Verified existing SSH access as `robin` without installing backdoors or persistence mechanisms, and left system logs and command history untouched.

---

## Full Lab 2 Report & Evidence

Read the complete step-by-step report with inline screenshots directly in Markdown:

**[Full Lab 2 Report (`Bluemoon-System-Hacking-Report_3.md`)](./Bluemoon-System-Hacking-Report_3.md)**
```
