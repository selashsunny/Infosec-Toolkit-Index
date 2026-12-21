<a id="top"></a>

<div align="center">

# 🛡️ Infosec-Toolkit-Index

**A curated directory of cybersecurity, OSINT, vulnerability assessment, reverse engineering, and developer utilities.**

[![Status](https://img.shields.io/badge/Status-Active-brightgreen?style=for-the-badge)](https://github.com/selashsunny)
[![Entries](https://img.shields.io/badge/Entries-111-blue?style=for-the-badge)](#-table-of-contents)
[![Categories](https://img.shields.io/badge/Categories-13-orange?style=for-the-badge)](#-table-of-contents)
[![Purpose](https://img.shields.io/badge/Purpose-Educational%20%26%20Defensive-red?style=for-the-badge)](#-disclaimer)

[📚 Categories](#-table-of-contents) · [🚨 Disclaimer](#-disclaimer) · [🚦 Legend](#-legend) · [👤 Maintainer](https://github.com/selashsunny)

</div>

---

## 🚨 Disclaimer

> [!WARNING]
> This documentation is maintained strictly for **educational reference, authorized security testing, and defensive research**. Obtain explicit written permission before assessing any system or network you do not own. Several repositories listed below are dual-use or offensive security tools that should only be studied in isolated lab environments.

---

## 🚦 Legend

| Icon | Meaning |
| :---: | :--- |
| 🔴 | **High risk / abuse potential.** Awareness or isolated-lab study only. |
| 🟡 | **Legacy, archived or unmaintained.** May no longer work. |
| 📖 | Read-only reference; nothing to install. |


---

## 📚 Table of Contents

| # | Category | # | Category |
| :-: | :--- | :-: | :--- |
| 1 | [🌐 Websites & Non-GitHub References](#-websites--non-github-references) | 8 | [💥 Stress Testing & Denial of Service (DoS)](#-stress-testing--denial-of-service-dos) |
| 2 | [🔍 Reconnaissance & OSINT](#-reconnaissance--osint) | 9 | [🧬 Reverse Engineering, Forensics & CTFs](#-reverse-engineering-forensics--ctfs) |
| 3 | [🧪 Vulnerability Scanning & Enumeration](#-vulnerability-scanning--enumeration) | 10 | [🎯 Vulnerable Labs & Training Environments](#-vulnerable-labs--training-environments) |
| 4 | [🔐 Privilege Escalation & Post-Exploitation](#-privilege-escalation--post-exploitation) | 11 | [🧰 Toolkits, Frameworks & Reference Lists](#-toolkits-frameworks--reference-lists) |
| 5 | [🎣 Phishing, Social Engineering & Credential Testing](#-phishing-social-engineering--credential-testing) | 12 | [🤖 AI & Uncensored LLM References](#-ai--uncensored-llm-references) |
| 6 | [📡 Wireless & Network Security](#-wireless--network-security) | 13 | [🔧 General Utilities & Development Tools](#-general-utilities--development-tools) |
| 7 | [📱 Mobile & Android Security](#-mobile--android-security) | | |

---

## 🌐 Websites & Non-GitHub References

| Name / Link | Purpose / Definition | Setup / Access |
| :--- | :--- | :--- |
| **[Blip](https://blip.net/)** | Cross-platform peer-to-peer file transfer utility for sending large files directly between devices without cloud storage limits. | Visit the official website and download the native client for Windows, macOS, Linux, Android, or iOS. |
| **[Monarch](https://usemonarch.app/)** | Personal finance, budgeting, and net-worth tracking web/mobile platform. | Access via web browser or install the mobile application from official app stores. |
| **[jivoi's Gist](https://gist.github.com/jivoi/c354eaaf3019352ce32522f916c03d70)** | GitHub Gist reference sheet/script collection for quick command lookups or environment setup. | View or download the raw file directly from the GitHub Gist page. |
| **`ghostgpt`** | Term referring to unregulated/jailbroken AI chatbot services marketed for bypassing standard safety guardrails. | *No official open-source repository.* Referenced for threat-intelligence awareness regarding adversarial AI tooling. |
| **`wormgpt`** | Term referring to a malicious, unrestricted LLM project historically marketed on underground forums for phishing and malware drafting. | *No official open-source repository.* Referenced for defensive research and AI-threat awareness. |

<div align="right"><a href="#top">⬆ Back to top</a></div>

---

## 🔍 Reconnaissance & OSINT

| Tool / Repository | Purpose | Status / Notes |
| :--- | :--- | :--- |
| **[Sherlock](https://github.com/sherlock-project/sherlock)** | Hunts down social media accounts by username across hundreds of social networks. | Active Python CLI |
| **[PhoneInfoga](https://github.com/sundowndev/phoneinfoga)** | OSINT framework for scanning and gathering public information on international phone numbers. | Active Go / Docker |
| **[UserRecon](https://github.com/issamelferkh/userrecon)** 🟡 | Shell script to check username availability across multiple social platforms. | Legacy (Sherlock recommended) |
| **[Twint](https://github.com/twintproject/twint)** 🟡 | Legacy OSINT tool designed to scrape public tweets without using the official Twitter/X API. | Archived / Deprecated |
| **[OSIF](https://github.com/CiKu370/OSIF)** 🟡 | Open Source Information Facebook tool for querying public/friend metadata via legacy graph endpoints. | Legacy Python 2 |
| **[Th3inspector](https://github.com/Moham3dRiahi/Th3inspector)** | All-in-one Perl/CLI tool for domain WHOIS, DNS lookup, IP location, and CMS detection. | Linux / Termux |
| **[IP-Tracer](https://github.com/rajkumardusad/IP-Tracer)** | Retrieves approximate geolocation and ISP metadata for IP addresses. | Linux / Termux |
| **[Photon](https://github.com/s0md3v/Photon)** | Fast web crawler designed for OSINT that extracts URLs, emails, files, and endpoints from a target domain. | Active Python 3 |
| **[gau (GetAllUrls)](https://github.com/lc/gau)** | Fetches known URLs for a domain from AlienVault OTX, the Wayback Machine, and Common Crawl. | Active Go CLI |
| **[waybackurls](https://github.com/tomnomnom/waybackurls)** | Queries the Wayback Machine to list historical URLs for specified domains. | Active Go CLI |
| **[LazyRecon](https://github.com/nahamsec/lazyrecon)** | Automated reconnaissance pipeline script chaining subdomain discovery, port scanning, and screenshotting. | Bash Pipeline |
| **[Bug Bounty Dorks](https://github.com/sushiwushi/bug-bounty-dorks)** 📖 | Curated list of Google Dorks for identifying exposed assets, configs, and bug bounty targets. | Read-only Reference |
| **[GitTools](https://github.com/internetwache/GitTools)** | Suite of scripts for finding, downloading, and analyzing publicly exposed `.git` directories on web servers. | Python 3 / Bash |
| **[Raccoon](https://github.com/evyatarmeged/Raccoon)** | High-performance offensive security tool for reconnaissance and vulnerability discovery. | Python 3 |

<details>
<summary><b>⚡ Quick Install Commands</b></summary>

```bash
# Sherlock
git clone https://github.com/sherlock-project/sherlock.git && cd sherlock && pip install -r requirements.txt

# PhoneInfoga (Docker)
docker pull sundowndev/phoneinfoga

# Photon
git clone https://github.com/s0md3v/Photon.git && cd Photon && pip install -r requirements.txt

# gau & waybackurls (Go)
go install github.com/lc/gau/v2/cmd/gau@latest
go install github.com/tomnomnom/waybackurls@latest

# Raccoon
pip install raccoon-scanner
```

</details>

<div align="right"><a href="#top">⬆ Back to top</a></div>

---

## 🧪 Vulnerability Scanning & Enumeration

| Tool / Repository | Purpose | Status / Notes |
| :--- | :--- | :--- |
| **[RustScan](https://github.com/RustScan/RustScan)** | Modern, ultra-fast port scanner written in Rust that pipes discovered ports into Nmap. | Cargo / Docker / Homebrew |
| **[Nuclei](https://github.com/projectdiscovery/nuclei)** | Fast, template-based vulnerability scanner for web apps, APIs, networks, and cloud configs. | Active Go CLI |
| **[OpenVAS Scanner](https://github.com/greenbone/openvas-scanner)** | Full-featured open-source vulnerability scanning engine from Greenbone. | Docker / Kali `gvm` |
| **[Vulscan](https://github.com/scipag/vulscan)** | Nmap NSE script querying offline CVE databases for basic vulnerability scanning. | Nmap Script |
| **[nmap-vulners](https://github.com/vulnersCom/nmap-vulners)** | Nmap NSE script using the Vulners API to map detected service versions to known CVEs. | Nmap Script |
| **[SMBMap](https://github.com/ShawnDEvans/smbmap)** | Enumerates Samba/SMB share drives, permissions, and accessible files across a domain. | Python / `apt` |
| **[Sn1per](https://github.com/1N3/Sn1per)** | Automated penetration testing framework combining recon and vulnerability scanning modules. | Linux / Docker |
| **[evil-ssdp](https://github.com/initstring/evil-ssdp)** | Security testing utility for auditing SSDP/UPnP discovery vulnerabilities on local networks. | Python 3 (Lab Only) |
| **[Burp-Suite (Mirror)](https://github.com/SNGWN/Burp-Suite)** | Third-party mirror/wrapper repository referencing PortSwigger's Burp Suite web proxy. | **Caution:** Prefer [portswigger.net/burp](https://portswigger.net/burp) |

<details>
<summary><b>⚡ Quick Install Commands</b></summary>

```bash
# RustScan
cargo install rustscan
# or via Docker: docker pull rustscan/rustscan

# Nuclei
go install -v github.com/projectdiscovery/nuclei/v3/cmd/nuclei@latest

# OpenVAS (Debian/Kali)
sudo apt install gvm

# SMBMap
pip install smbmap
# or: sudo apt install smbmap

# Nmap NSE scripts (Vulscan & nmap-vulners)
git clone https://github.com/scipag/vulscan.git /usr/share/nmap/scripts/vulscan
git clone https://github.com/vulnersCom/nmap-vulners.git /usr/share/nmap/scripts/nmap-vulners
```

</details>

<div align="right"><a href="#top">⬆ Back to top</a></div>

---

## 🔐 Privilege Escalation & Post-Exploitation

> [!NOTE]
> Used in authorized penetration tests and blue-team audits to identify misconfigurations and harden hosts.

| Tool / Repository | Purpose | Setup / Notes |
| :--- | :--- | :--- |
| **[PEASS-ng](https://github.com/carlospolop/PEASS-ng)** | Privilege Escalation Awesome Scripts Suite (`linPEAS` / `winPEAS`) highlighting local escalation paths. | Download from GitHub Releases |
| **[winPEAS](https://github.com/carlospolop/PEASS-ng/tree/master/winPEAS)** | Windows-specific module of PEASS-ng for auditing local privilege escalation vectors. | Binary / Batch from PEASS-ng |
| **[LinEnum](https://github.com/rebootuser/LinEnum)** | Scripted local Linux enumeration and privilege escalation checks. | Download `LinEnum.sh` |
| **[linux-smart-enumeration](https://github.com/diego-treitos/linux-smart-enumeration)** | Linux enumeration tool for pentesting and CTFs with tiered verbosity levels. | Download `lse.sh` |
| **[linux-exploit-suggester](https://github.com/mzet-/linux-exploit-suggester)** | Audits Linux kernel versions and configs to suggest potential local privilege escalation exposures. | Download `linux-exploit-suggester.sh` |
| **[Seatbelt](https://github.com/GhostPack/Seatbelt)** | C# project performing security-oriented host-survey "safety checks" on Windows environments. | Build via Visual Studio / .NET SDK |
| **[Empire](https://github.com/EmpireProject/Empire)** 🟡 | Legacy PowerShell and Python post-exploitation framework. | Archived (historical/purple-team study) |
| **[SharpPack](https://github.com/mdsecactivebreach/SharpPack)** | Collection of C# utilities for authorized red-team research. | Build via Visual Studio / .NET SDK |
| **[Veil](https://github.com/Veil-Framework/Veil)** | Framework for researching payload generation and antivirus detection resilience. | Isolated lab VM only |

<div align="right"><a href="#top">⬆ Back to top</a></div>

---

## 🎣 Phishing, Social Engineering & Credential Testing

> [!IMPORTANT]
> Listed strictly for defensive awareness, security training, and authorized testing. Deployment scripts for phishing kits, credential stuffing, and bombing utilities are intentionally omitted.

| Tool / Repository | Purpose | Category / Notes |
| :--- | :--- | :--- |
| **[THC-Hydra](https://github.com/vanhauser-thc/thc-hydra)** | Fast parallelized network logon auditor supporting dozens of protocols (SSH, FTP, HTTP, etc.). | `sudo apt install hydra` (Authorized Audits) |
| **[Crunch](https://github.com/jim3ma/crunch)** | Wordlist generator creating custom permutations from defined character sets. | `sudo apt install crunch` |
| **[autocrack](https://github.com/timbo05sec/autocrack)** | Wrapper script designed to streamline password-hash auditing workflows. | Defensive study |
| **[blackeye](https://github.com/An0nUD4Y/blackeye)** 🔴 | Phishing simulation templates for social-engineering awareness. | High Risk / Lab Only |
| **[AdvPhishing](https://github.com/Ignitetch/AdvPhishing)** 🔴 | Phishing template suite demonstrating OTP/MFA interception concepts. | High Risk / Lab Only |
| **[PyPhisher](https://github.com/KasRoudra/PyPhisher)** 🔴 | Python-based phishing simulation script with template menus. | High Risk / Lab Only |
| **[nexphisher](https://github.com/htr-tech/nexphisher)** 🔴 | Automated phishing template framework for Linux/Termux. | High Risk / Lab Only |
| **[zphisher](https://github.com/htr-tech/zphisher)** 🔴 | Automated phishing simulation tool with tunneling options. | High Risk / Lab Only |
| **[Phishbait](https://github.com/Err0r-ICA/Phishbait)** 🔴 | Phishing simulation repository for defensive analysis. | High Risk / Lab Only |
| **[CamPhish](https://github.com/techchipnet/CamPhish)** 🔴 | Demonstrates browser camera-permission phishing lures. | High Risk / Lab Only |
| **[maskphish](https://github.com/jaykali/maskphish)** | Script demonstrating URL obfuscation/masking techniques used in phishing. | Awareness / URL Inspection |
| **[Bruteweb](https://github.com/Err0r-ICA/Bruteweb)** 🟡 | Web form dictionary-attack script. | Legacy / Restricted |
| **[Gemail-Hack](https://github.com/Ha3MrX/Gemail-Hack)** 🟡 | Legacy SMTP brute-force script targeting Gmail logins. | Legacy / Non-functional |
| **[InstaBrute](https://github.com/Ha3MrX/InstaBrute)** 🟡 | Legacy dictionary-attack script targeting Instagram logins. | Legacy / Non-functional |
| **[insta-hack](https://github.com/IncredibleHacker/insta-hack)** 🟡 | Community script targeting social login forms. | Legacy / Non-functional |
| **[instabrute.github.io](https://github.com/dark-player/instabrute.github.io)** 🟡 | Companion repo/page for legacy Instagram brute-force tooling. | Legacy / Non-functional |
| **[FaceBoom](https://github.com/Oseid/FaceBoom)** 🟡 | Legacy dictionary-attack script targeting Facebook logins. | Legacy / Non-functional |
| **[SocialBox-Termux](https://github.com/samsesh/SocialBox-Termux)** 🟡 | Termux wrapper bundling legacy social-media brute-force scripts. | Legacy / Non-functional |
| **[Bombers](https://github.com/bhattsameer/Bombers)** 🔴 | Collection of SMS/email flooding scripts. | Abuse Risk / Awareness Only |
| **[Beast_Bomber](https://github.com/ebankoff/Beast_Bomber)** 🔴 | Automated message-flooding script. | Abuse Risk / Awareness Only |
| **[SpamWa](https://github.com/krypton-byte/SpamWa)** 🔴 | WhatsApp OTP/message flooding script. | Abuse Risk / Awareness Only |
| **[Email-Bomber](https://github.com/mohinparamasivam/Email-Bomber)** 🔴 | Python SMTP script for sending high volumes of emails. | Abuse Risk / Awareness Only |
| **[DefGen](https://github.com/Err0r-ICA/DefGen)** | HTML defacement page generator. | Defensive Artifact Study |
| **[deface](https://github.com/ORB-HD/deface)** | Script referencing web defacement workflows. | Defensive Artifact Study |

<div align="right"><a href="#top">⬆ Back to top</a></div>

---

## 📡 Wireless & Network Security

| Tool / Repository | Purpose | Status / Notes |
| :--- | :--- | :--- |
| **[hcxtools](https://github.com/ZerBea/hcxtools)** | Captures and converts packets from wlan devices for Hashcat or John the Ripper. | `apt install hcxtools` / `make` |
| **[Fluxion](https://github.com/FluxionNetwork/fluxion)** | Security auditing and social-engineering research tool for Wi-Fi networks. | Monitor-mode VM required |
| **[Wifiphisher](https://github.com/wifiphisher/wifiphisher)** | Rogue Access Point framework for authorized red-team Wi-Fi engagements. | Python 3 / Linux |
| **[kalitorify](https://github.com/brainfucksec/kalitorify)** | Transparent proxy script using `iptables` to route Kali Linux traffic through Tor. | `sudo make install` |
| **[sshuttle](https://github.com/sshuttle/sshuttle)** | Transparent proxy server acting like a lightweight VPN over SSH. | `pip install sshuttle` |
| **[dnscat2](https://github.com/iagox86/dnscat2)** | Research tool creating an encrypted command channel over DNS (egress-filtering tests). | Build C client / Ruby server |
| **[XeroSploit](https://github.com/LionSec/xerosploit)** 🟡 | Legacy penetration testing toolkit for Man-in-the-Middle (MitM) experiments. | Unmaintained (Python 2) |

<details>
<summary><b>⚡ Quick Install Commands</b></summary>

```bash
# hcxtools
sudo apt install hcxtools

# sshuttle
pip install sshuttle

# kalitorify
git clone https://github.com/brainfucksec/kalitorify.git && cd kalitorify && sudo make install
```

</details>

<div align="right"><a href="#top">⬆ Back to top</a></div>

---

## 📱 Mobile & Android Security

| Tool / Repository | Purpose | Status / Notes |
| :--- | :--- | :--- |
| **[AhMyth-Android-RAT](https://github.com/AhMyth/AhMyth-Android-RAT)** 🔴 | Open-source Android Remote Administration Tool built with Electron for analyzing spyware behavior. | High Risk / Static Analysis |
| **[Morsmalleo/AhMyth](https://github.com/Morsmalleo/AhMyth)** 🔴 | Community fork of AhMyth Android RAT. | High Risk / Static Analysis |
| **[Evil-Droid](https://github.com/M4sc3r4n0/Evil-Droid)** 🔴 | Framework for generating and embedding test payloads into Android APKs. | High Risk / APK Hardening Study |
| **[Android-PIN-Bruteforce](https://github.com/urbanadventurer/Android-PIN-Bruteforce)** 🟡 | Hardware-assisted USB HID concept for unlocking legacy Android devices lacking lockout enforcement. | Hardware-dependent / Legacy |

<div align="right"><a href="#top">⬆ Back to top</a></div>

---

## 💥 Stress Testing & Denial of Service (DoS)

> [!CAUTION]
> Listed solely for understanding network resilience, rate-limiting, and DDoS mitigation.

| Tool / Repository | Purpose | Status / Notes |
| :--- | :--- | :--- |
| **[Slowloris](https://github.com/gkbrk/slowloris)** | Demonstrates low-bandwidth HTTP DoS by holding many connections open simultaneously. | Test reverse-proxy timeouts in labs |
| **[MHDDoS](https://github.com/MatrixTM/MHDDoS)** | Multi-protocol stress-testing script supporting various Layer 4 and Layer 7 flood methods. | WAF / DDoS defense reference |
| **[Impulse](https://github.com/LimerBoy/Impulse)** 🟡 | Multi-method DoS testing toolkit written in Python. | Legacy / Archived |
| **[DDos-Attack](https://github.com/Ha3MrX/DDos-Attack)** | Basic Python UDP/packet-sending educational script. | Traffic anomaly study |

<div align="right"><a href="#top">⬆ Back to top</a></div>

---

## 🧬 Reverse Engineering, Forensics & CTFs

| Tool / Repository | Purpose | Setup / Notes |
| :--- | :--- | :--- |
| **[PayloadsAllTheThings](https://github.com/swisskyrepo/PayloadsAllTheThings)** | Comprehensive wiki/repository of useful payloads and bypasses for web security and CTFs. | Clone or browse on GitHub |
| **[Stegsolve](https://github.com/Giotino/stegsolve)** | Java-based steganography analysis tool for inspecting color planes, bit layers, and hidden image metadata. | `java -jar stegsolve.jar` |
| **[CTF Katana](https://github.com/JohnHammond/ctf-katana)** | Command-line reference and checklist covering common tools and techniques across CTF categories. | Markdown notes on GitHub |
| **[pyinstxtractor](https://github.com/extremecoders-re/pyinstxtractor)** | Extracts contents of PyInstaller-generated Windows/Linux executables for reverse engineering. | `python pyinstxtractor.py <file>` |
| **[pycdc (Decompyle++)](https://github.com/zrax/pycdc)** | C++-based Python bytecode disassembler and decompiler supporting modern Python versions. | Build via `cmake` & `make` |
| **[UPX](https://github.com/upx/upx)** | Ultimate Packer for eXecutables — high-performance executable compressor. | `apt install upx-ucl` / `brew install upx` |
| **[Tomb](https://github.com/dyne/Tomb)** | Free and open-source Linux tool for creating encrypted, hidden storage volumes using `dm-crypt`/LUKS. | `apt install tomb` / `make` |

<details>
<summary><b>⚡ Quick Install Commands</b></summary>

```bash
# PayloadsAllTheThings
git clone https://github.com/swisskyrepo/PayloadsAllTheThings.git

# UPX
sudo apt install upx-ucl
# or macOS: brew install upx

# Tomb
sudo apt install tomb
```

</details>

<div align="right"><a href="#top">⬆ Back to top</a></div>

---

## 🎯 Vulnerable Labs & Training Environments

| Tool / Repository | Purpose | Quick Launch |
| :--- | :--- | :--- |
| **[OWASP Juice Shop](https://github.com/juice-shop/juice-shop)** | Modern, intentionally insecure web app covering the OWASP Top 10 for training and CTFs. | `docker run --rm -p 3000:3000 bkimminich/juice-shop` |
| **[DVWA (digininja)](https://github.com/digininja/DVWA)** | Classic PHP/MySQL intentionally vulnerable web app for practicing web security basics. | `docker run --rm -it -p 80:80 vulnerables/web-dvwa` |
| **[DVWA (ethicalhack3r)](https://github.com/ethicalhack3r/DVWA)** | Original/alternate repository mirror for Damn Vulnerable Web App. | Use `digininja/DVWA` for latest updates |
| **[offensive-docker](https://github.com/aaaguirrep/offensive-docker)** | Dockerfiles and containers bundling common offensive security utilities for reproducible labs. | Clone & run `docker build` |

<div align="right"><a href="#top">⬆ Back to top</a></div>

---

## 🧰 Toolkits, Frameworks & Reference Lists

| Tool / Repository | Purpose | Status / Notes |
| :--- | :--- | :--- |
| **[hackingtool](https://github.com/Z4nzu/hackingtool)** | Menu-driven CLI installer bundling various open-source security tools by category. | Inspect wrapped URLs before running |
| **[Ethical-Hacking-Tools](https://github.com/hhhrrrttt222111/Ethical-Hacking-Tools)** 📖 | Curated list linking to dozens of security and pentesting repositories. | Read-only Reference |
| **[Tool-X](https://github.com/jackind424/Tool-X)** 🟡 | Menu-based wrapper script for installing community tools on Termux/Kali. | Older / Unmaintained |
| **[hackerpro](https://github.com/jaykali/hackerpro)** 🟡 | All-in-one community tool installer script for Linux/Termux. | Older / Unmaintained |
| **[Black-Tool](https://github.com/mrprogrammer2938/Black-Tool)** 🟡 | Menu-based installer bundling various scripts. | Older / Unmaintained |
| **[lscript](https://github.com/arismelachroinos/lscript)** 🟡 | The Lazy Script — automated Kali Linux command menu wrapper. | Older / Unmaintained |
| **[cyberdoor](https://github.com/AnonymousAt3/cyberdoor)** | Community/experimental security script repository. | Review source carefully |
| **[Z-E-U-S](https://github.com/panel-zeus/Z-E-U-S)** | Community/experimental security script repository. | Review source carefully |

<div align="right"><a href="#top">⬆ Back to top</a></div>

---

## 🤖 AI & Uncensored LLM References

| Tool / Repository | Purpose | Status / Notes |
| :--- | :--- | :--- |
| **[all-uncensored-ai](https://github.com/51bodila/all-uncensored-ai)** 📖 | Aggregated index of open-weight or unrestricted AI models and community links. | Read-only Reference |
| **[FraudGPT](https://github.com/Boni92i/FraudGPT)** 🔴 | Unofficial repository referencing the "FraudGPT" dark-web LLM concept. | **Caution:** Often contains placeholder/malicious code |
| **[Hydra (Meta Research)](https://github.com/facebookresearch/hydra)** | Open-source Python framework for configuring complex ML and software applications *(unrelated to THC-Hydra)*. | `pip install hydra-core --upgrade` |

<div align="right"><a href="#top">⬆ Back to top</a></div>

---

## 🔧 General Utilities & Development Tools

| Tool / Repository | Purpose | Setup / Notes |
| :--- | :--- | :--- |
| **[cmatrix](https://github.com/abishekvashok/cmatrix)** | Displays the scrolling green "Matrix" digital rain effect in the terminal. | `apt install cmatrix` / `brew install cmatrix` |
| **[Prism Download Manager](https://github.com/FortoGraphy/prism-download-manager)** | Open-source download manager application. | GitHub Releases / Source |
| **[BoltTorrent](https://github.com/Piwqust/BoltTorrent)** | Lightweight BitTorrent client project. | GitHub Releases / Source |
| **[reims-go](https://github.com/Nwflower/reims-go)** | Go-based utility/application project. | `go build` |
| **[frame-rust](https://github.com/aliumutidiz/frame-rust)** | Rust-based framework/utility repository. | `cargo build --release` |
| **[rustyfiles](https://github.com/gelenmedya/rustyfiles)** | File management/handling utility written in Rust. | `cargo build --release` |
| **[URLCADIZ](https://github.com/PerezMascato/URLCADIZ)** | URL manipulation/generation utility. | Check repo README |
| **[Shared-Drive-Creator](https://github.com/devillD/Shared-Drive-Creator)** | Script/utility for automating Google Shared Drive creation workflows. | Requires API prerequisites |
| **[Wireless-Device-Battery-Monitor](https://github.com/krisgfx9/Wireless-Device-Battery-Monitor)** | Desktop utility for monitoring battery levels of wireless peripherals. | Release binary / Source |
| **[Argus](https://github.com/release-argus/argus)** | Lightweight Go tool to monitor software releases and send webhook notifications. | `ghcr.io/release-argus/argus` |
| **[Hunter](https://github.com/ruslo/hunter)** | CMake-driven cross-platform package manager for C++. | Integrate via `HunterGate.cmake` |
| **[ruview](https://github.com/ruvnet/ruview)** | Utility/experimental repository by `ruvnet`. | Check repo README |
| **[spicescript2](https://github.com/spicesouls/spicescript2)** | Scripting/automation repository. | Check local dependencies |

<div align="right"><a href="#top">⬆ Back to top</a></div>

---

<div align="center">

<sub>Maintained by <a href="https://github.com/selashsunny">selashsunny</a> &bull; For educational &amp; defensive reference only.</sub>

⭐ If this list helped you, consider starring the repo.

</div>

---
### ☕ Support
<a href="https://www.buymeacoffee.com/selashsunny" target="_blank"><img src="https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png" alt="Buy Me a Coffee" style="height: 60px !important;width: 217px !important;" ></a>
