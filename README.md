# Security Lab Notes

Hands-on cybersecurity learning log: home lab builds, detection engineering, CTF write-ups, and study notes.

## About
I'm a York University student building practical blue-team skills: setting up a SOC home lab, attacking it in a controlled environment, and writing detections that catch those attacks.

## Lab Environment
| Component | Purpose | Status |
|---|---|---|
| VirtualBox (Windows host) | Hypervisor | Installed |
| Ubuntu Server VM | Wazuh SIEM manager | Planned |
| Windows VM + Sysmon | Monitored endpoint |  Planned |
| Kali Linux VM | Attack simulation | Planned |

## Repo Structure
```
security-lab-notes/
├── lab-setup/        # Step-by-step build notes and diagrams
├── detections/       # Detection rules, mapped to MITRE ATT&CK
├── ctf-writeups/     # picoCTF / TryHackMe challenge write-ups
├── notes/            # Fundamentals: networking, Linux, Security+ study
└── screenshots/      # Evidence for write-ups (sensitive info redacted)
```

## Progress Log
- **2026-12-16** — Started repo, installed VirtualBox.

## Roadmap
- [ ] Solve first 3 picoCTF challenges
- [ ] Build Ubuntu VM and install Wazuh
- [ ] Connect Windows VM with Wazuh agent + Sysmon
- [ ] Simulate attacks from Kali and write detections
- [ ] Publish write-up: "Detecting 5 Attacks with Wazuh"
- [ ] Earn CompTIA Security+

## Ethics
All testing is done only on systems I own, inside an isolated lab, or on platforms that explicitly permit it (CTFs, authorized labs).
