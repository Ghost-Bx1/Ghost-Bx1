<div align="center">

![banner](https://capsule-render.vercel.app/api?type=waving&color=0:0D0D0D,50:1a0000,100:FF0000&height=240&section=header&text=Ghost-Bx1&fontSize=85&fontAlignY=38&animation=fadeIn&fontColor=FF0000&desc=Security%20Researcher%20%7C%20CVE%20Researcher%20%7C%20Exploit%20Developer&descAlignY=58&descSize=18&descColor=cc3333&stroke=330000&strokeWidth=1)

[![Typing SVG](https://readme-typing-svg.demolab.com?font=Fira+Code&size=15&duration=2500&pause=800&color=FF2222&background=00000000&center=true&vCenter=true&width=620&lines=Initializing+Ghost+Protocol...;%5B+BREACH+DETECTED+%5D+Bypassing+firewall...;Enumerating+attack+surface...;35%2B+CVEs+researched+and+documented;IIS+%7C+PHP+%7C+Node.js+%7C+.NET+%7C+Fortinet+exploits;Red+Team+Operator+%7C+Threat+Hunter;%5B+ACCESS+GRANTED+%5D+%E2%96%88%E2%96%88%E2%96%88%E2%96%88%E2%96%88%E2%96%88%E2%96%88%E2%96%88)](https://github.com/Ghost-Bx1)

<br>

![Profile Views](https://komarev.com/ghpvc/?username=Ghost-Bx1&color=FF0000&style=for-the-badge&label=PROFILE+VIEWS)
![GitHub followers](https://img.shields.io/github/followers/Ghost-Bx1?label=FOLLOWERS&style=for-the-badge&color=FF0000&labelColor=0D0D0D)
![GitHub stars](https://img.shields.io/github/stars/Ghost-Bx1?label=STARS&style=for-the-badge&color=FF0000&labelColor=0D0D0D)

</div>

---

## `> whoami`

```python
class GhostBx1:
    name        = "Darlisson Rocha"
    alias       = "Gh0st-Bx1"
    focus       = ["Security Research", "CVE Research", "Exploit Development", "Red Team"]
    experience  = "5+ years in offensive security"
    languages   = ["Python", "Bash", "C", "PowerShell", "Assembly"]
    tools       = ["Metasploit", "Burp Suite", "Nmap", "Wireshark", "BloodHound",
                   "Hashcat", "IDA Pro", "Ghidra", "Cobalt Strike", "Aircrack-ng"]
    specialties = ["Web App RCE", "Windows Internals", "Active Directory",
                   "Protocol Exploitation", "Kernel Vulnerabilities", "Post-Exploitation"]
    cves        = "36+ CVEs across IIS, PHP, Node.js, .NET, Fortinet, Cloudflare, GitLab, Microsoft, Linux..."
    status      = "[ ACTIVE - RESEARCHING ]"
```

> _"The quieter you become, the more you are able to hear."_

---

## `> ./expertise --matrix`

| Module | Capabilities |
|--------|-------------|
| `web_rce` | ASPX Deserialization, ViewState Forge, PHP CGI, HTTP/2 OOB, File Upload |
| `exploit_dev` | PoC/Full exploit chain, CVE triage, CVSS analysis, NRBF/BinaryFormatter |
| `red_team` | Adversarial simulation, OPSEC, Lateral Movement, Credential Harvest |
| `threat_intel` | IOC analysis, Threat Hunting, Adversary TTPs, MITRE ATT&CK mapping |
| `net_attack` | Protocol fuzzing, SMB/LDAP/Kerberos, Cloud misconfiguration |
| `tooling` | Custom offensive frameworks, C2, post-exploit automation in Python |
| `vuln_research` | Binary analysis, Source-code audit, Fuzzing, Proof-of-concept chains |
| `post_exploit` | Active recon, Credential dump, Persistence, Domain pivot |

---

## `> cat mitre_ttps.txt`

<div align="center">

![T1190](https://img.shields.io/badge/T1190-Exploit_Public_App-8B0000?style=flat-square)
![T1059](https://img.shields.io/badge/T1059-Scripting_Interpreter-8B0000?style=flat-square)
![T1068](https://img.shields.io/badge/T1068-PrivEsc_Exploit-8B0000?style=flat-square)
![T1055](https://img.shields.io/badge/T1055-Process_Injection-8B0000?style=flat-square)
![T1003](https://img.shields.io/badge/T1003-Credential_Dumping-8B0000?style=flat-square)
![T1110](https://img.shields.io/badge/T1110-Brute_Force-8B0000?style=flat-square)
![T1210](https://img.shields.io/badge/T1210-Remote_Services-8B0000?style=flat-square)
![T1021](https://img.shields.io/badge/T1021-Remote_Services-8B0000?style=flat-square)
![T1098](https://img.shields.io/badge/T1098-Account_Manipulation-8B0000?style=flat-square)
![T1053](https://img.shields.io/badge/T1053-Scheduled_Task-8B0000?style=flat-square)
![T1543](https://img.shields.io/badge/T1543-Service_Creation-8B0000?style=flat-square)
![T1041](https://img.shields.io/badge/T1041-Exfil_Over_C2-8B0000?style=flat-square)

</div>

---

## `> cat cve_research.txt`

> Public PoCs and full exploit chains for critical vulnerabilities. Stdlib only. No deps.

### Microsoft / ASP.NET / Windows

| CVE | Severity | Produto | Tipo |
|-----|----------|---------|------|
| [CVE-2026-145705](https://github.com/Ghost-Bx1/aspnet-exploits) | ![9.8](https://img.shields.io/badge/CVSS-9.8-red?style=flat-square) | IIS / http.sys (IIS2Bleed) | HTTP/2 OOB Read + machineKey + ViewState RCE |
| [CVE-2026-142748](https://github.com/Ghost-Bx1/aspnet-exploits) | ![9.8](https://img.shields.io/badge/CVSS-9.8-red?style=flat-square) | ASP.NET IIS (NemesIIS) | ASPX File Include 2-stage VB.NET RCE |
| [CVE-2026-131914](https://github.com/Ghost-Bx1/aspnet-exploits) | ![8.8](https://img.shields.io/badge/CVSS-8.8-red?style=flat-square) | ASP.NET Core | Auth Bypass + Local File Inclusion |
| [CVE-2026-119948](https://github.com/Ghost-Bx1/microsoft-exploits) | ![7.5](https://img.shields.io/badge/CVSS-7.5-orange?style=flat-square) | Windows Active Directory | Unauthenticated RCE via LDAP injection |
| [CVE-2026-124194](https://github.com/Ghost-Bx1/microsoft-exploits) | ![6.5](https://img.shields.io/badge/CVSS-6.5-yellow?style=flat-square) | Microsoft Outlook | NTLM Hash Leak via UNC path |
| [CVE-2026-105519](https://github.com/Ghost-Bx1/microsoft-exploits) | ![6.5](https://img.shields.io/badge/CVSS-6.5-yellow?style=flat-square) | Microsoft IIS Forms Auth Bypass + RCE via UNC path |
| [CVE-2026-80097](https://github.com/Ghost-Bx1/microsoft-exploits) | ![8.6](https://img.shields.io/badge/CVSS-8.6-red?style=flat-square) | Microsoft Authenticator | Android OAuth Token Theft |

### PHP

| CVE | Severity | Produto | Tipo |
|-----|----------|---------|------|
| [CVE-2024-4577](https://github.com/Ghost-Bx1/php-exploits-CVE-2026-109618-CVE-2026-109619-CVE-2024-4577) | ![9.8](https://img.shields.io/badge/CVSS-9.8-red?style=flat-square) | PHP CGI | Argument Injection RCE (Windows) |
| [CVE-2026-109618](https://github.com/Ghost-Bx1/php-exploits-CVE-2026-109618-CVE-2026-109619-CVE-2024-4577) | ![9.2](https://img.shields.io/badge/CVSS-9.2-red?style=flat-square) | PHP | php2shell Pre-Auth RCE |
| [CVE-2026-109619](https://github.com/Ghost-Bx1/php-exploits-CVE-2026-109618-CVE-2026-109619-CVE-2024-4577) | ![8.8](https://img.shields.io/badge/CVSS-8.8-red?style=flat-square) | PHP FastCGI | Auth Bypass + Code Execution |

### Apache / Tomcat

| CVE | Severity | Produto | Tipo |
|-----|----------|---------|------|
| [CVE-2026-119618](https://github.com/Ghost-Bx1/apache-exploits) | ![9.8](https://img.shields.io/badge/CVSS-9.8-red?style=flat-square) | Apache mod_http2 | Race Condition RCE |
| [CVE-2025-24813](https://github.com/Ghost-Bx1/TomcatPartialPUT-CVE-2025-24813) | ![9.8](https://img.shields.io/badge/CVSS-9.8-red?style=flat-square) | Apache Tomcat | Partial PUT Deserialization RCE |
| [CVE-2024-50379](https://github.com/Ghost-Bx1/TomcatRace-CVE-2024-50379) | ![9.8](https://img.shields.io/badge/CVSS-9.8-red?style=flat-square) | Apache Tomcat | TOCTOU Race Condition RCE |

### Node.js / JavaScript / Runtimes

| CVE | Severity | Produto | Tipo |
|-----|----------|---------|------|
| [CVE-2026-111497](https://github.com/Ghost-Bx1/nodejs-exploits) | ![9.2](https://img.shields.io/badge/CVSS-9.2-red?style=flat-square) | Node.js | Brotli OOB Write Pre-Auth RCE |
| [CVE-2025-29927](https://github.com/Ghost-Bx1/nodejs-exploits) | ![9.1](https://img.shields.io/badge/CVSS-9.1-red?style=flat-square) | Next.js | Middleware Authentication Bypass |
| [CVE-2025-32433](https://github.com/Ghost-Bx1/erlang-exploits) | ![10.0](https://img.shields.io/badge/CVSS-10.0-critical?style=flat-square) | Erlang OTP SSH | Pre-Auth Remote Code Execution |

### .NET

| CVE | Severity | Produto | Tipo |
|-----|----------|---------|------|
| [CVE-2026-111497](https://github.com/Ghost-Bx1/dotnet-exploits) | ![9.2](https://img.shields.io/badge/CVSS-9.2-red?style=flat-square) | .NET BrotliDecoder | OOB Write -> Heap Corruption -> RCE |
| [CVE-2026-114148](https://github.com/Ghost-Bx1/dotnet-exploits) | ![7.8](https://img.shields.io/badge/CVSS-7.8-orange?style=flat-square) | .NET SDK | Linux Tarball Metadata LPE |

### Fortinet

| CVE | Severity | Produto | Tipo |
|-----|----------|---------|------|
| [CVE-2026-39808](https://github.com/Ghost-Bx1/fortinet-exploits) | ![9.8](https://img.shields.io/badge/CVSS-9.8-red?style=flat-square) | FortiSandbox | Pre-Auth Remote Code Execution |
| [CVE-2026-106173](https://github.com/Ghost-Bx1/fortinet-exploits) | ![9.1](https://img.shields.io/badge/CVSS-9.1-red?style=flat-square) | FortiOS | Stack Overflow RCE |
| [CVE-2026-107656](https://github.com/Ghost-Bx1/fortinet-exploits) | ![9.3](https://img.shields.io/badge/CVSS-9.3-red?style=flat-square) | FortiManager | Auth Bypass + Remote Code Execution |
| [CVE-2026-121529](https://github.com/Ghost-Bx1/fortinet-exploits) | ![9.0](https://img.shields.io/badge/CVSS-9.0-red?style=flat-square) | FortiAnalyzer | Pre-Auth Remote Code Execution |
| [CVE-2026-126170](https://github.com/Ghost-Bx1/fortinet-exploits) | ![8.8](https://img.shields.io/badge/CVSS-8.8-red?style=flat-square) | FortiClient | MITM Code Execution |

### Cloudflare

| CVE | Severity | Produto | Tipo |
|-----|----------|---------|------|
| [CVE-2026-14440](https://github.com/Ghost-Bx1/cloudflare-exploits) | ![9.6](https://img.shields.io/badge/CVSS-9.6-red?style=flat-square) | Cloudflare | Universal SSL CAA Bypass |
| [CVE-2026-3125](https://github.com/Ghost-Bx1/cloudflare-exploits) | ![8.6](https://img.shields.io/badge/CVSS-8.6-red?style=flat-square) | Cloudflare Workers | Sandbox Escape |
| [CVE-2025-0651](https://github.com/Ghost-Bx1/cloudflare-exploits) | ![8.8](https://img.shields.io/badge/CVSS-8.8-red?style=flat-square) | Cloudflare Access | OAuth Token Forgery |

### GitLab / Git

| CVE | Severity | Produto | Tipo |
|-----|----------|---------|------|
| [CVE-2026-110264](https://github.com/Ghost-Bx1/gitlab-exploits) | ![10.0](https://img.shields.io/badge/CVSS-10.0-critical?style=flat-square) | GitLab CE/EE | Regex ReDoS + Server-Side RCE |
| [CVE-2026-97229](https://github.com/Ghost-Bx1/gitlab-exploits) | ![10.0](https://img.shields.io/badge/CVSS-10.0-critical?style=flat-square) | GitLab CI | Unauthenticated Pipeline RCE |
| [CVE-2026-111760](https://github.com/Ghost-Bx1/git-exploits) | ![8.0](https://img.shields.io/badge/CVSS-8.0-red?style=flat-square) | Git | Submodule Symlink Traversal RCE |

### Kubernetes / Cloud Infrastructure

| CVE | Severity | Produto | Tipo |
|-----|----------|---------|------|
| [CVE-2025-1974](https://github.com/Ghost-Bx1/nginx-exploits) | ![9.8](https://img.shields.io/badge/CVSS-9.8-red?style=flat-square) | ingress-nginx | Pre-Auth RCE via Annotation Injection |
| [CVE-2026-110720](https://github.com/Ghost-Bx1/hashicorp-exploits) | ![9.9](https://img.shields.io/badge/CVSS-9.9-critical?style=flat-square) | consul-k8s | Pre-Auth ACL Bypass + RCE |

### Linux / System / Web

| CVE | Severity | Produto | Tipo |
|-----|----------|---------|------|
| [CVE-2026-98432](https://github.com/Ghost-Bx1/linux-exploits) | ![9.8](https://img.shields.io/badge/CVSS-9.8-red?style=flat-square) | Linux TCP/IP | Use-After-Free Kernel Exploit |
| [CVE-2026-68982](https://github.com/Ghost-Bx1/apache-exploits) | ![9.8](https://img.shields.io/badge/CVSS-9.8-red?style=flat-square) | Apache Airflow | CeleryExecutor Unauthenticated RCE |
| [CVE-2026-48356](https://github.com/Ghost-Bx1/amasty-exploits) | ![9.3](https://img.shields.io/badge/CVSS-9.3-red?style=flat-square) | Magento WYSIWYG | Unrestricted File Upload RCE |
| [CVE-2026-115252](https://github.com/Ghost-Bx1/wordpress-exploits) | ![9.8](https://img.shields.io/badge/CVSS-9.8-red?style=flat-square) | WordPress | PHP Object Injection RCE |

---

## `> ls ghost-toolkit/`

```
ghost-toolkit/
|-- ghost-ad         # Active Directory enumeration and attack automation
|-- ghost-cloud      # Cloud security assessment (AWS / Azure / GCP)
|-- ghost-fuzz       # Web and binary fuzzer with mutation engine
|-- ghost-osint      # Extended OSINT framework - recon, dossier, intel
|-- ghost-privesc    # Linux/Windows privilege escalation automation
|-- ghost-recon      # Recon framework v3.0.0 - Maltego graph, 30+ modules, HTML report
|-- ghost-report     # Automated pentest report generation
|-- ghost-scan       # Vulnerability scanner with PoC integration
|-- ghost-shell      # Post-exploitation shell management and C2
|-- ghost-spray      # Password spray and credential brute-force engine
|-- ghost-wifi       # WiFi attack framework (monitor, deauth, handshake, crack)
|-- ghost-wordlists  # 3.4M+ entries - John, darkc0de, SecLists, BR leaks
|-- nodejs-exploits   # Node.js PoCs (CVE-2026-111497, CVE-2025-29927)
|-- dotnet-exploits   # .NET PoCs (CVE-2026-111497, CVE-2026-114148)
+-- erlang-exploits   # Erlang OTP SSH pre-auth RCE (CVE-2025-32433)
```

---

## `> ./stats --github`

<div align="center">

<img src="https://github-readme-stats.vercel.app/api?username=Ghost-Bx1&theme=dark&hide_border=true&bg_color=0D1117&title_color=FF0000&icon_color=FF0000&text_color=FFFFFF&show_icons=true&count_private=true" height="170em" />
<img src="https://streak-stats.demolab.com/?user=Ghost-Bx1&theme=dark&background=0D1117&ring=FF0000&fire=FF0000&currStreakLabel=FF0000&hide_border=true&stroke=FF0000&sideLabels=FFFFFF&dates=AAAAAA" height="170em" />

<img src="https://github-readme-stats.vercel.app/api/top-langs/?username=Ghost-Bx1&layout=compact&bg_color=0D1117&title_color=FF0000&text_color=FFFFFF&hide_border=true&langs_count=8" height="150em" />

[![Activity Graph](https://github-readme-activity-graph.vercel.app/graph?username=Ghost-Bx1&theme=react-dark&bg_color=0D1117&color=FF0000&line=FF0000&point=FFFFFF&area=true&hide_border=true)](https://github.com/Ghost-Bx1)

[![GitHub Trophy](https://github-profile-trophy.vercel.app/?username=Ghost-Bx1&theme=darkhub&no-frame=true&row=1&column=7&title=Stars,Followers,Commits,Repositories,PullRequest,Issues,Reviews)](https://github.com/Ghost-Bx1)

</div>

---

## `> uname -a`

<div align="center">

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white)
![C](https://img.shields.io/badge/C-00599C?style=flat-square&logo=c&logoColor=white)
![PowerShell](https://img.shields.io/badge/PowerShell-5391FE?style=flat-square&logo=powershell&logoColor=white)
![Assembly](https://img.shields.io/badge/Assembly-6E4C13?style=flat-square&logo=assemblyscript&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![Kali](https://img.shields.io/badge/Kali_Linux-557C94?style=flat-square&logo=kalilinux&logoColor=white)
![Windows](https://img.shields.io/badge/Windows-0078D6?style=flat-square&logo=windows&logoColor=white)
![Metasploit](https://img.shields.io/badge/Metasploit-2596CD?style=flat-square&logo=metasploit&logoColor=white)
![Burp Suite](https://img.shields.io/badge/Burp_Suite-FF6633?style=flat-square&logo=portswigger&logoColor=white)
![Wireshark](https://img.shields.io/badge/Wireshark-1679A7?style=flat-square&logo=wireshark&logoColor=white)
![BloodHound](https://img.shields.io/badge/BloodHound-DC143C?style=flat-square&logo=bloodhound&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2CA5E0?style=flat-square&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-FF9900?style=flat-square&logo=amazonaws&logoColor=white)
![Azure](https://img.shields.io/badge/Azure-0078D4?style=flat-square&logo=microsoftazure&logoColor=white)
![GCP](https://img.shields.io/badge/GCP-4285F4?style=flat-square&logo=googlecloud&logoColor=white)

</div>

---

## `> ./repos --all`

### Web / Application Exploits

| Repo | CVEs | Descricao |
|------|------|-----------|
| [aspnet-exploits](https://github.com/Ghost-Bx1/aspnet-exploits) | CVE-2026-142748, CVE-2026-145705, CVE-2026-131914 | IIS / ASP.NET RCE via machineKey + http.sys |
| [php-exploits](https://github.com/Ghost-Bx1/php-exploits-CVE-2026-109618-CVE-2026-109619-CVE-2024-4577) | CVE-2024-4577, CVE-2026-109618, CVE-2026-109619 | PHP CGI + FastCGI RCE on Windows |
| [apache-exploits](https://github.com/Ghost-Bx1/apache-exploits) | CVE-2026-119618 | Apache mod_http2 race condition RCE |
| [TomcatPartialPUT](https://github.com/Ghost-Bx1/TomcatPartialPUT-CVE-2025-24813) | CVE-2025-24813 | Tomcat deserialization via partial PUT |
| [TomcatRace](https://github.com/Ghost-Bx1/TomcatRace-CVE-2024-50379) | CVE-2024-50379 | Tomcat TOCTOU race condition RCE |
| [wordpress-exploits](https://github.com/Ghost-Bx1/wordpress-exploits) | CVE-2026-115252, wp-2026-71x | WordPress PHP object injection + RCE |
| [amasty-exploits](https://github.com/Ghost-Bx1/amasty-exploits) | multiple | Magento / Amasty extension exploits |

### Infrastructure / Enterprise

| Repo | CVEs | Descricao |
|------|------|-----------|
| [fortinet-exploits](https://github.com/Ghost-Bx1/fortinet-exploits) | CVE-2026-39808, 106173, 107656, 121529, 126170 | FortiOS / FortiSandbox / FortiManager RCE chain |
| [cloudflare-exploits](https://github.com/Ghost-Bx1/cloudflare-exploits) | CVE-2026-14440, CVE-2026-3125, CVE-2025-0651 | Cloudflare WAF bypass + Worker sandbox escape |
| [hashicorp-exploits](https://github.com/Ghost-Bx1/hashicorp-exploits) | CVE-2026-110720 | consul-k8s ACL bypass pre-auth RCE |
| [nginx-exploits](https://github.com/Ghost-Bx1/nginx-exploits) | CVE-2025-1974 | ingress-nginx annotation injection pre-auth RCE |
| [microsoft-exploits](https://github.com/Ghost-Bx1/microsoft-exploits) | CVE-2026-80097, CVE-2026-119948, CVE-2026-124194 | MS Authenticator, Windows AD LDAP RCE, Outlook NTLM |

### Runtime / Language

| Repo | CVEs | Descricao |
|------|------|-----------|
| [nodejs-exploits](https://github.com/Ghost-Bx1/nodejs-exploits) | CVE-2026-111497, CVE-2025-29927 | Node.js Brotli OOB RCE + Next.js auth bypass |
| [dotnet-exploits](https://github.com/Ghost-Bx1/dotnet-exploits) | CVE-2026-111497, CVE-2026-114148 | .NET Brotli OOB RCE + tarball LPE |
| [erlang-exploits](https://github.com/Ghost-Bx1/erlang-exploits) | CVE-2025-32433 | Erlang OTP SSH pre-auth RCE (CVSS 10.0) |

### Source Control / DevOps

| Repo | CVEs | Descricao |
|------|------|-----------|
| [gitlab-exploits](https://github.com/Ghost-Bx1/gitlab-exploits) | CVE-2026-110264, CVE-2026-97229 | GitLab regex ReDoS RCE + CI pipeline unauthenticated RCE |
| [git-exploits](https://github.com/Ghost-Bx1/git-exploits) | CVE-2026-111760 | Git submodule symlink traversal RCE |

### OS / System Level

| Repo | CVEs | Descricao |
|------|------|-----------|
| [linux-exploits](https://github.com/Ghost-Bx1/linux-exploits) | CVE-2026-98432 | Linux TCP/IP use-after-free kernel exploit |
| [apache-exploits](https://github.com/Ghost-Bx1/apache-exploits) | CVE-2026-119618, CVE-2026-68982 | Apache mod_http2 race RCE + Airflow Celery RCE |

---

## `> ./contact --social`

<div align="center">

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/darlisson-daniel/)
[![GitHub](https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Ghost-Bx1)

</div>

---

![footer](https://capsule-render.vercel.app/api?type=waving&color=0:FF0000,50:1a0000,100:0D0D0D&height=100&section=footer)

<div align="center">
<sub>[ All tools and exploits are for authorized security testing and research only. ]</sub>
</div>
