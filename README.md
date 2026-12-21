<div align="center">

# 🛡️ Security, OSINT & Utilities Reference List

**A curated catalog of cybersecurity, OSINT, system administration, development and utility tools**

![Focus](https://img.shields.io/badge/Focus-Cybersecurity-0d1117?style=for-the-badge&logo=hackthebox&logoColor=9FEF00)
![OSINT](https://img.shields.io/badge/OSINT-Recon-1f6feb?style=for-the-badge)
![Use](https://img.shields.io/badge/Use-Educational%20Only-2ea043?style=for-the-badge)
![PRs](https://img.shields.io/badge/PRs-Welcome-ff69b4?style=for-the-badge)

[📚 Browse Categories](#-table-of-contents) · [⚠️ Disclaimer](#️-disclaimer) · [🚦 Legend](#-legend) · [🤝 Contributing](#-contributing)

</div>

---

## ⚠️ Disclaimer

> [!WARNING]
> This documentation is intended **strictly for educational reference, authorized security testing, and defensive research.**
> Always obtain **explicit written permission** before assessing any system you do not own.
> Many repositories listed below are **dual-use or offensive** tools and should only be studied in **isolated lab environments**.

---

## 🚦 Legend

| Icon | Meaning |
| :---: | :--- |
| 🔴 | **High risk / dual-use.** Study only in an isolated lab. |
| 🟡 | **Legacy / archived / unmaintained.** May not work today. |
| ℹ️ | Read-only reference list or informational entry. |

---

## 📚 Table of Contents

| # | Category | # | Category |
| :-: | :--- | :-: | :--- |
| 1 | [🌐 Websites & Non-GitHub References](#-websites--non-github-references) | 8 | [💥 Stress Testing & DoS](#-stress-testing--denial-of-service-dos) |
| 2 | [🔍 Reconnaissance & OSINT](#-reconnaissance--osint) | 9 | [🧬 Reverse Engineering, Forensics & CTFs](#-reverse-engineering-forensics--ctfs) |
| 3 | [🧪 Vulnerability Scanning & Enumeration](#-vulnerability-scanning--enumeration) | 10 | [🎯 Vulnerable Labs & Training](#-vulnerable-labs--training-environments) |
| 4 | [🔐 Privilege Escalation & Post-Exploitation](#-privilege-escalation--post-exploitation) | 11 | [🧰 Toolkits, Frameworks & Reference Lists](#-toolkits-frameworks--reference-lists) |
| 5 | [🎣 Phishing, Social Engineering & Credential Testing](#-phishing-social-engineering--credential-testing) | 12 | [🤖 AI & Uncensored LLM References](#-ai--uncensored-llm-references) |
| 6 | [📡 Wireless & Network Security](#-wireless--network-security) | 13 | [🛠️ General Utilities & Development Tools](#️-general-utilities--development-tools) |
| 7 | [📱 Mobile & Android Security](#-mobile--android-security) | | |

---

## 🌐 Websites & Non-GitHub References

| Name / Link | Purpose | Setup / Access |
| :--- | :--- | :--- |
| **[Blip](https://blip.net/)** | Cross-platform peer-to-peer file transfer utility for sending large files directly between devices without cloud storage limits. | Download the native client for Windows, macOS, Linux, Android, or iOS from the official website. |
| **[Monarch](https://usemonarch.app/)** | Personal finance, budgeting, and net-worth tracking web/mobile platform (or similarly named productivity app). | Use in a web browser or install the mobile app from the official app stores. |
| **[jivoi's Gist](https://gist.github.com/jivoi/c354eaaf3019352ce32522f916c03d70)** | GitHub Gist reference sheet/script collection typically used for quick command lookups or environment setup. | View or download the raw file from the Gist page. |
| **`ghostgpt`** | ℹ️ Term referring to unregulated/jailbroken AI chatbot services marketed for bypassing standard safety guardrails. | *No official open-source repository.* Referenced strictly for threat-intelligence awareness regarding adversarial AI tooling. |
| **`wormgpt`** | ℹ️ Term referring to a malicious, unrestricted LLM project historically marketed on underground forums for phishing and malware drafting. | *No official open-source repository.* Referenced strictly for defensive research and AI-threat awareness. |

<div align="right"><a href="#-security-osint--utilities-reference-list">⬆ Back to top</a></div>

---

## 🔍 Reconnaissance & OSINT

| Tool / Repository | Purpose | Installation Overview |
| :--- | :--- | :--- |
| **[Sherlock](https://github.com/sherlock-project/sherlock)** | Hunts down social media accounts by username across hundreds of social networks. | `git clone https://github.com/sherlock-project/sherlock.git && cd sherlock && pip install -r requirements.txt` |
| **[PhoneInfoga](https://github.com/sundowndev/phoneinfoga)** | OSINT framework for scanning and gathering public information on international phone numbers. | Download the precompiled binary from GitHub Releases or run via Docker (`docker pull sundowndev/phoneinfoga`). |
| **[UserRecon](https://github.com/issamelferkh/userrecon)** 🟡 | Shell script to check username availability across multiple social platforms. | Clone and run the shell script on Linux/Termux (no longer actively maintained; Sherlock is recommended instead). |
| **[Twint](https://github.com/twintproject/twint)** 🟡 | Legacy OSINT tool designed to scrape public tweets without using the official Twitter/X API. | *Archived/Deprecated:* historically `pip install twint`; largely non-functional due to platform API changes. |
| **[OSIF](https://github.com/CiKu370/OSIF)** 🟡 | Open Source Information Facebook tool for querying public/friend metadata via legacy graph endpoints. | *Legacy Python 2 project:* mostly non-functional due to Facebook API restrictions. |
| **[Th3inspector](https://github.com/Moham3dRiahi/Th3inspector)** | All-in-one Perl/CLI tool for domain WHOIS, DNS lookup, IP location, and CMS detection. | Clone the repository and run the provided `install.sh` on Linux. |
| **[IP-Tracer](https://github.com/rajkumardusad/IP-Tracer)** | Retrieves approximate geolocation and ISP metadata for IP addresses in Termux/Linux. | Clone the repository and run the included installer script. |
| **[Photon](https://github.com/s0md3v/Photon)** | Fast OSINT web crawler that extracts URLs, emails, files, and endpoints from a target domain. | `git clone https://github.com/s0md3v/Photon.git && cd Photon && pip install -r requirements.txt` |
| **[gau (GetAllUrls)](https://github.com/lc/gau)** | Fetches known URLs for a domain from AlienVault OTX, the Wayback Machine, and Common Crawl. | `go install github.com/lc/gau/v2/cmd/gau@latest` |
| **[waybackurls](https://github.com/tomnomnom/waybackurls)** | Queries the Wayback Machine to list historical URLs for specified domains. | `go install github.com/tomnomnom/waybackurls@latest` |
| **[LazyRecon](https://github.com/nahamsec/lazyrecon)** | Automated recon pipeline chaining subdomain discovery, port scanning, and screenshotting. | Clone the repository and install its referenced Go/Python dependencies. |
| **[Bug Bounty Dorks](https://github.com/sushiwushi/bug-bounty-dorks)** ℹ️ | Curated list of Google Dorks for identifying exposed assets, configs, and bug bounty targets. | Read-only reference list; view directly on GitHub. |
| **[GitTools](https://github.com/internetwache/GitTools)** | Scripts for finding, downloading, and analyzing publicly exposed `.git` directories on web servers. | Clone the repository; requires Python 3 and Bash. |
| **[Raccoon](https://github.com/evyatarmeged/Raccoon)** | High-performance offensive security tool for reconnaissance and vulnerability discovery. | `pip install raccoon-scanner` (or clone and run `python setup.py install`). |

<div align="right"><a href="#-security-osint--utilities-reference-list">⬆ Back to top</a></div>

---

## 🧪 Vulnerability Scanning & Enumeration

| Tool / Repository | Purpose | Installation Overview |
| :--- | :--- | :--- |
| **[RustScan](https://github.com/RustScan/RustScan)** | Modern, ultra-fast port scanner written in Rust that pipes discovered ports into Nmap. | `cargo install rustscan`, Homebrew, or Docker (`docker pull rustscan/rustscan`). |
| **[Nuclei](https://github.com/projectdiscovery/nuclei)** | Fast, template-based vulnerability scanner for web apps, APIs, networks, and cloud configs. | `go install -v github.com/projectdiscovery/nuclei/v3/cmd/nuclei@latest` |
| **[OpenVAS Scanner](https://github.com/greenbone/openvas-scanner)** | Full-featured open-source vulnerability scanning engine from Greenbone. | Official Greenbone Docker containers or distribution packages (e.g., `apt install gvm` on Kali). |
| **[Vulscan](https://github.com/scipag/vulscan)** | Nmap NSE script that turns Nmap into a basic vulnerability scanner using offline CVE databases. | Clone into Nmap's scripts directory (`/usr/share/nmap/scripts/vulscan`). |
| **[nmap-vulners](https://github.com/vulnersCom/nmap-vulners)** | Nmap NSE script using the Vulners API to map detected service versions to known CVEs. | Clone into Nmap's scripts directory (`/usr/share/nmap/scripts/nmap-vulners`). |
| **[SMBMap](https://github.com/ShawnDEvans/smbmap)** | Enumerates Samba/SMB share drives, permissions, and accessible files across a domain. | `pip install smbmap` or `apt install smbmap`. |
| **[Sn1per](https://github.com/1N3/Sn1per)** | Automated penetration testing framework combining recon and vulnerability scanning modules. | Clone the repository and follow the official Docker or Linux installation guide. |
| **[evil-ssdp](https://github.com/initstring/evil-ssdp)** | Security testing utility for auditing SSDP/UPnP discovery vulnerabilities on local networks. | Clone the repository; requires Python 3 in an isolated lab network. |
| **[Burp-Suite (Mirror)](https://github.com/SNGWN/Burp-Suite)** | Third-party mirror/wrapper repository referencing PortSwigger's Burp Suite web proxy. | ⚠️ **Caution:** download Burp Suite only from the official [PortSwigger website](https://portswigger.net/burp) to avoid tampered binaries. |

<div align="right"><a href="#-security-osint--utilities-reference-list">⬆ Back to top</a></div>

---

## 🔐 Privilege Escalation & Post-Exploitation

> [!NOTE]
> These tools are used in authorized penetration tests and blue-team audits to identify misconfigurations and harden hosts.

| Tool / Repository | Purpose | Installation Overview |
| :--- | :--- | :--- |
| **[PEASS-ng](https://github.com/carlospolop/PEASS-ng)** / **[winPEAS](https://github.com/carlospolop/PEASS-ng/tree/master/winPEAS)** | Privilege Escalation Awesome Scripts Suite (`linPEAS` for Linux, `winPEAS` for Windows) that highlights local privilege escalation paths. | Download precompiled binaries or scripts from the official GitHub Releases page. |
| **[LinEnum](https://github.com/rebootuser/LinEnum)** | Scripted local Linux enumeration and privilege escalation checks. | Download `LinEnum.sh` for local auditing. |
| **[linux-smart-enumeration](https://github.com/diego-treitos/linux-smart-enumeration)** | Linux enumeration tool for pentesting and CTFs with tiered verbosity levels. | Download `lse.sh` from the repository. |
| **[linux-exploit-suggester](https://github.com/mzet-/linux-exploit-suggester)** | Audits Linux kernel versions and configurations to suggest potential local privilege escalation exposures. | Download `linux-exploit-suggester.sh` from the repository. |
| **[Seatbelt](https://github.com/GhostPack/Seatbelt)** | C# project that performs security-oriented host-survey "safety checks" on Windows. | Build from source with Visual Studio / .NET SDK in an authorized audit environment. |
| **[Empire](https://github.com/EmpireProject/Empire)** 🟡 | Legacy PowerShell and Python post-exploitation framework (archived; superseded by maintained forks). | *Archived repository.* Referenced for historical study and purple-team detection engineering. |
| **[SharpPack](https://github.com/mdsecactivebreach/SharpPack)** 🔴 | Collection of C# utilities for authorized red-team research. | Build from source with Visual Studio / .NET SDK for isolated lab testing. |
| **[Veil](https://github.com/Veil-Framework/Veil)** 🔴 | Framework for researching payload generation and antivirus detection resilience. | Historically deployed via Linux setup scripts in isolated lab VMs. |

<div align="right"><a href="#-security-osint--utilities-reference-list">⬆ Back to top</a></div>

---

## 🎣 Phishing, Social Engineering & Credential Testing

> [!IMPORTANT]
> Listed strictly for defensive awareness, security training, and authorized testing. Installation instructions for credential-stuffing, phishing-kit, and spam/bombing utilities are intentionally omitted.

| Tool / Repository | Purpose | Status / Notes |
| :--- | :--- | :--- |
| **[THC-Hydra](https://github.com/vanhauser-thc/thc-hydra)** | Fast parallelized network logon auditor supporting dozens of protocols (SSH, FTP, HTTP, etc.). | Install via package manager (`apt install hydra`) for authorized password-strength audits. |
| **[Crunch](https://github.com/jim3ma/crunch)** | Wordlist generator creating custom permutations from defined character sets. | Install via package manager (`apt install crunch`). |
| **[autocrack](https://github.com/timbo05sec/autocrack)** | Wrapper script designed to streamline password-hash auditing workflows. | Review source directly on GitHub for defensive study. |
| **Phishing Simulation Repos** 🔴<br>`blackeye` · `AdvPhishing` · `PyPhisher` · `nexphisher` · `zphisher` · `Phishbait` · `CamPhish` · `maskphish` | Third-party templates and scripts simulating social engineering, credential harvesting, and camera-permission phishing pages. | 🔴 **Dual-use / High Risk:** study only in isolated lab environments to understand phishing indicators and user-awareness defenses. |
| **Brute-Force / Social Scripts** 🟡<br>`Bruteweb` · `Gemail-Hack` · `InstaBrute` · `insta-hack` · `instabrute.github.io` · `FaceBoom` · `SocialBox-Termux` | Community scripts targeting web forms or social media logins with dictionary/brute-force attempts. | 🟡 **Legacy / Restricted:** most are non-functional due to modern MFA and rate limiting. |
| **Spam / Bomber Repos** 🔴<br>`Bombers` · `Beast_Bomber` · `SpamWa` · `Email-Bomber` | Scripts designed to flood SMS, WhatsApp, or email targets with repeated messages. | 🔴 **Abuse Risk:** documented only for awareness; do not deploy against third parties. |
| **Defacement Tools**<br>`DefGen` · `deface` | Scripts for generating or applying HTML defacement pages. | **Defensive Context:** reviewed to recognize unauthorized web modification artifacts. |

<div align="right"><a href="#-security-osint--utilities-reference-list">⬆ Back to top</a></div>

---

## 📡 Wireless & Network Security

| Tool / Repository | Purpose | Installation Overview |
| :--- | :--- | :--- |
| **[hcxtools](https://github.com/ZerBea/hcxtools)** | Tools to capture and convert packets from WLAN devices for use with Hashcat or John the Ripper. | `apt install hcxtools` (Debian/Kali) or compile from source using `make`. |
| **[Fluxion](https://github.com/FluxionNetwork/fluxion)** 🔴 | Security auditing and social-engineering research tool for Wi-Fi networks. | Clone and run inside a dedicated wireless testing VM with a monitor-mode adapter. |
| **[Wifiphisher](https://github.com/wifiphisher/wifiphisher)** 🔴 | Rogue Access Point framework for authorized red-team Wi-Fi engagements. | Clone and install via Python (`python3 setup.py install`) on Linux. |
| **[kalitorify](https://github.com/brainfucksec/kalitorify)** | Transparent proxy script using `iptables` to route Kali Linux traffic through Tor. | Clone and run `sudo make install` (requires `tor` and `iptables`). |
| **[sshuttle](https://github.com/sshuttle/sshuttle)** | Transparent proxy server that acts like a lightweight VPN over SSH. | `pip install sshuttle` or `apt install sshuttle`. |
| **[dnscat2](https://github.com/iagox86/dnscat2)** | Research tool for an encrypted command channel over DNS (used to test egress filtering). | Build from source (C client / Ruby server) in an isolated lab network. |
| **[XeroSploit](https://github.com/LionSec/xerosploit)** 🟡 | Legacy penetration testing toolkit for Man-in-the-Middle (MitM) experiments. | *Unmaintained:* requires legacy Python 2 dependencies. |

<div align="right"><a href="#-security-osint--utilities-reference-list">⬆ Back to top</a></div>

---

## 📱 Mobile & Android Security

| Tool / Repository | Purpose | Status / Notes |
| :--- | :--- | :--- |
| **[AhMyth-Android-RAT](https://github.com/AhMyth/AhMyth-Android-RAT)** / **[Morsmalleo/AhMyth](https://github.com/Morsmalleo/AhMyth)** 🔴 | Open-source Android Remote Administration Tool (RAT) built with Electron for analyzing mobile spyware behavior. | 🔴 **High Risk:** study source code statically or inside sandboxed emulators for malware-analysis learning. |
| **[Evil-Droid](https://github.com/M4sc3r4n0/Evil-Droid)** 🔴 | Framework for generating and embedding test payloads into Android APKs. | 🔴 **High Risk:** documented for mobile security research and APK hardening awareness. |
| **[Android-PIN-Bruteforce](https://github.com/urbanadventurer/Android-PIN-Bruteforce)** | Hardware-assisted USB HID concept for unlocking legacy Android devices lacking lockout enforcement. | **Hardware-dependent:** requires a compatible USB OTG/HID device; ineffective on modern rate-limited Android versions. |

<div align="right"><a href="#-security-osint--utilities-reference-list">⬆ Back to top</a></div>

---

## 💥 Stress Testing & Denial of Service (DoS)

> [!CAUTION]
> Listed solely for understanding network resilience, rate-limiting, and DDoS mitigation. Never test against systems you do not own or have written authorization to test.

| Tool / Repository | Purpose | Status / Notes |
| :--- | :--- | :--- |
| **[Slowloris](https://github.com/gkbrk/slowloris)** | Demonstrates low-bandwidth HTTP DoS by keeping many connections open to a web server. | Useful for testing reverse-proxy timeouts (e.g., Nginx, Cloudflare) in isolated lab setups. |
| **[MHDDoS](https://github.com/MatrixTM/MHDDoS)** 🔴 | Multi-protocol stress-testing script supporting various Layer 4 and Layer 7 flood methods. | 🔴 **Do not run against unauthorized targets.** Reference for WAF/DDoS defense engineering. |
| **[Impulse](https://github.com/LimerBoy/Impulse)** 🟡 | Multi-method DoS testing toolkit written in Python. | *Legacy/Archived:* reference for defensive traffic-filtering rules. |
| **[DDos-Attack](https://github.com/Ha3MrX/DDos-Attack)** | Basic Python UDP/packet-sending educational script. | Reference for understanding volumetric traffic anomalies. |

<div align="right"><a href="#-security-osint--utilities-reference-list">⬆ Back to top</a></div>

---

## 🧬 Reverse Engineering, Forensics & CTFs

| Tool / Repository | Purpose | Installation Overview |
| :--- | :--- | :--- |
| **[PayloadsAllTheThings](https://github.com/swisskyrepo/PayloadsAllTheThings)** | Comprehensive wiki/repository of useful payloads and bypasses for web application security and CTFs. | Read on GitHub or clone for offline CTF reference (`git clone https://github.com/swisskyrepo/PayloadsAllTheThings.git`). |
| **[Stegsolve](https://github.com/Giotino/stegsolve)** | Java-based steganography analysis tool for inspecting color planes, bit layers, and hidden image metadata. | Download the `.jar` release and launch with `java -jar stegsolve.jar`. |
| **[CTF Katana](https://github.com/JohnHammond/ctf-katana)** | Command-line reference and checklist covering common tools and techniques across CTF categories. | Clone the repository or browse the Markdown notes on GitHub. |
| **[pyinstxtractor](https://github.com/extremecoders-re/pyinstxtractor)** | Extracts contents of PyInstaller-generated Windows/Linux executables for reverse engineering. | Download `pyinstxtractor.py` and run `python pyinstxtractor.py <file.exe>`. |
| **[pycdc (Decompyle++)](https://github.com/zrax/pycdc)** | C++-based Python bytecode disassembler and decompiler supporting modern Python versions. | Build from source using `cmake` and `make`. |
| **[UPX](https://github.com/upx/upx)** | Ultimate Packer for eXecutables, a high-performance executable compressor commonly encountered in software analysis. | `apt install upx-ucl` or `brew install upx`, or download from GitHub Releases. |
| **[Tomb](https://github.com/dyne/Tomb)** | Free and open-source Linux tool for creating encrypted, hidden storage volumes using `dm-crypt`/LUKS. | `apt install tomb` or build from source via `make`. |

<div align="right"><a href="#-security-osint--utilities-reference-list">⬆ Back to top</a></div>

---

## 🎯 Vulnerable Labs & Training Environments

| Tool / Repository | Purpose | Installation Overview |
| :--- | :--- | :--- |
| **[OWASP Juice Shop](https://github.com/juice-shop/juice-shop)** | Modern, intentionally insecure web application covering the OWASP Top 10 for training and CTFs. | `docker run --rm -p 3000:3000 bkimminich/juice-shop` |
| **[DVWA (Damn Vulnerable Web App)](https://github.com/digininja/DVWA)** *(mirror: [ethicalhack3r/DVWA](https://github.com/ethicalhack3r/DVWA))* | Classic PHP/MySQL intentionally vulnerable web app for practicing web security basics. | `docker run --rm -it -p 80:80 vulnerables/web-dvwa` |
| **[offensive-docker](https://github.com/aaaguirrep/offensive-docker)** | Dockerfiles and containers bundling common offensive security utilities for reproducible lab setups. | Clone the repository and build the desired images with `docker build`. |

<div align="right"><a href="#-security-osint--utilities-reference-list">⬆ Back to top</a></div>

---

## 🧰 Toolkits, Frameworks & Reference Lists

| Tool / Repository | Purpose | Status / Notes |
| :--- | :--- | :--- |
| **[hackingtool](https://github.com/Z4nzu/hackingtool)** | Menu-driven CLI installer bundling various open-source security tools by category. | Clone the repository and review each third-party installer before execution. |
| **[Ethical-Hacking-Tools](https://github.com/hhhrrrttt222111/Ethical-Hacking-Tools)** ℹ️ | Curated list linking to dozens of security and pentesting repositories. | Read-only reference list on GitHub. |
| **[Tool-X](https://github.com/jackind424/Tool-X)** / **[hackerpro](https://github.com/jaykali/hackerpro)** / **[Black-Tool](https://github.com/mrprogrammer2938/Black-Tool)** / **[lscript](https://github.com/arismelachroinos/lscript)** 🟡 | Menu-based wrapper scripts designed primarily for Termux/Kali to install multiple community tools. | *Many are older/unmaintained.* Always inspect wrapped GitHub URLs before running install scripts. |
| **[cyberdoor](https://github.com/AnonymousAt3/cyberdoor)** / **[Z-E-U-S](https://github.com/panel-zeus/Z-E-U-S)** 🔴 | Community/experimental security scripts. | Review source carefully before running any third-party script. |

<div align="right"><a href="#-security-osint--utilities-reference-list">⬆ Back to top</a></div>

---

## 🤖 AI & Uncensored LLM References

| Tool / Repository | Purpose | Status / Notes |
| :--- | :--- | :--- |
| **[all-uncensored-ai](https://github.com/51bodila/all-uncensored-ai)** ℹ️ | Aggregated index of open-weight or unrestricted AI models and community links. | Read-only reference list on GitHub. |
| **[FraudGPT](https://github.com/Boni92i/FraudGPT)** 🔴 | Unofficial repository referencing the "FraudGPT" name (originally a marketed dark-web LLM concept). | ⚠️ **Caution:** treat third-party repos bearing this name with extreme skepticism; they frequently contain placeholder code or malware. |
| **[Hydra (Meta Research)](https://github.com/facebookresearch/hydra)** | Open-source Python framework for configuring complex ML and software applications *(unrelated to THC-Hydra)*. | `pip install hydra-core --upgrade` |

<div align="right"><a href="#-security-osint--utilities-reference-list">⬆ Back to top</a></div>

---

## 🛠️ General Utilities & Development Tools

| Tool / Repository | Purpose | Installation Overview |
| :--- | :--- | :--- |
| **[cmatrix](https://github.com/abishekvashok/cmatrix)** | Displays the scrolling green "Matrix" digital rain effect in the terminal. | `apt install cmatrix` / `brew install cmatrix` |
| **[Prism Download Manager](https://github.com/FortoGraphy/prism-download-manager)** | Open-source download manager application. | Download releases or build from source per repository instructions. |
| **[BoltTorrent](https://github.com/Piwqust/BoltTorrent)** | Lightweight BitTorrent client project. | Build from source or check GitHub Releases. |
| **[reims-go](https://github.com/Nwflower/reims-go)** | Go-based utility/application project. | Clone the repository and run `go build`. |
| **[frame-rust](https://github.com/aliumutidiz/frame-rust)** | Rust-based framework/utility repository. | Clone the repository and run `cargo build --release`. |
| **[rustyfiles](https://github.com/gelenmedya/rustyfiles)** | File management/handling utility written in Rust. | Clone the repository and run `cargo build --release`. |
| **[URLCADIZ](https://github.com/PerezMascato/URLCADIZ)** | URL manipulation/generation utility. | Check the repository README for language runtime and usage flags. |
| **[Shared-Drive-Creator](https://github.com/devillD/Shared-Drive-Creator)** | Script/utility for automating Google Shared Drive creation workflows. | Review repository code and API prerequisites before use. |
| **[Wireless-Device-Battery-Monitor](https://github.com/krisgfx9/Wireless-Device-Battery-Monitor)** | Desktop utility for monitoring battery levels of wireless peripherals. | Download the release binary or build from source. |
| **[Argus](https://github.com/release-argus/argus)** | Lightweight Go tool to monitor software releases/updates and send webhook notifications. | Run via Docker (`ghcr.io/release-argus/argus`) or binary release. |
| **[Hunter](https://github.com/ruslo/hunter)** | CMake-driven cross-platform package manager for C++. | Integrate via `HunterGate.cmake` in your CMake project. |
| **[ruview](https://github.com/ruvnet/ruview)** | Utility/experimental repository by `ruvnet`. | Clone the repository and inspect its setup documentation. |
| **[spicescript2](https://github.com/spicesouls/spicescript2)** | Scripting/automation repository. | Clone the repository and check local dependencies. |

<div align="right"><a href="#-security-osint--utilities-reference-list">⬆ Back to top</a></div>

---

## 🤝 Contributing

Suggestions are welcome. To add or fix an entry:

1. Fork the repository and create a branch.
2. Add the tool to the matching category table, keeping the same three columns.
3. Include an official link, a one-line purpose, and the install method or status.
4. Mark risky or outdated tools with 🔴 or 🟡 and open a pull request.

## 📄 License

Released for educational reference. Each listed project remains under its own license; check the linked repository before using it.

---

<div align="center">

**Learn it. Lab it. Defend with it.** 🛡️

⭐ If this list helped you, consider giving the repo a star.

</div>
