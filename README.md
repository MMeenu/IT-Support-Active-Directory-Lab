# IT-Support-Active-Directory-Lab
# IT Support Home Lab: Windows Server & Active Directory

## 📋 Project Overview
A virtualized corporate network environment built to simulate Level 1/Level 2 IT support administration, Active Directory management, DNS/DHCP configuration, and end-user troubleshooting.

## 🖥️ Lab Architecture & IP Plan

| Hostname | Role | Operating System | IP Address | Subnet Mask | DNS Server |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **DC01_Windows Server 2025** | Domain Controller / DNS | Windows Server 2022 | `192.168.10.10` | `255.255.255.0` | `127.0.0.1` |
| **CLIENT01_WIN10** | Employee Workstation | Windows 10/11 | `192.168.10.20` | `255.255.255.0` | `192.168.10.10` |

- [ ] Download the interactive Packet Tracer file: [IT_Support_Lab_Topology.pkt]
  ![Lab Network Topology](screenshots/00-network-topology.png)

  ![DNS and Connectivity Verification](screenshots/00-dns-ping-verification.png)

## 🛠️ Build & Configuration Steps
- [ ] Created isolated virtual network (`CorpLabNet`)
- [ ] Installed Windows Server & promoted `DC01_Windows Server 2025` to Domain Controller (`corp.local`)
- [ ] Configured Organizational Units (OUs), security groups, and test user accounts
- [ ] Joined `CLIENT01_WIN10` to the `corp.local` domain

## 🎫 Help Desk Scenarios Simulated
1. **User Onboarding & OU Placement:** *(Add notes & screenshot link here)*
2. **Password Reset & Account Unlock:** *(Add notes & screenshot link here)*
3. **Mapped Network Drive via Group Policy (GPO):** *(Add notes & screenshot link here)*

## 📸 Proof of Work
*(Upload screenshots to the `/screenshots` folder and link them here)*
