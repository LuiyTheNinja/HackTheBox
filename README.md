<div align="center">

<!-- Header Banner / Logo -->
<img src="https://shields.io" alt="HackTheBox Banner" height="45"/>

<br><br>

<!-- Dynamic Repo & Focus Badges -->
![Focus](https://shields.io)
![Academy](https://shields.io)
![Custom Boxes](https://shields.io)
![Custom Tools](https://shields.io)
![License](https://shields.io)

<br>

**A centralized offensive security portfolio documenting Hack The Box walkthroughs, custom-engineered vulnerable lab environments ("boxes"), and purpose-built reconnaissance/exploitation tooling.**

</div>

---

## 📊 Live Hack The Box Activity & Stats

<div align="center">

<!-- Live HTB Profile Card (Replace <YOUR_HTB_USER_ID> with your numeric HTB Profile ID) -->
<a href="https://app.hackthebox.com/public/users/<YOUR_HTB_USER_ID>">
  <img src="https://htbbadge.tech<YOUR_HTB_USER_ID>" alt="Hack The Box Stats" />
</a>

<br>

<!-- Progress Trackers (Update numbers manually or via GitHub Actions) -->
![Modules Completed](https://shields.io)
![Machines Pwned](https://shields.io)
![Challenges Solved](https://shields.io)

</div>

> **Disclaimer & Ethical Use Policy:** All custom boxes, scripts, and walkthroughs in this repository are strictly for educational purposes and authorized security testing. In compliance with Hack The Box's Terms of Service, all flags, dynamic target IPs, and sensitive credentials are redacted, and writeups for active machines or non-retired challenges remain private until retirement.

---

## 🛠️ Tech Stack & Arsenal

<div align="center">

![Python](https://shields.io)
![Bash](https://shields.io)
![Linux](https://shields.io)
![Kali](https://shields.io)
![Docker](https://shields.io)
![Wireshark](https://shields.io)
![Git](https://shields.io)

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
├── tooling/                  # Custom Python/Bash scripts for recon, scanning & exploitation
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
| **Getting Started** | Section 844 | Linux PrivEsc (`sudo -l`, Exposed `id_rsa`) | ![Completed](https://shields.io) | [View](./writeups/academy/getting-started/844-privilege-escalation.md) |
| *Next Module* | *Section —* | *Enumeration / Web / Active Directory* | ![In Progress](https://shields.io) | *Coming Soon* |

### 🖥️ Retired Machines

| Machine | OS | Difficulty | Attack Vector / Key Techniques | Writeup |
| :--- | :---: | :---: | :--- | :--- |
| *Machine Name* | ![Linux](https://shields.io) | ![Easy](https://shields.io) | *e.g., LFI → Credential Harvesting → SUID Binary* | *Coming Soon* |

---

## 📦 Custom Boxes & Lab Builds

Self-engineered vulnerable environments built to practice specific attack chains, privilege escalation vectors, and defensive detections.

| Box Name | Stack | Difficulty | Focus / Attack Chain | Source & Walkthrough |
| :--- | :---: | :---: | :--- | :--- |
| *Box Name* | ![Docker](https://shields.io) | ![Easy](https://shields.io) | *e.g., Misconfigured API → SSH Key Leak → Sudo Escape* | *Coming Soon* |

---

## 🛠️ Custom Tooling & Scripts

Custom scripts developed to automate reconnaissance, service fingerprinting, vulnerability checks, and post-exploitation workflows.

| Tool / Script | Language | Category | Description | Link |
| :--- | :---: | :---: | :--- | :--- |
| *Tool Name* | ![Python](https://shields.io) | Recon | *Brief summary of what the script automates* | *Coming Soon* |

---

## 🔍 Methodology & Standards

* **Writeups:** Follow a repeatable penetration testing lifecycle (*Reconnaissance → Vulnerability Analysis → Exploitation → Privilege Escalation → Remediation*).
* **Custom Boxes:** Include reproducible build instructions (`Dockerfile` / provisioning scripts), intended attack paths, and defensive hardening guides.
* **Tooling:** Built with clean CLI arguments, error handling, and modular outputs (`JSON`/`CSV`/stdout) for integration into larger workflows.
