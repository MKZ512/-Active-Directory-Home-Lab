# Windows Active Directory Home Lab Environment

##  Project Overview
This project demonstrates the deployment, configuration, and management of a secure Windows Active Directory (AD) enterprise environment inside a virtualized home lab. The goal was to build a realistic corporate infrastructure to practice systems administration, implement Group Policies (GPOs), and understand enterprise-level identity and access management (IAM).

##  Lab Topology & Components
- **Hypervisor:** VMware Workstation / VirtualBox
- **Domain Controller (DC):** Windows Server 2019/2022
  - **Hostname:** `DC-01`
  - **Domain Name:** `zahran.local`
- **Workstations (Clients):** Windows 10 Enterprise (Joined to the domain)

## Step-by-Step Configuration

### Phase 1: Windows Server & AD DS Installation
1. Installed Windows Server on a virtual machine and configured static IP provisioning.
2. Promoted the server to a **Domain Controller** by installing the **Active Directory Domain Services (AD DS)** and DNS Server roles.

### Phase 2: Organization Architecture (OUs, Users, and Groups)
1. Created a custom **Organizational Unit (OU)** structure mimicking a real company hierarchy (e.g., IT, HR, Finance).
2. Created standard user accounts and administrative service accounts.
3. Implemented Security Groups to manage permissions effectively.

### Phase 3: Group Policy Enforcement (GPOs)
To secure the network environment, I created and linked several **Group Policy Objects (GPOs)** to specific OUs:
- **Interactive Logon Banner:** Enforced a legal warning banner during user login.
- **Password Policy:** Enforced strong password complexity requirements, minimum length, and account lockout thresholds.
- **Windows Defender / Firewall Rules:** Enforced baseline security settings across all domain-joined workstations.

##  Verification & Testing
1. Booted up the Windows 10 Client machine, configured its DNS to point to the Domain Controller, and successfully **joined the machine to the domain**.
2. Logged in using one of the newly created standard user accounts.
3. Verified that the GPOs were successfully applied to the client machine using `gpresult /r` in the command prompt.

##  Key Takeaways & Skills Demonstrated
- Enterprise Identity & Access Management (IAM).
- DNS Server configuration and troubleshooting within Windows environments.
- Understanding the principle of least privilege through proper Group Policy management.
- Hardening corporate network systems against unauthorized access.
