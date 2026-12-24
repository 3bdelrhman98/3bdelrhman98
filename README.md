<div align="center">
  <img src="./assets/banner.svg" alt="Abdelrahman Ahmed — Cybersecurity, SOC Analyst, Ethical Hacking, Bug Bounty, CCNA & MCSA" width="100%" />
</div>

<div align="center">
  <a href="https://3bdelrhman98.github.io">
    <img src="https://img.shields.io/badge/LIVE_INTERACTIVE_PORTFOLIO-3bdelrhman98.github.io-10B981?style=for-the-badge&logo=githubpages&logoColor=white&labelColor=09111E" alt="Live Interactive Portfolio" />
  </a>
</div>

<br />

### About Me

I'm **Abdelrahman Ahmed Hamed** (`@3bdelrhman98`), a **Cybersecurity & Network Infrastructure enthusiast** and **Computer Science undergraduate at Misr University for Science & Technology (MUST)** in Cairo, Egypt.

My hands-on work spans both **Blue Team defense** and **Red Team / Bug Bounty offense** — grounded in real enterprise networking (**CCNA**), Windows Server & Active Directory administration (**MCSA**), packet-level incident response (**SOC Analyst**), and practical web/API vulnerability auditing and remediation.

- **Blue Team & SOC:** Deep packet inspection in **Wireshark**, **MAC Flooding** & **ARP Poisoning** incident investigations, **Cisco Port Security** containment, **TryHackMe** SOC & phishing labs, and network defense architecture (**IDS/IPS**, **Snort**, **DMZ**, **Stateful Firewalls**).
- **Red Team & Bug Bounty:** Black-box API & web security testing (**Burp Suite**, **OWASP ZAP**, **FFUF**, **Postman**, **SonarQube SAST**), uncovering and patching **OWASP Top 10** & **CWE-862** broken access control vulnerabilities.
- **Infrastructure Foundation:** Designing multi-branch corporate networks (**Cisco Packet Tracer**) and deploying **Windows Server Active Directory** labs (**PDC + Domain Clients**, **GPO**, **DNS**, **DHCP**, **VPN**) in **VMware Workstation**.

<br />

### Core Cybersecurity & Infrastructure Domains

<div align="center">
  <img src="./assets/domains.svg" alt="SOC Analyst, Ethical Hacking & Bug Bounty, CCNA Networking, and MCSA Windows Server" width="100%" />
</div>

<br />

### Certifications & Technical Tracks

| Track / Credential | Focus Areas & Hands-On Scope | Status |
| :--- | :--- | :---: |
| **Cisco CCNA** | Enterprise Switching & Routing, VLANs, Inter-VLAN MLS, OSPF, Static Routing, DHCP, STP, Port Security & Device Hardening | `Completed` |
| **Microsoft MCSA** | Windows Server AD DS (PDC + Clients), Group Policy (GPO), DNS, DHCP, NIC Teaming, Storage Quotas, IIS, Print Server, Backup & VPN | `Hands-On Labs` |
| **SOC Analyst (Blue Team)** | Packet Forensics (Wireshark PCAPs), Incident Reporting, Phishing Triage (TryHackMe), Cryptography, IDS/IPS (Snort), DMZ & SIEM Concepts | `Active Track` |
| **Ethical Hacking & Bug Bounty** | Kali Linux Labs, Web & API Pentesting, OWASP Top 10, JSON-RPC Auth Audits, Burp Suite, OWASP ZAP, FFUF & SAST (SonarQube) | `Active Track` |
| **B.Sc. Computer Science** | Misr University for Science & Technology (**MUST**), Cairo — Data Structures (C++), Logic Design, Software & Security Engineering | `2025 – 2029` |

<br />

### Featured Cybersecurity, Networking & Lab Projects

<table>
  <tr>
    <td width="50%" valign="top">
      <h4>🐞 Bug Bounty &amp; API Audit Report — Leantime JSON-RPC &nbsp;<sub><code>AppSec / CWE-862</code></sub></h4>
      <p>Black-box network replay &amp; PHP backend code audit of Leantime's <code>/api/jsonrpc</code> endpoint (DevTools → Postman session/role tampering), documenting root-cause analysis and server-side RBAC/ownership fixes across <b>3 critical/high authorization flaws</b>:</p>
      <ul>
        <li><b>Privilege Escalation (Editor → Owner)</b> via <code>editUser</code> / <code>addUser</code> (<code>CVE-2026-15509</code>)</li>
        <li><b>Unauthorized Global Config Overwrite</b> via <code>saveSetting</code> (<code>CVE-2026-15510</code>)</li>
        <li><b>Cross-Project IDOR</b> in <code>tickets.getMilestone</code> (<code>CVE-2026-66412</code>, CVSS 7.1)</li>
      </ul>
      <p><code>API Security</code> <code>Postman</code> <code>RBAC</code> <code>IDOR</code> <code>Bug Bounty Reporting</code></p>
    </td>
    <td width="50%" valign="top">
      <h4>🛡️ Web Application Security Assessment &amp; Hardening &nbsp;<sub><code>Team 13 · OWASP</code></sub></h4>
      <p>Dual-environment <b>Python / Flask / SQLite</b> security suite comparing <b>8 live web vulnerabilities</b> against defense-in-depth remediations: Path Traversal, SSRF, OS Command Injection, SQLi, Info Disclosure (discovered via <code>ffuf</code>), Stored XSS, <b>SSTI</b>, and <b>CSRF</b>.</p>
      <ul>
        <li><b>My Engineering Ownership:</b> Remediated <b>SSTI (<code>/greet</code>)</b> via immutable Jinja2 context binding, <b>CSRF (<code>/account</code>)</b> using session nonces + constant-time <code>secrets.compare_digest</code>, and <b>SSRF timing protections</b>.</li>
      </ul>
      <p><code>Python</code> <code>Flask</code> <code>OWASP ZAP</code> <code>FFUF</code> <code>Burp Suite</code> <code>SAST</code></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4>🚨 SOC Incident Response &amp; PCAP Forensics Labs &nbsp;<sub><code>Blue Team</code></sub></h4>
      <p>Hands-on network attack analysis, Wireshark forensics, and containment documentation:</p>
      <ul>
        <li><b>MAC Flooding Incident Report:</b> Identified CAM-table exhaustion &amp; fail-open hub behavior in Wireshark captures; mitigated Cisco port <code>Fa0/1</code> with <b>Port Security</b> (<code>max 1</code>, <code>violation shutdown</code>).</li>
        <li><b>ARP Poisoning PCAP Forensics:</b> Dissected spoofed frames to pinpoint attacker/victim/gateway MACs and rogue DNS queries.</li>
        <li><b>TryHackMe Blue Team:</b> Phishing investigation &amp; SOC triage labs.</li>
      </ul>
      <p><code>Wireshark</code> <code>PCAP Forensics</code> <code>Incident Response</code> <code>Port Security</code> <code>TryHackMe</code></p>
    </td>
    <td width="50%" valign="top">
      <h4>🌐 CCNA Dual-Branch Corporate Network Design &nbsp;<sub><code>84 Endpoints</code></sub></h4>
      <p>End-to-end enterprise network designed and simulated in <b>Cisco Packet Tracer</b> connecting two geographically separated branches:</p>
      <ul>
        <li><b>Branch 1 (Sheikh Zayed):</b> 60 PCs, 5 Switches, 1 MLS, 1 Router, 1 DHCP/DNS Server — VLANs 10, 20, 30, 40.</li>
        <li><b>Branch 2 (El-Tagamo3):</b> 24 PCs, 4 Switches, 1 MLS, 1 Router, 1 Server — VLANs 10, 20, 30, 40.</li>
        <li><b>Routing &amp; Security:</b> MLS Inter-VLAN Routing, <b>OSPF &amp; Static Routing</b>, Port Security, unused port shutdown, password encryption &amp; VTY/Console hardening.</li>
      </ul>
      <p><code>Cisco Packet Tracer</code> <code>OSPF</code> <code>VLANs</code> <code>MLS</code> <code>DHCP</code> <code>Hardening</code></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4>🖥️ MCSA Windows Server &amp; Active Directory Lab &nbsp;<sub><code>VMware Enterprise</code></sub></h4>
      <p>Multi-VM enterprise Windows infrastructure lab running a <b>Primary Domain Controller (PDC)</b> and domain-joined <b>Windows 11 Clients</b> on VMware Workstation:</p>
      <ul>
        <li>Configured <b>Active Directory (AD DS)</b>, <b>Group Policy (GPO)</b>, <b>DNS</b>, <b>DHCP</b>, and <b>VPN</b>.</li>
        <li>Implemented <b>NIC Teaming</b>, storage &amp; file-share quotas, <b>IIS</b>, Print Server, and Windows Server Backup.</li>
      </ul>
      <p><code>Windows Server</code> <code>AD DS</code> <code>GPO</code> <code>DNS/DHCP</code> <code>VPN</code> <code>VMware</code></p>
    </td>
    <td width="50%" valign="top">
      <h4>⚡ CyberCity Academy &amp; Security/CS Engineering &nbsp;<sub><code>Builds</code></sub></h4>
      <p>Combining security expertise with real software engineering:</p>
      <ul>
        <li><b>CyberCity Academy:</b> Bilingual interactive SOC &amp; Cryptography lab simulator (TCP 3-Way Handshake, SHA-256 Avalanche, Diffie-Hellman, Stateful Firewall &amp; CIDR widgets).</li>
        <li><b><a href="https://github.com/3bdelrhman98/Episode-Podcast">Episode-Podcast</a> (Public):</b> C++ CS212 Data Structures project (hand-written Linked List, BST, Queue &amp; Stack).</li>
        <li><b>J.A.R.V.I.S. (Private):</b> Python AI desktop voice assistant with Dynamic Island HUD &amp; Telegram Mini App voice calls.</li>
      </ul>
      <p><code>C++</code> <code>Python</code> <code>JavaScript</code> <code>Cryptography</code> <code>Automation</code></p>
    </td>
  </tr>
</table>

<br />

### Cybersecurity & Infrastructure Arsenal

<div align="center">

**Offensive Security, Pentesting & Bug Bounty**

![Kali Linux](https://img.shields.io/badge/Kali_Linux-09111E?style=for-the-badge&logo=kalilinux&logoColor=38BDF8)
![Burp Suite](https://img.shields.io/badge/Burp_Suite-09111E?style=for-the-badge&logo=burpsuite&logoColor=FB923C)
![OWASP ZAP](https://img.shields.io/badge/OWASP_ZAP-09111E?style=for-the-badge&logo=owasp&logoColor=FB7185)
![FFUF](https://img.shields.io/badge/FFUF_Fuzzing-09111E?style=for-the-badge&logo=gnubash&logoColor=FB7185)
![Postman](https://img.shields.io/badge/Postman_API-09111E?style=for-the-badge&logo=postman&logoColor=FB923C)
![SonarQube](https://img.shields.io/badge/SonarQube_SAST-09111E?style=for-the-badge&logo=sonarqube&logoColor=38BDF8)

**Blue Team, SOC & Packet Forensics**

![Wireshark](https://img.shields.io/badge/Wireshark-09111E?style=for-the-badge&logo=wireshark&logoColor=38BDF8)
![TryHackMe](https://img.shields.io/badge/TryHackMe-09111E?style=for-the-badge&logo=tryhackme&logoColor=34D399)
![Incident Response](https://img.shields.io/badge/Incident_Response-09111E?style=for-the-badge&logo=securityscorecard&logoColor=34D399)
![PCAP Analysis](https://img.shields.io/badge/PCAP_Forensics-09111E?style=for-the-badge&logo=wireshark&logoColor=10B981)
![IDS IPS](https://img.shields.io/badge/IDS_%2F_IPS_Snort-09111E?style=for-the-badge&logo=linux&logoColor=34D399)
![Ubuntu](https://img.shields.io/badge/Ubuntu_Lab-09111E?style=for-the-badge&logo=ubuntu&logoColor=FB923C)

**Networking & Enterprise Systems (CCNA · MCSA)**

![Cisco](https://img.shields.io/badge/Cisco_CCNA-09111E?style=for-the-badge&logo=cisco&logoColor=38BDF8)
![Packet Tracer](https://img.shields.io/badge/Packet_Tracer-09111E?style=for-the-badge&logo=cisco&logoColor=7DD3FC)
![Windows Server](https://img.shields.io/badge/Windows_Server_MCSA-09111E?style=for-the-badge&logo=windows&logoColor=FCD34D)
![Active Directory](https://img.shields.io/badge/Active_Directory_%26_GPO-09111E?style=for-the-badge&logo=windows&logoColor=F59E0B)
![VMware](https://img.shields.io/badge/VMware_Workstation-09111E?style=for-the-badge&logo=vmware&logoColor=38BDF8)
![Docker](https://img.shields.io/badge/Docker-09111E?style=for-the-badge&logo=docker&logoColor=38BDF8)

**Programming, Scripting & Automation**

![Python](https://img.shields.io/badge/Python-09111E?style=for-the-badge&logo=python&logoColor=38BDF8)
![C++](https://img.shields.io/badge/C%2B%2B-09111E?style=for-the-badge&logo=cplusplus&logoColor=38BDF8)
![PowerShell](https://img.shields.io/badge/PowerShell-09111E?style=for-the-badge&logo=powershell&logoColor=38BDF8)
![Bash](https://img.shields.io/badge/Bash-09111E?style=for-the-badge&logo=gnubash&logoColor=34D399)
![Flask](https://img.shields.io/badge/Flask-09111E?style=for-the-badge&logo=flask&logoColor=E2E8F0)
![SQLite](https://img.shields.io/badge/SQL_%2F_SQLite-09111E?style=for-the-badge&logo=sqlite&logoColor=7DD3FC)
![TypeScript](https://img.shields.io/badge/TypeScript-09111E?style=for-the-badge&logo=typescript&logoColor=38BDF8)
![Git](https://img.shields.io/badge/Git-09111E?style=for-the-badge&logo=git&logoColor=FB923C)

</div>

<br />

### Activity

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/3bdelrhman98/3bdelrhman98/output/github-contribution-grid-snake-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/3bdelrhman98/3bdelrhman98/output/github-contribution-grid-snake.svg" />
    <img alt="GitHub Contribution Grid Snake" src="https://raw.githubusercontent.com/3bdelrhman98/3bdelrhman98/output/github-contribution-grid-snake-dark.svg" width="100%" />
  </picture>
</div>

<br />

<div align="center">
  <img src="./assets/footer.svg" alt="Abdelrahman Ahmed — Defend the perimeter, audit the logic, automate the response" width="100%" />
</div>
