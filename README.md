# Active Directory Home Lab

A fully functional Active Directory domain environment built in VMware Workstation to simulate a real-world corporate IT infrastructure. This project demonstrates hands-on skills in Windows Server administration, network configuration, Group Policy management, and remote administration.

---

## Project Goals

- Build a domain environment from scratch using Windows Server 2022
- Practice Active Directory administration including users, groups, and OUs
- Implement and test Group Policy Objects (GPOs)
- Simulate helpdesk scenarios using Remote Desktop and Remote Assistance
- Document the process for learning and portfolio purposes

---

## Lab Environment

### Virtual Machines

| VM | OS | Role |
|---|---|---|
| DC01 | Windows Server 2022 | Domain Controller, DNS, DHCP |
| WS01 | Windows 10 Pro | Domain-joined workstation |
| WS02 | Windows 10 Pro | Domain-joined workstation |

### Network Configuration

| Setting | Value |
|---|---|
| Platform | VMware Workstation (NAT) |
| Domain | corp.local |
| DC01 IP | 192.168.134.10 |
| Gateway | 192.168.134.2 |
| DHCP Scope | 192.168.134.50 - 192.168.134.100 |
| DNS | DC01 (192.168.134.10) |

---

## What Was Built

### Active Directory Structure
```
corp.local
└── Corp
    ├── IT
    │   ├── John Smith (jsmith)
    │   └── Jane Doe (jdoe)
    ├── HR
    │   ├── Bob Johnson (bjohnson)
    │   └── Sarah Williams (swilliams)
    ├── Finance
    │   ├── Mike Brown (mbrown)
    │   └── Lisa Davis (ldavis)
    ├── Computers
    │   ├── WS01
    │   └── WS02
    └── Groups
        ├── IT-Admins
        ├── HR-Staff
        └── Finance-Staff
```

### Group Policy Objects (GPOs)

| GPO | Linked To | Purpose |
|---|---|---|
| Password Policy | corp.local | Min 10 chars, complexity, 90-day expiry, 10-password history |
| Account Lockout Policy | corp.local | Lockout after 5 failed attempts, 30-minute duration |
| HR Desktop Policy | HR OU | Enforced desktop wallpaper for HR users |
| Remote Desktop Policy | Corp OU | Enabled RDP across all workstations |
| Remote Assistance Policy | Corp OU | Allowed IT-Admins to offer remote assistance |

---

## Key Tasks Performed

- Installed and configured Windows Server 2022 with Desktop Experience
- Promoted server to Domain Controller and created new AD forest
- Configured static IP, DNS, and DHCP with proper scope and exclusions
- Built OU hierarchy mirroring a real corporate department structure
- Created domain user accounts using enterprise naming conventions
- Configured security groups and implemented Role-Based Access Control (RBAC)
- Deployed and tested multiple GPOs at both domain and OU levels
- Enabled RDP and Remote Assistance via Group Policy
- Cloned workstation VM and rejoined domain with unique identity
- Troubleshot subnet mismatch and DNS misconfiguration issues
- Verified GPO application using `gpresult /r` and `gpupdate /force`

---

## Remote Administration

Simulated real helpdesk scenarios by:
- Connecting to workstations remotely via **Remote Desktop Protocol (RDP)** from DC01
- Using **Windows Remote Assistance (msra)** to view and control a workstation while the user remains logged in
- Managing files and settings on remote machines without physical access

---


## Skills Demonstrated

- Windows Server 2022 installation and administration
- Active Directory Domain Services (AD DS) design and management
- DNS and DHCP configuration and troubleshooting
- Group Policy Object (GPO) creation and deployment
- TCP/IP networking and subnetting fundamentals
- VMware Workstation virtualization and VM management
- Remote Desktop Protocol (RDP) and Windows Remote Assistance
- Command line administration and troubleshooting
- Role-Based Access Control (RBAC) with security groups

---

## Lessons Learned

- DNS is the backbone of Active Directory — workstations must point to the DC for DNS or domain join fails
- Subnet mismatches prevent VM communication even when both are set to NAT
- Group Policy is far more efficient than manual configuration for managing multiple machines
- Cloning VMs without Sysprep causes identity conflicts on the domain
- Remote Desktop creates a new session while Remote Assistance shares the existing one

---

## Future Plans

- [ ] Implement Fine-Grained Password Policies (PSOs)
- [ ] Set up a file server with NTFS and Share permissions
- [ ] Configure AD Recycle Bin
- [ ] Add a second Domain Controller for redundancy
- [ ] Implement and test account auditing via Event Viewer
- [ ] Explore PowerShell scripts for bulk user creation

---

*Built independently as a portfolio project to demonstrate practical IT administration skills.*
