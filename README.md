# RSAT — Remote Server Administration Tools for Windows 10 & Windows 11


**Remote Server Administration Tools (`RSAT`)** is the official **Microsoft management console (`MMC`) and PowerShell administration suite** for managing **Windows Server (2016, 2019, 2022, 2025)** roles and features directly from a **Windows 10 or Windows 11** workstation. Built for Active Directory engineers, domain administrators, and infrastructure architects, RSAT eliminates the need to RDP into domain controllers for routine identity, Group Policy, DNS, DHCP, and virtualization tasks.

[Architecture](#remote-management-architecture) • [Included Modules](#core-rsat-consoles--powershell-modules) • [PowerShell Installation](#online-installation-powershell-fod) • [Offline Deployment](#offline-installation-dism--wsus-bypass) • [Troubleshooting & FAQ](#troubleshooting--faq)

---

### Remote Management Architecture

RSAT installs native Microsoft Management Console (`MMC`) snap-ins and typed PowerShell cmdlet modules on client workstations, communicating securely with remote Windows Servers over encrypted RPC, LDAP/LDAPS, Kerberos, and WinRM:

```text
[ Windows 10 / 11 Admin Workstation ]              [ Remote Windows Server / Domain Controller ]
  MMC Snap-Ins & PowerShell Modules                    Active Directory / DNS / DHCP / Hyper-V
       │                                                         │
       ├── 1. Active Directory (dsa.msc / ADAC) ────────────────►│ LDAP / LDAPS (TCP 389 / 636)
       ├── 2. Group Policy Management (gpmc.msc) ───────────────►│ SMB / SYSVOL & RPC (TCP 445)
       ├── 3. DNS & DHCP Consoles (dnsmgmt / dhcpmgmt) ─────────►│ Dynamic RPC Endpoint Mapper
       ├── 4. Server Manager & Hyper-V (virtmgmt.msc) ──────────►│ WinRM / WS-Man (TCP 5985 / 5986)
       └── 5. PowerShell Automation (Import-Module) ────────────►│ Bulk Domain & Fleet Scripting
```

---

### Core RSAT Consoles & PowerShell Modules

| RSAT Feature / Capability | MMC Snap-In / Binary | PowerShell Module | Primary Administrative Role |
| :--- | :--- | :--- | :--- |
| **Active Directory (`AD DS` & `AD LDS`)** | `dsa.msc`, `dsac.exe`, `dssite.msc` | `ActiveDirectory` | Manage domain users, groups, computers, OUs, sites, and AD Recycle Bin. |
| **Group Policy Management** | `gpmc.msc` | `GroupPolicy` | Create, link, back up, and troubleshoot domain Group Policy Objects (`GPO`). |
| **DNS Server Tools** | `dnsmgmt.msc` | `DnsServer` | Manage Forward/Reverse lookup zones, A/AAAA/CNAME/SRV records, and conditional forwarders. |
| **DHCP Server Tools** | `dhcpmgmt.msc` | `DhcpServer` | Configure IPv4/IPv6 scopes, reservations, lease pools, and failover clusters. |
| **Hyper-V Management Tools** | `virtmgmt.msc` | `Hyper-V` | Remotely administer Hyper-V hosts, virtual switches, checkpoints, and VM storage. |
| **Failover Clustering Tools** | `cluadmin.msc` | `FailoverClusters` | Monitor and manage Windows Server high-availability clusters and shared volumes. |
| **File Services & DFS Tools** | `dfsmgmt.msc`, `fsrm.msc` | `DFSN`, `DFSR` | Administer Distributed File System namespaces, replication groups, and file quotas. |
| **Certificate Services (`AD CS`)** | `certsrv.msc`, `pkiview.msc` | `ADCSAdministration` | Manage Enterprise Certificate Authorities, templates, and CRL distribution health. |

---

### Online Installation (PowerShell FoD)

On **Windows 10 (1809+)** and **Windows 11 (`22H2` / `23H2` / `24H2` / `25H2`)**, RSAT is delivered as Windows **Features on Demand (`FoD`)**. Run an elevated **Administrator PowerShell** console:

```powershell
# 1. List all available RSAT components and their current installation state
Get-WindowsCapability -Name RSAT* -Online | Select-Object Name, State

# 2. Install ALL RSAT tools and PowerShell modules in one command
Get-WindowsCapability -Name RSAT* -Online | Add-WindowsCapability -Online

# 3. Install ONLY essential Active Directory, Group Policy, DNS, and DHCP tools (Lightweight)
\$EssentialRSAT = @(
    "Rsat.ActiveDirectory.DS-LDS.Tools~~~~0.0.1.0",
    "Rsat.GroupPolicy.Management.Tools~~~~0.0.1.0",
    "Rsat.Dns.Tools~~~~0.0.1.0",
    "Rsat.DHCP.Tools~~~~0.0.1.0",
    "Rsat.ServerManager.Tools~~~~0.0.1.0"
)
\(EssentialRSAT \vert{} ForEach-Object { Add-WindowsCapability -Online -Name\)_ }
```

---

### Offline Installation (DISM & WSUS Bypass)

In air-gapped environments or corporate networks managed by **WSUS / SCCM** where direct Windows Update downloads are blocked, install RSAT from the **Windows 10/11 Languages and Optional Features ISO** using `DISM`:

```cmd
:: Install RSAT capabilities offline from mounted Features on Demand ISO (e.g., D:\)
DISM.exe /Online /Add-Capability /CapabilityName:Rsat.ActiveDirectory.DS-LDS.Tools~~~~0.0.1.0 /Source:D:\ /LimitAccess
DISM.exe /Online /Add-Capability /CapabilityName:Rsat.GroupPolicy.Management.Tools~~~~0.0.1.0 /Source:D:\ /LimitAccess
DISM.exe /Online /Add-Capability /CapabilityName:Rsat.Dns.Tools~~~~0.0.1.0 /Source:D:\ /LimitAccess
DISM.exe /Online /Add-Capability /CapabilityName:Rsat.DHCP.Tools~~~~0.0.1.0 /Source:D:\ /LimitAccess
```

---

### Troubleshooting & FAQ

**Why does `Add-WindowsCapability` fail with Error `0x800f0954` or `0x8024402c` in corporate environments?**
Domain-joined PCs configured to pull updates from an internal **WSUS** server fail to download Features on Demand (`FoD`) unless configured to contact Windows Update directly for optional content. Temporarily bypass WSUS in an elevated PowerShell session:
```powershell
\$RegPath = "HKLM:\SOFTWARE\Policies\Microsoft\Windows\WindowsUpdate\AU"
OldVal = (Get-ItemProperty -Path RegPath -Name UseWUServer -ErrorAction SilentlyContinue).UseWUServer
Set-ItemProperty -Path \$RegPath -Name UseWUServer -Value 0
Restart-Service wuauserv

Get-WindowsCapability -Name RSAT* -Online | Add-WindowsCapability -Online

Set-ItemProperty -Path RegPath -Name UseWUServer -Value OldVal
Restart-Service wuauserv
```

**Can RSAT be installed on Windows 10 / Windows 11 Home editions?**
No. Microsoft restricts RSAT Features on Demand exclusively to **Windows 10 / 11 Pro, Enterprise, and Education** editions.

**How do I run Active Directory Users and Computers (`dsa.msc`) as a separate Domain Admin account?**
Hold `Shift` + right-click the shortcut (or run via CLI) using `runas /netonly`:
```cmd
runas /netonly /user:CORP\AdminUser "mmc.exe dsa.msc"
```

---

> **Search Keywords & Related Topics:** `RSAT` • `Remote Server Administration Tools` • `Install RSAT Windows 11` • `Active Directory Users and Computers Windows 11` • `dsa.msc gpmc.msc` • `RSAT Error 0x800f0954 Fix` • `Offline RSAT Installation DISM` • `ActiveDirectory PowerShell Module` • `Group Policy Management Console` • `Windows Server Admin Tools` • `Features on Demand RSAT`
