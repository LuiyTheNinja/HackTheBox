<div align="center">

<!-- Header Banner -->
<img src="https://shields.io" alt="HackTheBox Banner" height="45"/>

<br><br>

<!-- Clickable HTB & GitHub Profile Badges -->
<a href="https://profile.hackthebox.com/profile/01a1a7cb-8798-7187-9c45-306d3b3fa53f">
  <img src="https://shields.io" alt="HTB Profile" />
</a>
<a href="https://github.com">
  <img src="https://shields.io" alt="GitHub Profile" />
</a>
<img src="https://shields.io" alt="Focus" />

<br><br>

**A centralized offensive security portfolio by [@LuiyTheNinja](https://github.com) documenting [Hack The Box](https://profile.hackthebox.com/profile/01a1a7cb-8798-7187-9c45-306d3b3fa53f) walkthroughs, custom-engineered vulnerable lab environments ("boxes"), and purpose-built reconnaissance & exploitation tooling.**

</div>

---

## 📊 Hack The Box Activity & Repo Tracker

<div align="center">

<!-- Clickable Live Profile Portal & Repo Progress Badges -->
<a href="https://profile.hackthebox.com/profile/01a1a7cb-8798-7187-9c45-306d3b3fa53f">
  <img src="https://shields.io" alt="Verify HTB Profile" />
</a>

<br><br>

<img src="https://shields.io" alt="Academy Writeups" />
<img src="https://shields.io" alt="Machines Pwned" />
<img src="https://shields.io" alt="Custom Boxes" />
<img src="https://shields.io" alt="Custom Tools" />
<img src="https://shields.io" alt="Last Commit" />

</div>

> **Disclaimer & Ethical Use Policy:** All custom boxes, scripts, and walkthroughs in this repository are strictly for educational purposes and authorized security testing. In compliance with Hack The Box's Terms of Service, all flags, dynamic target IPs, and sensitive credentials are redacted, and writeups for active machines or non-retired challenges remain private until retirement.

---

## 🛠️ Tech Stack & Offensive Arsenal

<div align="center">

<img src="https://jsdelivr.net" width="36" height="36" alt="Python" /> &nbsp;&nbsp;
<img src="https://jsdelivr.net" width="36" height="36" alt="Rust" /> &nbsp;&nbsp;
<img src="https://jsdelivr.net" width="36" height="36" alt="C++" /> &nbsp;&nbsp;
<img src="https://jsdelivr.net" width="36" height="36" alt="Bash" /> &nbsp;&nbsp;
<img src="https://jsdelivr.net" width="36" height="36" alt="Linux" /> &nbsp;&nbsp;
<img src="https://jsdelivr.net" width="36" height="36" alt="Docker" /> &nbsp;&nbsp;
<img src="https://jsdelivr.net" width="36" height="36" alt="Proxmox" /> &nbsp;&nbsp;
<img src="https://jsdelivr.net" width="36" height="36" alt="Git" />

<br><br>

<img src="https://shields.io" alt="Parrot OS" />
<img src="https://shields.io" alt="Kali Linux" />
<img src="https://shields.io" alt="Wireshark" />
<img src="https://shields.io" alt="Nmap" />

</div>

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
| **Getting Started** | Section 844 | Linux PrivEsc (`sudo -l`, Exposed `id_rsa`) | <img src="https://shields.io" alt="Completed" /> | [View](./writeups/academy/getting-started/844-privilege-escalation.md) |
| *Next Module* | *Section —* | *Enumeration / Web / Active Directory* | <img src="https://shields.io" alt="In Progress" /> | *Coming Soon* |

### 🖥️ Retired Machines

| Machine | OS | Difficulty | Attack Vector / Key Techniques | Writeup |
| :--- | :---: | :---: | :--- | :--- |
| *Machine Name* | <img src="https://shields.io" alt="Linux" /> | <img src="https://shields.io" alt="Easy" /> | *e.g., LFI → Credential Harvesting → SUID Binary* | *Coming Soon* |

---

## 📦 Custom Boxes & Lab Builds

Self-engineered vulnerable environments built to practice specific attack chains, privilege escalation vectors, and defensive detections—modeled after segmented container/VM attack-defense lab architecture.

| Box Name | Stack | Difficulty | Focus / Attack Chain | Source & Walkthrough |
| :--- | :---: | :---: | :--- | :--- |
| *Box Name* | <img src="https://shields.io" alt="Docker" /> | <img src="https://shields.io" alt="Easy" /> | *e.g., Misconfigured API → SSH Key Leak → Sudo Escape* | *Coming Soon* |

---

## 🛠️ Custom Tooling & Scripts

Custom utilities developed to automate reconnaissance, service fingerprinting, vulnerability checks, and post-exploitation workflows.

| Tool / Script | Language | Category | Description | Link |
| :--- | :---: | :---: | :--- | :--- |
| *Tool Name* | <img src="https://shields.io" alt="Python" /> | Recon | *Brief summary of what the script automates* | *Coming Soon* |

---

## 🔍 Methodology & Standards

* **Writeups:** Follow a repeatable penetration testing lifecycle (*Reconnaissance → Vulnerability Analysis → Exploitation → Privilege Escalation → Remediation*).
* **Custom Boxes:** Include reproducible build instructions (`Dockerfile` / provisioning scripts), intended attack paths, and defensive hardening guides.
* **Tooling:** Built with clean CLI arguments, error handling, and modular outputs (`JSON`/`CSV`/stdout) for integration into larger workflows.
