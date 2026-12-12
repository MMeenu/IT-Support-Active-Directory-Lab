# IT-Support-Active-Directory-Lab
# IT Support Home Lab: Windows Server & Active Directory

## 📋 Project Overview
A virtualized corporate network environment built to simulate Level 1/Level 2 IT support administration, Active Directory management, DNS/DHCP configuration, and end-user troubleshooting.

## 🖥️ Lab Architecture & IP Plan

| Hostname | Role | Operating System | IP Address | Subnet Mask | DNS Server |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **DC01_Windows Server 2025** | Domain Controller / DNS | Windows Server 2025 | `192.168.10.10` | `255.255.255.0` | `127.0.0.1` |
| **CLIENT01_WIN10** | Employee Workstation | Windows 10 | `192.168.10.20` | `255.255.255.0` | `192.168.10.10` |

- [ ] Download the interactive Packet Tracer file: [IT_Support_Lab_Topology.pkt]
  ![Lab Network Topology](screenshots/00-network-topology.png)

  ![DNS and Connectivity Verification](screenshots/00-dns-ping-verification.png)

## 🛠️ Build & Configuration Steps
- [ ] Created isolated virtual network (`IT_support_lab`)
- [ ] Installed Windows Server & promoted `DC01_Windows Server 2025` to Domain Controller (`lab.local`)
- [ ] Active Directory Forest / Domain:** `lab.local`
- [ ] NetBIOS Domain Name:** `LAB`
- [ ] Configured Organizational Units (OUs), security groups, and test user accounts
- [ ] Joined `CLIENT01_WIN10` to the `lab.local` domain
## 🎫 Help Desk Scenarios Simulated
1. **User Onboarding & OU Placement:** *(Add notes & screenshot link here)*
2. **Password Reset & Account Unlock:** *(Add notes & screenshot link here)*
3. **Mapped Network Drive via Group Policy (GPO):** *(Add notes & screenshot link here)*

## 📸 Proof of Work
*(Upload screenshots to the `/screenshots` folder and link them here)*

## Completed Milestones

### Phase 1: Network Design & Environment Setup
- Initialized Git repository to document architecture, configurations, and troubleshooting steps.
- Designed and tested a baseline LAN topology in **Cisco Packet Tracer**.
- Provisioned **Windows Server 2025** (`DC01`) and **Windows 10** (`CLIENT01`) virtual machines on an isolated **Internal Network** to prevent DHCP/DNS conflicts with the host network.

### Phase 2: Domain Controller & Active Directory Deployment (`DC01`)
- Renamed the server host to `DC01` prior to role installation.
- Assigned static IPv4 configuration (`192.168.10.10/24`).
- Installed **Active Directory Domain Services (AD DS)** and **DNS Server** roles via Server Manager.
- Promoted `DC01` to the primary Domain Controller for a new forest (`lab.local`).

### Phase 3: Workstation Configuration & Domain Join (`CLIENT01`)
- Assigned static IPv4 configuration (`192.168.10.20/24`) and pointed Preferred DNS to `DC01` (`192.168.10.10`).
- Renamed the workstation to `CLIENT01` and joined it to the `lab.local` domain via `sysdm.cpl`.
- Verified domain authentication (`Sign in to: LAB`) on the Windows 10 login screen.


## Upcoming Tasks
- [ ] Design Organizational Unit (OU) structure (`Departments`, `Workstations`, `Service Accounts`)
- [ ] Create standard domain user accounts and role-based Security Groups
- [ ] Practice common L1/L2 IT support tickets (password resets, account lockouts, access permissions)
- [ ] Configure and deploy Group Policy Objects (GPOs) to `CLIENT01`
