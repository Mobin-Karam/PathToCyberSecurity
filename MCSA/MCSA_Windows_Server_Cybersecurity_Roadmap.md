---
aliases:
- MCSA Complete Roadmap
- Windows Server and Cybersecurity Notes
- Windows Administration Learning Path
category: Learning Note
created: 2026-12-09
difficulty: Beginner to Advanced
estimated_duration: 12 weeks (adjustable)
status: in-progress
tags:
- certification/mcsa
- windows
- windows-server
- system-administration
- cybersecurity
- soc
- learning-roadmap
title: MCSA, Windows Administration, Windows Server & Cybersecurity ---
  Complete Roadmap
updated: 2026-12-09
---

# MCSA, Windows Administration, Windows Server & Cybersecurity --- Complete Roadmap

> \[!abstract\] Note overview This is a comprehensive learning note
> covering the legacy MCSA concept, Windows administration, Windows
> Server infrastructure, Active Directory, server security, SOC
> analytics, and a hands-on lab roadmap.
>
> **Main goal:** Build practical skills to administer Windows enterprise
> environments and understand how to secure, monitor, and investigate
> them.

> \[!info\] How to use this note - Check off topics and labs as you
> complete them. - Create separate notes for subjects using the
> `[[wikilinks]]`. - Use the Graph View to explore relationships between
> concepts. - Add your own screenshots, command outputs, and lab
> findings. - The optional Dataview examples require the Dataview
> community plugin.

## Table of contents

-   \[\[#1 MCSA definition\]\]
-   \[\[#2 Legacy MCSA Windows Server exam structure\]\]
-   \[\[#3 Complete curriculum\]\]
-   \[\[#4 Windows Server cybersecurity\]\]
-   \[\[#5 SOC analyst skills\]\]
-   \[\[#6 Practical lab\]\]
-   \[\[#7 Step-by-step learning sequence\]\]
-   \[\[#8 Suggested 12-week schedule\]\]
-   \[\[#9 Certification pathway\]\]
-   \[\[#10 Final project\]\]
-   \[\[#11 Glossary\]\]
-   \[\[#12 Progress dashboard\]\]

------------------------------------------------------------------------

# 1. MCSA definition

## What is MCSA?

**MCSA** stands for **Microsoft Certified Solutions Associate**. It was
a Microsoft certification program intended to validate skills in
Microsoft technologies, such as Windows Server administration,
networking, identity management, and IT infrastructure.

MCSA knowledge areas include:

-   Windows Server Administration
-   Windows Client Administration
-   Networking Infrastructure
-   Active Directory
-   Virtualization
-   Identity Management
-   IT Infrastructure Management

MCSA was designed for roles such as:

-   Windows System Administrator
-   Network Administrator
-   IT Infrastructure Engineer
-   Server Administrator

> \[!warning\] Certification status Microsoft retired the traditional
> MCSA program in 2021. Its knowledge remains useful, but the legacy
> certification is no longer a current certification to pursue. Check
> Microsoft's official certification pages before planning an exam;
> certification names, exams, and availability can change.

### Related notes

-   \[\[Windows Server\]\]
-   \[\[Windows Administration\]\]
-   \[\[Active Directory\]\]
-   \[\[Network Fundamentals\]\]
-   \[\[Windows Server Security\]\]
-   \[\[SOC Analyst Roadmap\]\]

## MCSA versus learning the skills

  -----------------------------------------------------------------------
  Item                                Meaning
  ----------------------------------- -----------------------------------
  MCSA                                Legacy Microsoft certification
                                      program

  Windows Server administration       Practical skills for installing,
                                      configuring, and managing servers

  Windows infrastructure              Services such as AD DS, DNS, DHCP,
                                      storage, and virtualization

  Windows cybersecurity               Hardening, auditing, detection, and
                                      incident response

  SOC skills                          Monitoring, investigating, and
                                      responding to security events
  -----------------------------------------------------------------------

------------------------------------------------------------------------

# 2. Legacy MCSA Windows Server exam structure

Historically, the Windows Server 2016 MCSA path used these exams:

  -----------------------------------------------------------------------
  Exam                    Title                   Core subject
  ----------------------- ----------------------- -----------------------
  70-740                  Installation, Storage,  Installation, storage,
                          and Compute with        Hyper-V, compute
                          Windows Server          

  70-741                  Networking with Windows DNS, DHCP, IPAM,
                          Server                  network services

  70-742                  Identity with Windows   AD DS, identity,
                          Server                  authentication, Group
                                                  Policy
  -----------------------------------------------------------------------

> \[!note\] Learning interpretation Although these exams are retired,
> their topic areas provide a useful curriculum structure:
> **Installation & Storage → Networking → Identity**.

------------------------------------------------------------------------

# 3. Complete Windows Administration & Windows Server Curriculum

## Phase 1 --- Windows operating system fundamentals

### 1. Windows OS fundamentals

**Definition:** Understand the Windows operating system, its
architecture, and how it manages hardware, software, users, and
processes.

-   [ ] Windows architecture
-   [ ] Windows kernel
-   [ ] User mode and kernel mode
-   [ ] Windows services
-   [ ] Processes and threads
-   [ ] Windows Registry
-   [ ] File systems
-   [ ] NTFS
-   [ ] FAT32
-   [ ] exFAT
-   [ ] Windows boot process
-   [ ] UEFI and BIOS
-   [ ] Windows installation
-   [ ] Windows editions
-   [ ] Windows updates
-   [ ] Device Manager
-   [ ] Task Manager
-   [ ] Resource Monitor

Related: \[\[Windows OS Architecture\]\], \[\[Windows File Systems\]\],
\[\[Windows Boot Process\]\]

### 2. Windows administration basics

**Definition:** Manage and maintain Windows computers and operating
systems.

-   [ ] Local user accounts
-   [ ] Local groups
-   [ ] User Account Control (UAC)
-   [ ] File and folder permissions
-   [ ] NTFS permissions
-   [ ] Shared folders
-   [ ] Windows Firewall
-   [ ] Microsoft Defender
-   [ ] Windows settings and Control Panel
-   [ ] Services management
-   [ ] Computer Management
-   [ ] Disk Management
-   [ ] Event Viewer
-   [ ] Task Scheduler
-   [ ] Remote Desktop
-   [ ] Windows troubleshooting

Related: \[\[Windows User Management\]\], \[\[NTFS Permissions\]\],
\[\[Windows Troubleshooting\]\]

### 3. Windows command line (CMD)

**Definition:** Use command-line tools to manage Windows systems and
troubleshoot problems.

  Command            Description
  ------------------ --------------------------------------------------
  `ipconfig`         Displays IP configuration
  `ping`             Tests network connectivity
  `tracert`          Traces a network route
  `nslookup`         Queries DNS
  `netstat`          Displays network connections and listening ports
  `tasklist`         Lists running processes
  `taskkill`         Terminates processes
  `whoami`           Displays the current user identity
  `net user`         Manages local users
  `net localgroup`   Manages local groups
  `sfc /scannow`     Checks protected Windows system files
  `DISM`             Repairs or services Windows images
  `systeminfo`       Displays system information
  `gpupdate`         Refreshes Group Policy
  `gpresult`         Displays applied Group Policy results

-   [ ] Practice commands in a Windows lab
-   [ ] Record useful examples in \[\[Windows CMD Cheat Sheet\]\]

### 4. Windows PowerShell

**Definition:** PowerShell is a command-line shell and scripting
language used to automate Windows administration.

-   [ ] PowerShell fundamentals
-   [ ] Cmdlets
-   [ ] Objects and pipelines
-   [ ] Variables and data types
-   [ ] Conditional statements
-   [ ] Loops
-   [ ] Functions
-   [ ] Scripts
-   [ ] Execution policies
-   [ ] PowerShell remoting
-   [ ] Managing users
-   [ ] Managing services
-   [ ] Managing processes
-   [ ] Active Directory PowerShell
-   [ ] Administration automation

Related: \[\[PowerShell Fundamentals\]\], \[\[PowerShell for Windows
Administration\]\]

> \[!example\] Basic PowerShell examples
>
> ``` powershell
> Get-Process
> Get-Service
> Get-ComputerInfo
> Get-NetIPConfiguration
> Get-LocalUser
> Get-LocalGroup
> ```

------------------------------------------------------------------------

## Phase 2 --- Networking fundamentals

### 5. Computer networking

**Definition:** Understand how computers and servers communicate over
networks.

-   [ ] OSI model
-   [ ] TCP/IP model
-   [ ] IPv4
-   [ ] IPv6
-   [ ] IP addressing
-   [ ] Subnetting
-   [ ] CIDR
-   [ ] Subnet masks
-   [ ] Public and private IP addresses
-   [ ] MAC addresses
-   [ ] ARP
-   [ ] TCP
-   [ ] UDP
-   [ ] TCP three-way handshake
-   [ ] Routing
-   [ ] Switching
-   [ ] VLANs
-   [ ] Default gateway
-   [ ] DNS
-   [ ] DHCP
-   [ ] NAT
-   [ ] ICMP
-   [ ] Network ports
-   [ ] Network protocols

Related: \[\[Network+ Notes\]\], \[\[OSI Model\]\], \[\[TCP-IP
Model\]\], \[\[Subnetting\]\], \[\[TCP Three-Way Handshake\]\]

### 6. Network services and protocols

  Protocol          Port Purpose
  ---------- ----------- --------------------------
  DNS                 53 Domain name resolution
  DHCP         UDP 67/68 IP address assignment
  HTTP                80 Web communication
  HTTPS              443 Secure web communication
  SMB                445 File sharing
  RDP               3389 Remote desktop
  LDAP               389 Directory access
  LDAPS              636 Secure directory access
  Kerberos            88 Authentication
  SSH                 22 Secure remote access
  FTP                 21 File transfer
  SMTP                25 Email transfer
  NTP                123 Time synchronization

-   [ ] Learn the purpose of each protocol
-   [ ] Understand client/server communication
-   [ ] Practice identifying listening ports
-   [ ] Troubleshoot service connectivity

Related: \[\[Common Network Ports\]\], \[\[DNS\]\], \[\[DHCP\]\],
\[\[Kerberos\]\], \[\[SMB\]\]

------------------------------------------------------------------------

## Phase 3 --- Windows Server fundamentals

### 7. Introduction to Windows Server

**Definition:** Windows Server is Microsoft's server operating system
designed to provide centralized services, security, and infrastructure
for organizations.

-   [ ] Windows Server architecture
-   [ ] Windows Server editions
-   [ ] Windows Server 2016
-   [ ] Windows Server 2019
-   [ ] Windows Server 2022
-   [ ] Windows Server 2025
-   [ ] Server Core
-   [ ] Desktop Experience
-   [ ] Server Manager
-   [ ] Server roles
-   [ ] Server features
-   [ ] Installation and configuration
-   [ ] Server naming
-   [ ] Static IP configuration
-   [ ] Remote administration

Related: \[\[Windows Server Overview\]\], \[\[Server Core\]\],
\[\[Server Manager\]\]

### 8. Server installation and configuration

**Definition:** Install, configure, and maintain a Windows Server
system.

-   [ ] Install Windows Server
-   [ ] Create installation media
-   [ ] Install in a virtual machine
-   [ ] Perform initial server configuration
-   [ ] Configure hostname
-   [ ] Configure IP address
-   [ ] Configure DNS
-   [ ] Configure time synchronization
-   [ ] Apply Windows updates
-   [ ] Add roles and features
-   [ ] Use Server Manager
-   [ ] Configure server with PowerShell
-   [ ] Use Remote Server Administration Tools (RSAT)

Related: \[\[Windows Server Installation Lab\]\]

### 9. Windows Server storage management

**Definition:** Manage storage resources, disks, volumes, and file
systems on a Windows Server.

-   [ ] Basic disks
-   [ ] Dynamic disks
-   [ ] GPT
-   [ ] MBR
-   [ ] Disk partitioning
-   [ ] Volumes
-   [ ] NTFS
-   [ ] ReFS
-   [ ] Storage Spaces
-   [ ] RAID concepts
-   [ ] File server
-   [ ] Shared folders
-   [ ] NTFS permissions
-   [ ] Share permissions
-   [ ] Distributed File System (DFS)
-   [ ] Disk quotas
-   [ ] Storage monitoring

Related: \[\[Windows Server Storage\]\], \[\[File Server\]\],
\[\[DFS\]\], \[\[NTFS Permissions\]\]

### 10. Windows Server backup and recovery

**Definition:** Protect server data and restore systems after failures.

-   [ ] Windows Server Backup
-   [ ] Full backups
-   [ ] Incremental backups
-   [ ] Backup scheduling
-   [ ] System State backup
-   [ ] Bare-metal recovery
-   [ ] Recovery planning
-   [ ] Restore operations
-   [ ] Disaster recovery
-   [ ] Backup testing

Related: \[\[Windows Server Backup\]\], \[\[Disaster Recovery\]\]

------------------------------------------------------------------------

## Phase 4 --- Active Directory and identity management

> \[!important\] Core Windows Server skill Active Directory is
> foundational to many enterprise Windows environments and is especially
> relevant to identity security and SOC investigations.

### 11. Active Directory Domain Services (AD DS)

**Definition:** AD DS is a directory service that centrally stores
information about users, computers, groups, and resources in a Windows
domain.

-   [ ] Active Directory architecture
-   [ ] Domain
-   [ ] Forest
-   [ ] Tree
-   [ ] Domain Controller (DC)
-   [ ] Organizational Units (OU)
-   [ ] Users
-   [ ] Groups
-   [ ] Computers
-   [ ] Objects
-   [ ] Attributes
-   [ ] Schema
-   [ ] Global Catalog
-   [ ] LDAP
-   [ ] Active Directory installation
-   [ ] Domain creation
-   [ ] Domain joining
-   [ ] Domain Controller promotion
-   [ ] Domain Controller demotion

Related: \[\[Active Directory\]\], \[\[AD DS\]\], \[\[Domain
Controller\]\], \[\[Active Directory Objects\]\]

### 12. Active Directory users and groups

**Definition:** Manage organizational identities and access to resources
through Active Directory.

-   [ ] Create domain users
-   [ ] Create domain groups
-   [ ] User account properties
-   [ ] Group membership
-   [ ] Security groups
-   [ ] Distribution groups
-   [ ] Group scopes
-   [ ] Domain user login
-   [ ] User profile management
-   [ ] Account lockout
-   [ ] Password expiration
-   [ ] Disable accounts
-   [ ] Delete accounts
-   [ ] Delegation of administration

Related: \[\[AD Users and Groups\]\], \[\[Identity Management\]\]

### 13. Group Policy Management (GPO)

**Definition:** Group Policy is a centralized mechanism for applying
configurations and security settings to domain users and computers.

-   [ ] Group Policy Objects
-   [ ] Group Policy Management Console (GPMC)
-   [ ] Local Group Policy
-   [ ] Domain Group Policy
-   [ ] OU-linked policies
-   [ ] GPO inheritance
-   [ ] GPO precedence
-   [ ] Security filtering
-   [ ] WMI filtering
-   [ ] Password policies
-   [ ] Account lockout policies
-   [ ] Windows Firewall policies
-   [ ] Software restriction policies
-   [ ] Desktop restrictions
-   [ ] USB restrictions
-   [ ] Windows Update policies
-   [ ] Administrative templates
-   [ ] `gpupdate`
-   [ ] `gpresult`

Related: \[\[Group Policy\]\], \[\[GPO Security Baselines\]\]

### 14. Active Directory authentication

**Definition:** Authentication verifies the identity of a user or
computer attempting to access a resource.

-   [ ] Authentication
-   [ ] Authorization
-   [ ] Kerberos
-   [ ] NTLM
-   [ ] LDAP authentication
-   [ ] Single Sign-On (SSO)
-   [ ] Ticket Granting Ticket (TGT)
-   [ ] Service tickets
-   [ ] Service Principal Name (SPN)
-   [ ] Credential management
-   [ ] Windows logon process
-   [ ] Authentication troubleshooting

Related: \[\[Kerberos\]\], \[\[NTLM\]\], \[\[Windows Authentication\]\]

### 15. Active Directory replication

**Definition:** Replication synchronizes directory data between multiple
Domain Controllers.

-   [ ] AD replication
-   [ ] Sites and subnets
-   [ ] Site links
-   [ ] Replication topology
-   [ ] Replication scheduling
-   [ ] SYSVOL
-   [ ] DFS Replication
-   [ ] FSMO roles
-   [ ] DNS integration
-   [ ] Replication troubleshooting
-   [ ] `repadmin`
-   [ ] `dcdiag`

Related: \[\[AD Replication\]\], \[\[FSMO Roles\]\], \[\[SYSVOL\]\]

### 16. Active Directory Certificate Services (AD CS)

**Definition:** AD CS is a Windows Server role that provides public key
infrastructure (PKI) and issues digital certificates.

-   [ ] Public Key Infrastructure (PKI)
-   [ ] Certificate Authority (CA)
-   [ ] Root CA
-   [ ] Enterprise CA
-   [ ] Certificate templates
-   [ ] Certificate enrollment
-   [ ] Certificate revocation
-   [ ] Certificate Revocation List (CRL)
-   [ ] Online Certificate Status Protocol (OCSP)
-   [ ] TLS certificates
-   [ ] Smart card authentication
-   [ ] Certificate lifecycle management

Related: \[\[AD CS\]\], \[\[PKI\]\], \[\[Digital Certificates\]\]

------------------------------------------------------------------------

## Phase 5 --- Windows Server networking

### 17. DNS Server

**Definition:** DNS translates domain names into IP addresses and
supports Active Directory service discovery.

-   [ ] DNS architecture
-   [ ] DNS zones
-   [ ] Forward lookup zones
-   [ ] Reverse lookup zones
-   [ ] Primary zones
-   [ ] Secondary zones
-   [ ] Stub zones
-   [ ] AD-integrated DNS
-   [ ] A records
-   [ ] AAAA records
-   [ ] PTR records
-   [ ] CNAME records
-   [ ] MX records
-   [ ] SRV records
-   [ ] DNS forwarding
-   [ ] Conditional forwarding
-   [ ] DNS recursion
-   [ ] DNS caching
-   [ ] DNSSEC
-   [ ] DNS troubleshooting

Related: \[\[DNS Server\]\], \[\[DNS Records\]\]

### 18. DHCP Server

**Definition:** DHCP automatically assigns IP addresses and network
configuration to client computers.

-   [ ] DHCP architecture
-   [ ] DHCP scopes
-   [ ] IP address pools
-   [ ] Reservations
-   [ ] Exclusions
-   [ ] Lease duration
-   [ ] DHCP options
-   [ ] Default gateway assignment
-   [ ] DNS server assignment
-   [ ] DHCP relay
-   [ ] DHCP failover
-   [ ] DHCP authorization in Active Directory
-   [ ] DHCP troubleshooting

Related: \[\[DHCP Server\]\], \[\[DHCP Scopes\]\]

### 19. Routing and Remote Access

**Definition:** RRAS provides routing and remote access capabilities to
Windows Server.

-   [ ] Routing
-   [ ] Static routes
-   [ ] Routing tables
-   [ ] Network interfaces
-   [ ] LAN routing
-   [ ] VPN
-   [ ] Remote access
-   [ ] NAT
-   [ ] Site-to-site VPN
-   [ ] Point-to-site VPN
-   [ ] RADIUS
-   [ ] Network Policy Server (NPS)
-   [ ] Remote access troubleshooting

Related: \[\[RRAS\]\], \[\[VPN\]\], \[\[NPS and RADIUS\]\]

### 20. Windows Server network security

**Definition:** Protect network communications and server access against
unauthorized activity.

-   [ ] Windows Firewall with Advanced Security
-   [ ] Inbound rules
-   [ ] Outbound rules
-   [ ] Firewall profiles
-   [ ] Network segmentation
-   [ ] VLANs
-   [ ] IPsec
-   [ ] VPN encryption
-   [ ] Network Policy Server
-   [ ] RADIUS authentication
-   [ ] Secure DNS configuration

Related: \[\[Windows Firewall\]\], \[\[Network Segmentation\]\]

------------------------------------------------------------------------

## Phase 6 --- Virtualization and infrastructure

### 21. Hyper-V virtualization

**Definition:** Hyper-V is Microsoft's virtualization platform for
creating and managing virtual machines.

-   [ ] Hyper-V installation
-   [ ] Hypervisor
-   [ ] Virtual machines
-   [ ] Virtual CPUs
-   [ ] Virtual memory
-   [ ] Virtual disks
-   [ ] VHD
-   [ ] VHDX
-   [ ] Virtual switches
-   [ ] External switches
-   [ ] Internal switches
-   [ ] Private switches
-   [ ] Checkpoints
-   [ ] Dynamic memory
-   [ ] Virtual networking
-   [ ] VM replication
-   [ ] Live Migration
-   [ ] Hyper-V troubleshooting

Related: \[\[Hyper-V\]\], \[\[Virtualization\]\], \[\[Virtual
Networking\]\]

### 22. Failover clustering

**Definition:** Failover clustering allows multiple servers to provide
high availability for workloads.

-   [ ] Failover Cluster Manager
-   [ ] Cluster nodes
-   [ ] Cluster networks
-   [ ] Quorum
-   [ ] Cluster storage
-   [ ] Cluster Shared Volumes (CSV)
-   [ ] Cluster roles
-   [ ] High availability
-   [ ] Cluster validation
-   [ ] Failover
-   [ ] Failback
-   [ ] Cluster troubleshooting

Related: \[\[Windows Failover Clustering\]\], \[\[High Availability\]\]

### 23. Windows Server deployment and automation

**Definition:** Automate server installation, configuration, and
maintenance.

-   [ ] Windows Deployment Services (WDS)
-   [ ] Deployment images
-   [ ] Windows ADK
-   [ ] Windows PE
-   [ ] Unattended installation
-   [ ] PowerShell Desired State Configuration (DSC)
-   [ ] PowerShell scripts
-   [ ] Configuration automation
-   [ ] Server provisioning
-   [ ] Patch management
-   [ ] Windows Admin Center
-   [ ] Remote Server Administration Tools

Related: \[\[Windows Deployment\]\], \[\[PowerShell DSC\]\], \[\[Patch
Management\]\]

### 24. Windows Server monitoring

**Definition:** Monitor server performance, health, and availability.

-   [ ] Event Viewer
-   [ ] Performance Monitor
-   [ ] Resource Monitor
-   [ ] Reliability Monitor
-   [ ] Windows logs
-   [ ] System logs
-   [ ] Application logs
-   [ ] Security logs
-   [ ] Performance counters
-   [ ] CPU monitoring
-   [ ] Memory monitoring
-   [ ] Disk monitoring
-   [ ] Network monitoring
-   [ ] Service monitoring
-   [ ] Alerting
-   [ ] Troubleshooting

Related: \[\[Windows Server Monitoring\]\], \[\[Event Viewer\]\]

------------------------------------------------------------------------

# 4. Windows Server Cybersecurity

## Phase 7 --- Windows Server security fundamentals

### 25. Windows security architecture

**Definition:** Understand the security mechanisms Windows uses to
protect users, processes, resources, and systems.

-   [ ] Windows security architecture
-   [ ] Security principals
-   [ ] Security identifiers (SID)
-   [ ] Access tokens
-   [ ] User privileges
-   [ ] Access Control Lists (ACL)
-   [ ] Discretionary ACL (DACL)
-   [ ] System ACL (SACL)
-   [ ] Mandatory Integrity Control
-   [ ] UAC
-   [ ] Windows Defender
-   [ ] Windows Firewall
-   [ ] Secure Boot
-   [ ] TPM
-   [ ] Credential protection

Related: \[\[Windows Security Architecture\]\], \[\[ACL\]\], \[\[SID\]\]

### 26. Windows Server hardening

**Definition:** Reduce the attack surface by configuring Windows Server
securely.

-   [ ] Security baselines
-   [ ] Microsoft Security Compliance Toolkit
-   [ ] CIS Benchmarks
-   [ ] Disable unnecessary services
-   [ ] Remove unused roles
-   [ ] Secure configuration
-   [ ] Password policy
-   [ ] Account lockout policy
-   [ ] Least privilege
-   [ ] Restrict administrative access
-   [ ] RDP security
-   [ ] SMB security
-   [ ] TLS configuration
-   [ ] Windows Firewall configuration
-   [ ] Patch management
-   [ ] Local administrator protection
-   [ ] Audit policy configuration

Related: \[\[Windows Server Hardening\]\], \[\[CIS Benchmarks\]\],
\[\[Least Privilege\]\]

### 27. Windows Server access control

**Definition:** Manage which users and groups can access systems and
resources.

-   [ ] NTFS permissions
-   [ ] Share permissions
-   [ ] Permission inheritance
-   [ ] Explicit permissions
-   [ ] Effective permissions
-   [ ] Access Control Entries (ACE)
-   [ ] File ownership
-   [ ] User rights assignment
-   [ ] Privileged accounts
-   [ ] Administrator accounts
-   [ ] Least privilege
-   [ ] Delegation
-   [ ] Privileged Access Management concepts

Related: \[\[Access Control\]\], \[\[NTFS Permissions\]\]

### 28. Windows security auditing

**Definition:** Collect security-related events to detect suspicious
activities.

-   [ ] Windows audit policies
-   [ ] Advanced audit policy configuration
-   [ ] Logon events
-   [ ] Account management events
-   [ ] Object access events
-   [ ] Policy change events
-   [ ] Privilege use events
-   [ ] Process creation auditing
-   [ ] PowerShell logging
-   [ ] Windows Event Forwarding (WEF)
-   [ ] Security Event IDs
-   [ ] Event Viewer filtering

### Important Windows Security Event IDs

    Event ID Description
  ---------- ------------------------------------------------
        4624 Successful logon
        4625 Failed logon
        4634 Logoff
        4648 Logon using explicit credentials
        4672 Special privileges assigned to a logon
        4688 New process created
        4720 User account created
        4722 User account enabled
        4726 User account deleted
        4732 Member added to a security-enabled local group
        4740 User account locked out
        4768 Kerberos authentication ticket requested
        4769 Kerberos service ticket requested
        4771 Kerberos pre-authentication failed
        4776 NTLM credential validation

> \[!warning\] Event interpretation Event IDs should be interpreted
> alongside event details, account context, host, logon type, source
> address where available, and surrounding events. A single event does
> not automatically prove malicious activity.

Related: \[\[Windows Event IDs\]\], \[\[Windows Auditing\]\],
\[\[Windows Event Forwarding\]\]

------------------------------------------------------------------------

## Phase 8 --- Active Directory security

> \[!important\] Critical for enterprise security AD security is highly
> relevant to SOC Analyst and Ethical Hacker roles. Learn both defensive
> controls and the behavior of common attacks in an authorized lab.

### 29. Active Directory security fundamentals

**Definition:** Understand how to secure Active Directory against
identity-based attacks.

-   [ ] Active Directory attack surface
-   [ ] Domain security
-   [ ] Domain Controller security
-   [ ] Privileged accounts
-   [ ] Domain Admins
-   [ ] Enterprise Admins
-   [ ] Protected Users group
-   [ ] AdminSDHolder
-   [ ] Privileged Access Workstations (PAW)
-   [ ] Tiered administration
-   [ ] Delegation security
-   [ ] Service account security
-   [ ] Managed Service Accounts
-   [ ] Group Managed Service Accounts (gMSA)
-   [ ] LDAP signing
-   [ ] LDAP channel binding
-   [ ] SMB signing

Related: \[\[Active Directory Hardening\]\], \[\[Privileged
Accounts\]\], \[\[gMSA\]\]

### 30. Active Directory attack techniques

**Definition:** Study common attacks against Active Directory in
controlled lab environments to understand their detection and
prevention.

-   [ ] Password spraying
-   [ ] Brute-force attacks
-   [ ] Kerberoasting
-   [ ] AS-REP roasting
-   [ ] Pass-the-Hash
-   [ ] Pass-the-Ticket
-   [ ] NTLM relay
-   [ ] Golden Ticket concepts
-   [ ] Silver Ticket concepts
-   [ ] DCSync
-   [ ] Lateral movement
-   [ ] Privilege escalation
-   [ ] GPO abuse
-   [ ] ACL abuse
-   [ ] AD CS misconfigurations
-   [ ] BloodHound-based AD relationship analysis

> \[!danger\] Authorization Perform testing only in systems you own or
> have explicit permission to assess. Keep attack simulations isolated
> from production networks.

Related: \[\[Kerberoasting\]\], \[\[AS-REP Roasting\]\],
\[\[Pass-the-Hash\]\], \[\[DCSync\]\], \[\[BloodHound\]\]

### 31. Active Directory defense

**Definition:** Prevent, detect, and respond to attacks targeting Active
Directory.

-   [ ] Active Directory hardening
-   [ ] Credential protection
-   [ ] Password rotation
-   [ ] MFA
-   [ ] Privileged account monitoring
-   [ ] Kerberos monitoring
-   [ ] NTLM restriction
-   [ ] LDAP security
-   [ ] Domain Controller monitoring
-   [ ] Security baselines
-   [ ] Microsoft Defender for Identity
-   [ ] Attack detection
-   [ ] Incident response
-   [ ] Recovery of compromised AD environments

Related: \[\[Active Directory Defense\]\], \[\[Defender for Identity\]\]

------------------------------------------------------------------------

## Phase 9 --- Windows endpoint security

### 32. Microsoft Defender

**Definition:** Microsoft Defender provides security features to detect
and prevent malware and other threats on Windows systems.

-   [ ] Microsoft Defender Antivirus
-   [ ] Real-time protection
-   [ ] Cloud-delivered protection
-   [ ] Threat detection
-   [ ] Malware scanning
-   [ ] Quarantine
-   [ ] Security updates
-   [ ] Defender Firewall
-   [ ] Attack Surface Reduction (ASR)
-   [ ] Controlled Folder Access
-   [ ] Defender for Endpoint
-   [ ] Endpoint Detection and Response (EDR)

Related: \[\[Microsoft Defender\]\], \[\[EDR\]\], \[\[ASR Rules\]\]

### 33. Windows malware and threat analysis

**Definition:** Understand malware behavior on Windows systems and
identify indicators of compromise.

-   [ ] Windows malware fundamentals
-   [ ] Malware persistence
-   [ ] Registry persistence
-   [ ] Scheduled task persistence
-   [ ] Windows service persistence
-   [ ] Process injection concepts
-   [ ] DLL loading concepts
-   [ ] Suspicious PowerShell activity
-   [ ] Windows startup mechanisms
-   [ ] Indicators of Compromise (IOC)
-   [ ] Hash analysis
-   [ ] Process analysis
-   [ ] Network behavior analysis

Related: \[\[Windows Malware Analysis\]\], \[\[IOC\]\], \[\[Sysmon\]\]

### 34. Windows incident response

**Definition:** Investigate and respond to security incidents affecting
Windows systems.

-   [ ] Incident detection
-   [ ] Incident triage
-   [ ] Evidence collection
-   [ ] Windows log analysis
-   [ ] Process investigation
-   [ ] Network connection investigation
-   [ ] Persistence investigation
-   [ ] Account compromise investigation
-   [ ] Containment
-   [ ] Eradication
-   [ ] Recovery
-   [ ] Incident documentation
-   [ ] Timeline creation
-   [ ] Root cause analysis

Related: \[\[Incident Response\]\], \[\[Digital Forensics\]\],
\[\[Incident Timeline\]\]

------------------------------------------------------------------------

# 5. SOC Analyst skills using Windows Server

## Phase 10 --- SIEM and Windows log analysis

### 35. SIEM fundamentals

**Definition:** SIEM (Security Information and Event Management)
collects, analyzes, and correlates security logs from multiple systems
to detect threats.

-   [ ] SIEM architecture
-   [ ] Log collection
-   [ ] Log normalization
-   [ ] Log correlation
-   [ ] Security alerts
-   [ ] Detection rules
-   [ ] Incident investigation
-   [ ] Dashboards
-   [ ] Threat hunting
-   [ ] Alert triage

Tools to explore:

-   \[\[Microsoft Sentinel\]\]
-   \[\[Splunk\]\]
-   \[\[Elastic Security\]\]
-   \[\[Wazuh\]\]

### 36. Windows log analysis

**Definition:** Analyze Windows logs to identify suspicious activities
and security incidents.

-   [ ] Windows Security logs
-   [ ] System logs
-   [ ] Application logs
-   [ ] PowerShell logs
-   [ ] Sysmon logs
-   [ ] Authentication logs
-   [ ] Process creation logs
-   [ ] Network connection logs
-   [ ] Log correlation
-   [ ] Event ID analysis
-   [ ] Failed login investigations
-   [ ] Privilege escalation investigations

Related: \[\[Windows Log Analysis\]\], \[\[Sysmon\]\], \[\[Security
Event IDs\]\]

### 37. SOC detection engineering

**Definition:** Create and improve detection rules to identify malicious
behavior.

-   [ ] Detection logic
-   [ ] Sigma rules
-   [ ] SIEM queries
-   [ ] KQL (Kusto Query Language)
-   [ ] SPL (Search Processing Language)
-   [ ] Windows Event ID detection
-   [ ] Brute-force detection
-   [ ] Suspicious PowerShell detection
-   [ ] Lateral movement detection
-   [ ] Persistence detection
-   [ ] Alert tuning
-   [ ] False positive reduction

Related: \[\[Detection Engineering\]\], \[\[Sigma\]\], \[\[KQL\]\],
\[\[SPL\]\]

### 38. Threat hunting

**Definition:** Proactively search for threats that may have bypassed
existing security controls.

-   [ ] Hypothesis-driven hunting
-   [ ] IOC hunting
-   [ ] Behavioral hunting
-   [ ] Account-based hunting
-   [ ] Process-based hunting
-   [ ] Network-based hunting
-   [ ] Active Directory hunting
-   [ ] Windows endpoint hunting
-   [ ] MITRE ATT&CK mapping
-   [ ] Threat hunting reports

Related: \[\[Threat Hunting\]\], \[\[MITRE ATT&CK\]\]

------------------------------------------------------------------------

# 6. Practical Windows Administration Lab

## Phase 11 --- Build a Windows Server lab

> \[!tip\] Learn by building Do not study this curriculum only
> theoretically. Build a virtual lab, practice each role, record the
> results, and reset snapshots when necessary.

### Recommended software

  Software                           Purpose
  ---------------------------------- -----------------------------
  VirtualBox or VMware Workstation   Run virtual machines
  Windows Server 2022 or 2025        Server administration
  Windows 10/11                      Domain client
  Kali Linux                         Authorized security testing
  Ubuntu Server                      Linux infrastructure
  Wazuh or Splunk                    Security monitoring

### Lab machine requirements

-   RAM: 16 GB minimum; 32 GB recommended for a comfortable multi-VM lab
-   CPU: 4 or more cores
-   Storage: 100--200 GB free SSD space
-   Virtualization: Enabled in BIOS/UEFI

> \[!note\] Smaller hardware With 8 GB RAM, use a smaller lab and run
> only a few virtual machines at a time.

### Suggested lab topology

``` mermaid
flowchart TD
    A["Physical Computer"] --> B["Virtualization Platform"]
    B --> C["Windows Server DC01"]
    B --> D["Windows Client PC01"]
    B --> E["Windows Server SRV02"]
    B --> F["Wazuh SIEM"]
    B --> G["Kali Linux"]

    C --> H["Active Directory Domain"]
    H --> D
    H --> E

    C --> I["DNS / DHCP / GPO"]
    D --> J["Domain User"]
    E --> K["File Server"]
    F --> L["Collect Windows Security Logs"]
    G --> M["Authorized Lab Security Tests"]
```

## Phase 12 --- Practical lab exercises

-   [ ] 1. Install Windows Server in a virtual machine
-   [ ] 2. Configure a static IP address
-   [ ] 3. Install Active Directory Domain Services
-   [ ] 4. Create a lab domain, for example `lab.local`
-   [ ] 5. Configure DNS
-   [ ] 6. Create organizational units
-   [ ] 7. Create domain users and groups
-   [ ] 8. Join a Windows client to the domain
-   [ ] 9. Create and configure Group Policy Objects
-   [ ] 10. Configure password and account lockout policies
-   [ ] 11. Configure a file server and NTFS permissions
-   [ ] 12. Install DHCP and configure a scope
-   [ ] 13. Create a second Domain Controller
-   [ ] 14. Test Active Directory replication
-   [ ] 15. Configure Windows Firewall rules
-   [ ] 16. Configure Windows auditing
-   [ ] 17. Collect logs using Wazuh or another SIEM
-   [ ] 18. Investigate failed login events
-   [ ] 19. Create a detection for suspicious PowerShell activity
-   [ ] 20. Document the lab architecture and security findings

> \[!success\] Lab completion criteria You can explain the architecture,
> reproduce the setup, troubleshoot common failures, demonstrate the
> configured controls, and document evidence of the work.

------------------------------------------------------------------------

# 7. Step-by-step learning sequence

  ------------------------------------------------------------------------
                          Step Learning stage        Main objective
  ---------------------------- --------------------- ---------------------
                             1 Windows Fundamentals  Understand Windows
                                                     operating systems

                             2 Networking            Understand TCP/IP,
                               Fundamentals          DNS, DHCP, subnetting

                             3 Windows Command Line  Manage Windows using
                                                     CMD

                             4 PowerShell            Automate Windows
                                                     administration

                             5 Windows Server        Install and configure
                               Fundamentals          servers

                             6 Storage and File      Manage disks, files,
                               Services              permissions

                             7 Active Directory      Manage users, groups,
                                                     domains

                             8 Group Policy          Configure centralized
                                                     security

                             9 DNS and DHCP          Manage network
                                                     services

                            10 Hyper-V               Create and manage
                                                     virtual machines

                            11 Server Monitoring     Troubleshoot Windows
                                                     infrastructure

                            12 Windows Server        Harden servers
                               Security              

                            13 Active Directory      Understand
                               Security              identity-based
                                                     attacks

                            14 Windows Endpoint      Understand malware
                               Security              detection

                            15 Windows Event Logs    Analyze security
                                                     events

                            16 SIEM                  Monitor security logs

                            17 Detection Engineering Build detection rules

                            18 Threat Hunting        Investigate
                                                     suspicious activities

                            19 Incident Response     Handle security
                                                     incidents

                            20 Final Project         Build a secured
                                                     Windows enterprise
                                                     lab
  ------------------------------------------------------------------------

------------------------------------------------------------------------

# 8. Suggested 12-week study schedule

> \[!calendar\] Schedule assumptions This is a suggested schedule
> assuming roughly 2 hours per day. Adjust it to your course duration,
> prior knowledge, and lab access.

## Week 1--2 --- Foundation

-   [ ] Windows fundamentals
-   [ ] CMD
-   [ ] PowerShell basics
-   [ ] Networking
-   [ ] TCP/IP
-   [ ] Subnetting

## Week 3--4 --- Server

-   [ ] Windows Server installation
-   [ ] Server configuration
-   [ ] Storage
-   [ ] File servers
-   [ ] DNS
-   [ ] DHCP

## Week 5--6 --- Identity

-   [ ] Active Directory
-   [ ] Domain Controllers
-   [ ] Users and groups
-   [ ] Group Policy
-   [ ] Kerberos
-   [ ] Replication

## Week 7--8 --- Infrastructure

-   [ ] Hyper-V
-   [ ] Virtualization
-   [ ] Server monitoring
-   [ ] Backup
-   [ ] Failover clustering concepts

## Week 9--10 --- Security

-   [ ] Windows hardening
-   [ ] Active Directory security
-   [ ] Microsoft Defender
-   [ ] Event Viewer
-   [ ] Windows auditing

## Week 11--12 --- SOC

-   [ ] SIEM
-   [ ] Windows log analysis
-   [ ] Detection rules
-   [ ] Threat hunting
-   [ ] Incident response
-   [ ] Final lab project

------------------------------------------------------------------------

# 9. Certification pathway

If the goal is to learn MCSA topics and pursue a current Microsoft
certification, review Microsoft's current Windows Server certification
pathway.

-   Legacy MCSA Windows Server 2016: exams 70-740, 70-741, and 70-742.
-   Modern pathway historically associated with Windows Server Hybrid
    Administrator Associate: AZ-800 and AZ-801.
-   Official certification information: [Microsoft Windows Server Hybrid
    Administrator](https://learn.microsoft.com/en-us/certifications/windows-server-hybrid-administrator/)
-   Official training: [Microsoft
    Learn](https://learn.microsoft.com/en-us/training/)

> \[!warning\] Verify current status Certification names, exam
> availability, and retirement dates can change. Use Microsoft's
> official certification pages to verify the current pathway before
> registering.

------------------------------------------------------------------------

# 10. Final project --- Secured Windows enterprise lab

## Project objective

Build and document a small Windows enterprise environment, then secure
and monitor it.

### Infrastructure requirements

-   [ ] Windows Server Domain Controller
-   [ ] Active Directory domain
-   [ ] DNS
-   [ ] DHCP
-   [ ] Windows domain client
-   [ ] File server
-   [ ] Organizational Units
-   [ ] Domain users and groups
-   [ ] Group Policy security settings
-   [ ] Windows Firewall configuration
-   [ ] Windows auditing
-   [ ] SIEM log collection
-   [ ] Detection rules
-   [ ] Incident investigation write-up

### Deliverables

-   [ ] Network diagram
-   [ ] Server inventory
-   [ ] IP addressing plan
-   [ ] Active Directory structure diagram
-   [ ] GPO configuration notes
-   [ ] Security hardening checklist
-   [ ] SIEM dashboard screenshots
-   [ ] Detection rule examples
-   [ ] Incident report
-   [ ] Lessons learned

### Suggested project folder structure

``` text
Windows-Enterprise-Lab/
├── README.md
├── diagrams/
│   ├── network-topology.md
│   └── active-directory-structure.md
├── installation/
│   └── windows-server-setup.md
├── administration/
│   ├── users-and-groups.md
│   ├── dns-dhcp.md
│   ├── file-server.md
│   └── group-policy.md
├── security/
│   ├── hardening-checklist.md
│   ├── audit-policy.md
│   └── firewall-rules.md
├── monitoring/
│   ├── event-ids.md
│   ├── siem-setup.md
│   └── detection-rules.md
└── incident-response/
    └── sample-investigation.md
```

------------------------------------------------------------------------

# 11. Glossary

  Term       Definition
  ---------- ---------------------------------------------------
  AD DS      Active Directory Domain Services
  ACL        Access Control List
  ACE        Access Control Entry
  CA         Certificate Authority
  DC         Domain Controller
  DHCP       Dynamic Host Configuration Protocol
  DNS        Domain Name System
  DFS        Distributed File System
  GPO        Group Policy Object
  GPT        GUID Partition Table
  Hyper-V    Microsoft virtualization platform
  Kerberos   Network authentication protocol
  LDAP       Lightweight Directory Access Protocol
  MFA        Multi-Factor Authentication
  NTFS       Windows file system
  NTLM       Windows authentication protocol
  PKI        Public Key Infrastructure
  RADIUS     Remote Authentication Dial-In User Service
  RDP        Remote Desktop Protocol
  RSAT       Remote Server Administration Tools
  SIEM       Security Information and Event Management
  SOC        Security Operations Center
  SID        Security Identifier
  SMB        Server Message Block
  SPN        Service Principal Name
  SYSVOL     Shared domain folder for Group Policy and scripts
  TGT        Ticket Granting Ticket
  UAC        User Account Control
  WEF        Windows Event Forwarding

------------------------------------------------------------------------

# 12. Progress dashboard

## Overall learning checklist

-   [ ] Windows Fundamentals
-   [ ] Windows Administration
-   [ ] CMD
-   [ ] PowerShell
-   [ ] Networking Fundamentals
-   [ ] Windows Server Fundamentals
-   [ ] Server Installation and Configuration
-   [ ] Storage and File Services
-   [ ] Backup and Recovery
-   [ ] Active Directory
-   [ ] Users and Groups
-   [ ] Group Policy
-   [ ] Authentication
-   [ ] Replication
-   [ ] AD CS
-   [ ] DNS
-   [ ] DHCP
-   [ ] RRAS
-   [ ] Network Security
-   [ ] Hyper-V
-   [ ] Failover Clustering
-   [ ] Deployment and Automation
-   [ ] Server Monitoring
-   [ ] Windows Security Architecture
-   [ ] Server Hardening
-   [ ] Access Control
-   [ ] Windows Auditing
-   [ ] Active Directory Security
-   [ ] Microsoft Defender
-   [ ] Malware Analysis Fundamentals
-   [ ] Incident Response
-   [ ] SIEM
-   [ ] Windows Log Analysis
-   [ ] Detection Engineering
-   [ ] Threat Hunting
-   [ ] Windows Server Lab
-   [ ] Final Project

## Optional Dataview dashboard

> \[!plugin\] Dataview plugin The following is an optional Obsidian
> community-plugin feature. It works best when you create separate topic
> notes and give them properties such as `status`, `category`, and
> `tags`.

``` dataview
TABLE status, difficulty, category
FROM #windows OR #windows-server OR #cybersecurity
SORT status ASC
```

### Optional task query

``` dataview
TASK
FROM this
WHERE !completed
```

------------------------------------------------------------------------

# Learning priorities for a cybersecurity career

> \[!summary\] Recommended focus Prioritize Networking → Windows
> Administration → Windows Server → Active Directory → PowerShell →
> Windows Security → Windows Logs → SIEM → Detection Engineering →
> Incident Response.

The most important practical milestone is to build a Windows Server
domain with a Domain Controller, a Windows client, domain users, Group
Policies, DNS, and a SIEM that collects security logs. This lab connects
a large portion of Windows administration and cybersecurity knowledge.

## Reference links

-   [Microsoft Learn](https://learn.microsoft.com/en-us/training/)
-   [Windows Server
    documentation](https://learn.microsoft.com/en-us/windows-server/)
-   [Windows Server Hybrid Administrator
    certification](https://learn.microsoft.com/en-us/certifications/windows-server-hybrid-administrator/)
-   [Microsoft Security
    documentation](https://learn.microsoft.com/en-us/security/)
-   [MITRE ATT&CK](https://attack.mitre.org/)

------------------------------------------------------------------------

```{=html}
<!-- Obsidian comment: Use this note as the roadmap hub. Create child notes from wikilinks as you study. -->
```
\^mcsa-roadmap
