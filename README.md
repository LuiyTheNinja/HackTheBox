# 🛡️ HackTheBox — Writeups, Custom Boxes & Security Tooling

[![HTB Profile](https://shields.io/badge/Hack_The_Box-LuiyTheNinja-9FEF00?style=for-the-badge&logo=hackthebox&logoColor=9FEF00&labelColor=111927)](https://hackthebox.com/profile/01a1a7cb-8798-7187-9c45-306d3b3fa53f)


> **A centralized offensive security portfolio by [@LuiyTheNinja](https://github.com) documenting [Hack The Box]([JOIN_PROFILE_BASE_AND_UUID]) walkthroughs, custom-engineered vulnerable lab environments ("boxes"), and purpose-built reconnaissance & exploitation tooling.**

---

## 📊 Hack The Box Activity & Repo Tracker

| Metric | Count / Status | Link / Notes |
| :--- | :---: | :--- |
| **HTB Profile** | `Active` | [View Live Matrix & Achievements]([JOIN_PROFILE_BASE_AND_UUID]) |
| **Academy Modules Documented** | `1` | Getting Started (Section 844) |
| **Retired Machines Pwned** | `0` | *Starting soon* |
| **Custom Boxes Engineered** | `0` | *In development* |
| **Custom Tools Published** | `0` | *In development* |

> **Disclaimer & Ethical Use Policy:** All custom boxes, scripts, and walkthroughs in this repository are strictly for educational purposes and authorized security testing. In compliance with Hack The Box's Terms of Service, all flags, dynamic target IPs, and sensitive credentials are redacted, and writeups for active machines or non-retired challenges remain private until retirement.

---

## 🛠️ Tech Stack & Offensive Arsenal

* **Languages & Scripting:** `Python` • `Rust` • `C++20` • `Bash` • `PowerShell`
* **Platforms & Hypervisors:** `Parrot OS` • `Kali Linux` • `Red Hat` • `Proxmox VE` • `Docker`
* **Recon & Packet Analysis:** `Nmap` • `Wireshark` • `ffuf` • `Gobuster` • `LinPEAS`

---

## 📁 Repository Architecture

```text
HackTheBox/
├── writeups/
│   ├── academy/              # HTB Academy module walkthroughs & skill assessments
│   │   └── getting-started/
│   │       ├── 844-privilege-escalation.md
│   │       └── assets/       # Screenshots & diagrams
│   ├── machines/             # Retired HTB machine writeups (Linux & Windows)
│   └── challenges/           # Web, Forensics, Crypto, & Reversing challenges
├── custom-boxes/             # Self-hosted vulnerable VMs, Docker labs & build scripts
│   └── box-template/         # Dockerfiles, provisioning scripts & intended solutions
├── tooling/                  # Custom Python/Bash/Rust scripts for recon & exploitation
│   ├── recon/                # Port scanners, service fingerprinters, packet sniffers
│   ├── privesc/              # Automated local enumeration & persistence helpers
│   └── utils/                # Payload generators, encoders & log parsers
└── cheatsheets/              # Reusable command references & methodology playbooks
```

---

## 📝 Writeups

### 🎓 HTB Academy Modules

| Module | Section | Topic / Techniques | Status | Writeup |
| :--- | :--- | :--- | :---: | :--- |
| **Getting Started** | Section 844 | Linux PrivEsc (`sudo -l`, Exposed `id_rsa`) | ✅ Completed | [View](./writeups/academy/getting-started/844-privilege-escalation.md) |
| *Next Module* | *Section —* | *Enumeration / Web / Active Directory* | 🔄 In Progress | *Coming Soon* |

### 🖥️ Retired Machines

| Machine | OS | Difficulty | Attack Vector / Key Techniques | Writeup |
| :--- | :---: | :---: | :--- | :--- |
| *Machine Name* | Linux | Easy | *e.g., LFI → Credential Harvesting → SUID Binary* | *Coming Soon* |

---

## 📦 Custom Boxes & Lab Builds

Self-engineered vulnerable environments built to practice specific attack chains, privilege escalation vectors, and defensive detections—modeled after segmented container/VM attack-defense lab architecture.

| Box Name | Stack | Difficulty | Focus / Attack Chain | Source & Walkthrough |
| :--- | :---: | :---: | :--- | :--- |
| *Box Name* | Docker / Proxmox | Easy | *e.g., Misconfigured API → SSH Key Leak → Sudo Escape* | *Coming Soon* |

---

## 🛠️ Custom Tooling & Scripts

Custom utilities developed to automate reconnaissance, service fingerprinting, vulnerability checks, and post-exploitation workflows.

| Tool / Script | Language | Category | Description | Link |
| :--- | :---: | :---: | :--- | :--- |
| *Tool Name* | Python | Recon | *Brief summary of what the script automates* | *Coming Soon* |

---

## 🔍 Methodology & Standards

* **Writeups:** Follow a repeatable penetration testing lifecycle (*Reconnaissance → Vulnerability Analysis → Exploitation → Privilege Escalation → Remediation*).
* **Custom Boxes:** Include reproducible build instructions (`Dockerfile` / provisioning scripts), intended attack paths, and defensive hardening guides.
* **Tooling:** Built with clean CLI arguments, error handling, and modular outputs (`JSON`/`CSV`/stdout) for integration into larger workflows.
