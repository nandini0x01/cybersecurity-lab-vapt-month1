# 🛡️ Cybersecurity Lab: Build, Harden and Test

**Month 1 Mini-Project | Vulnerability Assessment and Penetration Testing (VAPT)**
**Author:** Nandini Mehta

A personal cybersecurity lab built with Kali Linux on VMware Workstation Pro. It covers basic system hardening, local network scanning, port investigation, logging validation and snapshot recovery.

## 🖥️ Lab Environment

| Component | Configuration |
|---|---|
| Host OS | Windows 11 |
| Hypervisor | VMware Workstation Pro |
| Guest OS | Kali Linux Rolling (x86_64) |
| CPU / RAM / Disk | 2 cores / 4 GB / 80 GB |
| Tools | Nmap, UFW, ss, systemctl, journalctl |

## 🔒 Security Hardening

| Area | Action | Result |
|---|---|---|
| Firewall | Enabled UFW | Incoming denied, outgoing allowed by default |
| Least privilege | Created standard user `labuser` | `sudo` access denied |
| Services | Disabled `smartmontools` | Startup links removed |
| Logging | Generated a test event with `logger` | Event found using `journalctl` |

## 🔍 Key Commands

```bash
sudo apt update && sudo apt full-upgrade

sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw enable
sudo ufw status verbose

sudo systemctl disable --now smartmontools

sudo nmap -sV 127.0.0.1
sudo nmap -sV -sC -p- 127.0.0.1
sudo ss -ltnp
```

## 📊 Findings

| Test | Observation |
|---|---|
| Default scan (top 1,000 TCP ports) | No open ports |
| Full TCP port scan | `1716/tcp` open, reported as `tcpwrapped` |
| Investigation with `ss` | Port belongs to `kdeconnectd` (KDE Connect) |

**Takeaway:** A default Nmap scan does not cover every port. The full scan found a listener that the default scan missed.

**Recommendation:** If KDE Connect is not needed, stop or remove it and scan again.

## 📁 Repository Structure

```text
.
├── README.md
├── cybersecurity_project.pdf
└── Evidence/
    ├── enabled-services-before.txt
    ├── running-services-before.txt
    ├── listening-ports-before.txt
    ├── firewall-status.txt
    ├── nmap-local-scan.txt
    ├── nmap-scan.txt
    └── Logging-validation.txt
```

## ♻️ Recovery

VMware snapshots were taken at the baseline and configured stages. To restore, open **Snapshot Manager**, select the snapshot and click **Go To**. A snapshot is not a replacement for a separate backup.

## 🎯 Learning Outcomes

- Building and configuring a virtual security lab
- Applying firewall rules and least privilege
- Scanning with Nmap and investigating open ports
- Collecting and documenting evidence

## ⚠️ Disclaimer

This project is for educational purposes. All testing was limited to my own virtual machine. Do not scan systems without permission.
