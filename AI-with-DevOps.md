Perplexity AI Recommendations:
***
**Theme 1: Foundational Configuration Enforcement**
* System Administration
1. ___Time Synchronization Enforcement___
2. Service Baseline Configuration
* System Hardening
1. ___Firewall Baseline Rules___
2. User Account Security
* AD DS GPO Hardening
1. ___Password Complexity Requirements___
2. Disable LM Hash Storage
3. Audit Policy Enforcement

<br></br>

**Theme 2: Automated Compliance Checks**
* System Administration
1. Log Rotation Automation
2. Software Inventory Management
* System Hardening
1. ___SSH Hardening___
2. Filesystem Protections
* AD DS GPO Hardening
1. Disable Guest Account Access
2. Restrict Removable Media
3. ___Enforce Disk Auditing/Encryption___

<br></br>

**Theme 3: Security Baseline Implementation**
* System Administration
1. Disk Configuration Auditing
2. ___DNS Configuration Validation___
* System Hardening
1. Kernel Parameter Hardening
2. Service Principal Restriction
* AD DS GPO Hardening
1. Screensaver Timeout Enforcement
2. Disable Control Panel Access
3. Network Security Policies

<br></br>

**Theme 4: Operational Security Automation**
* System Administration
1. Backup Configuration
2. Network Configuration Audit
* System Hardening
1. Audit Policy Configuration
2. Privilege Restruction
* AD DS GPO Hardening
1.  Disable autorun
2. User Rights Assignment
3. Software Restriction

<br></br>

**Theme 5: Defense in Depth Implementation**
* System Administration
1. Endpoint Protection
2. Scheduled Task Security
* System Hardening
1. Application Control
2. Share Permissions
* AD DS GPO Hardening
1.  PowerShell Restriction
2. Logon Warning Banner
3. Network Access Restriction
***
**Successful Playbook run:**
* https://github.com/rune-seregina/sys265-sp25/blob/main/ansible/hardening_playbook.yml
  * (Errors only because I was using one playbook to run commands across all machines even if some were only for the Windows machines or CentOS machines).
* ![image](https://github.com/user-attachments/assets/515b54f4-f6f4-4d54-876b-9b704fafaec7)
* ![image](https://github.com/user-attachments/assets/91dfa943-a442-40d1-bbb3-9dd800b5aeb1)
  * It took some troubleshooting for the Windows, and I forgot to take a screenshot of the changes occurring on ansible01 and ansible02 so they show no changes but the playbook did apply.
***
**Element Implementation:**
<br></br>
1. Time Synchronization Enforcement
* CentOS:
    * ![image](https://github.com/user-attachments/assets/a0f69d67-4429-4b9b-9675-6bcfaebb7ca0)
    * ![image](https://github.com/user-attachments/assets/95d85e9c-0689-4984-bfc8-cfc2837dc9a4)
  * Saves yum module (ansible.builtin.yum) output into a variable named ntp_install (including chronyd, an implementation of the Network Time Protocol (NTP)).
  * Manual Verification:
    * ![image](https://github.com/user-attachments/assets/5f46e5ad-aefa-4a6f-9db9-d3c7774aab51)
* Windows:
    * ![image](https://github.com/user-attachments/assets/06988a68-023b-455d-89fb-5393362c2554)
    * ![image](https://github.com/user-attachments/assets/4699aa91-103c-46ce-ad33-3f40bfad7509)
  * Ensures that the win_service/w32time module is running and configured (setting start mode to auto and making sure the state is started)
  * Manual Verification:
    * ![image](https://github.com/user-attachments/assets/47f592f2-54f3-48e3-aefb-c6772a8fee87)
    * (Using Administrator account as I had some issues with getting OpenSSH/win_ping/ansible to work using the named admin account… will avoid in the future)
***
1. Firewall Baseline Rules
* Windows:
    * ![image](https://github.com/user-attachments/assets/f3b174a4-64f7-4f04-b785-4e718116c36b)
    * ![image](https://github.com/user-attachments/assets/7f5cd45e-e303-4e0f-b555-225b64360f2e)
  * Blacks inbound TCP traffic on port 445 (used by SMB protocol) using Windows Defender Firewall.
  * Manual Vertification:
    * ![image](https://github.com/user-attachments/assets/a3159314-9a29-4141-a29c-4c552ef13f42)
    * ![image](https://github.com/user-attachments/assets/a6131e04-895d-4222-966e-3152df8c2285)
* CentOS:
    * ![image](https://github.com/user-attachments/assets/9968e94a-9088-471a-ac2e-402f6db063c7)
    * ![image](https://github.com/user-attachments/assets/c098df3c-0f60-4c0f-b68f-d90a5c529ba9)
  * Uses ansible.posix.firewalld module to manage firewalld config on Linux systems, specifically enabled the SSH service permanently and immediately, and restricts SSH access to an internal trusted network
  * Manual Verification
    * ![image](https://github.com/user-attachments/assets/65ca97da-a278-4ff5-be79-ea264a7d8c47)
    * ssh is listed among allowed internal services
***
1. Password Complexity Requirements
* Windows:
    * ![image](https://github.com/user-attachments/assets/4bc96ddc-417b-42d0-bd53-ce66c8329c08)
    * ![image](https://github.com/user-attachments/assets/ab3eff03-14af-4583-84d1-6268a54dd9d2)
  * Enforces password complexity on wks01 and mgmt01 by setting PasswordComplexity to 1 (at least 6 characters long, and include 3 of the following: uppercase letters, lower case letters, numbers, and special characters).
  * Manual Verification:
    * ![image](https://github.com/user-attachments/assets/f9c1067b-c890-4094-ba54-d37451dfb5f9)
***
1. SSH Hardening
* CentOS:
    * ![image](https://github.com/user-attachments/assets/d74e429b-c491-4da4-a0bd-661bc1081480)
    * ![image](https://github.com/user-attachments/assets/bad886ee-cadd-4cf8-899d-87c692516d7e)
  * Sets a specific cipher list to use for SSH connections for improved security
  * Manual Verification:
    * ![image](https://github.com/user-attachments/assets/75cbf0ff-3b18-445a-9346-2621e7b5975b)
***
1. Disk Configuration Auditing
* CentOS: 
    * ![image](https://github.com/user-attachments/assets/c45ea13a-66be-4ac6-a3b1-a0bdc35fb79a)
    * ![image](https://github.com/user-attachments/assets/8c5ee468-8968-4df6-9713-bee97bd16de3)
  * Gathers information about disk partitions for auditing
* Windows:
    * ![image](https://github.com/user-attachments/assets/2d9fd8d0-2d4c-4170-82e3-43a586c71011)
    * ![image](https://github.com/user-attachments/assets/02e1653d-2349-4136-82ff-f2deedadfae6)
  * Checks BitLocker Drive Encryption status
*** 
2. DNS Configuration Validation
* Windows:
    * ![image](https://github.com/user-attachments/assets/337a466a-cf68-4bf3-90bc-d8c9e9a4285e)
    * ![image](https://github.com/user-attachments/assets/87912031-5ed0-442d-b3c9-267b86f361fb)
  * verifies DNS server settings by configuring all network adapters to use the DNS server 10.0.5.5
  * Manual Validation:
    * ![image](https://github.com/user-attachments/assets/1caf63fa-2473-4d0c-a259-b4c83cb2f264)

