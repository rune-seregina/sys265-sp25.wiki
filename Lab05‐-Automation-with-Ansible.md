**Objective** <br></br>
In this lab I learned to work with Ansible, a software for IT management and automation. To do so, I deployed 3 new machines, controller (Ubuntu), and Ansible 1 and Ansible 2 which each ran their own web service configured through Ansible. I also played with more SSH/RSA configurations such as passwordless sudo elevation and OpenSSH.
***
**Table of Contents**
* Intro
  * [Vocab](#vocab)
  * [Resources Used](#resources-used)
  * [IP Assignments](#ip-assignments)
  * [Accounts](#accounts)

* Technical Content
  * [New Networking (controller, ansible01, ansible02)](#new-networking)
  * [Elevation and SSH Without a Password](#elevation-and-ssh-without-a-password)
  * [Testing Ansible](#testing-ansible)
  * [Webmin Playbook Installation (ansible02)](#webmin-playbook-installation-ansible02)
  * [Apache Server Configuration (ansible01)](#apache-server-configuration)
  * [Getting Windows (mgmt01) Ready for Ansible](#getting-mgmt01-ready-for-ansible)
  * [Getting Windows (wks01) Ready for Ansible](#getting-wks01-ready-for-ansible)
  * [Installing Windows Software](#intalling-windows-software)
  * [View Chocolatey Installs](#view-chocolatey-installs)

* Conclusion
  * [Troubleshooting](#troubleshooting)
  * [Reflection](#reflection-)
***
#### **Vocab**
* Ansible: An open-source automation software for configuring systems, deploying applications, and managing configurations
  * Ansible Playbook: a file that contains a set of instructions for automating tasks on remote hosts
  * .yml files are used for writing configuration files
* Deployer:a dedicated user account with the necessary permissions to initiate the process of deploying software applications or updates to a server or network
* suduoers & sudoers.d: controls which users have the ability to execute commands with root privileges (superuser access) using the "sudo" command .d allows for configurations to be made to sudoers without directly editing the file
* Webmin: web based tool for managing unix servers
* OpenSSH: open-source version of SSH for cross-platform management
* Chocolatey: software for software management automation
*** 
#### **Resources used:**
* SYS255 Labs: https://docs.google.com/document/d/1fGtUcwb7131nRH1fk4nGSGXXOA4GkZb4n1snCJmlGeU/edit?tab=t.0#heading=h.2ijma45asmp2
* SYS265 Labs: https://docs.google.com/document/d/1549pq-JNdN6JLoh6C89aoi4PEQvcrqgThyiJgsuOAIE/edit?usp=sharing
* Perplexity AI
***
#### **IP Assignments:**
* WAN IP (synonymous with fw interface 1/em0): 10.0.17.117/24
* LAN IP (synonymous with fw interface 2/em1): 10.0.5.2/24
* Upstream Gateway: 10.0.17.2/24
* wks01-rune IP: 10.0.5.100/24
* wks01/ad01/mgmt01/web01/nmon01/docker01/controller/ansible01/ansible02 default gateway: 10.0.5.2/24
* ad01-rune ip: 10.0.5.5/24
* mgmt01-rune ip: 10.0.5.10/24
* web01-rune ip: 10.0.5.150/24 (or as configured by DHCP)
* nmon01-rune ip: 10.0.5.11/24
* docker01-rune ip: 10.0.5.12/24
* controller-rune ip: 10.0.5.90/24
* ansible01-rune ip: 10.0.5.91/24
* ansible02-rune ip: 10.0.5.92/24
***
#### **Accounts:**
* rune.seregina-loc: password A (local admin. wks01)
* RUNE\Administrator: password A (domain admin)
* rune.seregina & rune.seregina1: password A (domain named users)
* rune.seregina-adm: password A (domain named admin)
* rune@nmon01: password A (nmon01 sudo user)
* rune@web01: password A (web01 sudo user)
* rune@docker01: password A
* rune@controller: password A
* deployer@controller: password C
* deployer@ansible01: password C
* deployer@ansible02: password C
***
#### **New Networking**
* Bye-bye web01, nmon01, and docker01!
* Hello controller, ansible01, and ansible02
* Controller:
  * `sudo useradd -s rune`
  * `sudo passwd rune`
  * `sudo usermod -aG sudo rune`
  * `sudo useradd -s deployer`
  * `sudo passwd deployer`
  * `sudo usermod -aG sudo deployer`
  * `sudo hostnamectl set-hostname controller-rune`
  * `sudo vi /etc/netplan/00-installer-config.yaml`
  * ![image](https://github.com/user-attachments/assets/e29402aa-9605-4e66-9a81-68d19bad0c65)
  * `sudo netplan apply`
* Ansible 1 & 2
  * `sudo useradd deployer`
  * `sudo passwd deployer`
  * `sudo usermod -aG wheel deployer`
  * `nmtui`
      * ![image](https://github.com/user-attachments/assets/00080701-6a12-4801-a9f5-e88ff9bfd3a6)
* Testing:
  * ![image](https://github.com/user-attachments/assets/4c12a90a-df79-4e1d-a7d9-11895b06ed38)
  * ![image](https://github.com/user-attachments/assets/06cb051d-bcd1-44bd-9645-b3565655fb50)
***
#### **Elevation and SSH Without a Password**
* On controller, ansible01, and ansible02:
  * `cd /etc/sudoers.d`
  * `vi sys265`
```
deployer     ALL=(ALL)     NOPASSWD: ALL
```
* On deployer@controller
  * `ssh-keygen -t rsa -C sys265`
    * Enter a passphrase (Password B)
  * `eval $(ssh-agent)`
  * `ssh-add -t 14400`
  * `ssh-copy-id deployer@ansible01-rune && ssh-copy-id deployer@ansible02-rune`
  * ![image](https://github.com/user-attachments/assets/87b58b37-78cb-4921-9dc9-681ad30c4116)
***
#### **Testing Ansible**
* Install Ansible 
  * `sudo apt install ansible sshpass python3-paramiko`
* Creating directory structure
  * `mkdir -p ansible/roles`
  * `cd ansible`
  * `echo ansible01-rune >> inventory.txt`
  * `echo ansible-02-rune >> inventory.txt`
  * `cat inventory.txt`
* Testing Ansible commands
  * `ansible all -m ping -i inventory.txt`
  * `ansible all -a id -i inventory.txt`
  * `ansible -all -a hostname -i inventory.txt`
  * `ansible all -a uptime -i inventory.txt`
  * `ansible all -a "df -h" -i inventory.txt`
  * ![image](https://github.com/user-attachments/assets/dc83ff75-b607-485d-9156-4e5756fbcdb8)
* Categorizing by type
  * Make categories as follows
```
[apache]
ansible01-rune
[webmin]
ansible02-rune
```
***
#### **Webmin Playbook Installation (ansible02)**
* `cd ~/ansible`
* `ansible-galaxy install semuadmin -p roles/`
* `nano roles/webmin.yml`
```
---
- name: webmin SYS265
  hosts: webmin
  become: true
  vars:
    install_utilities: false
    firewald_enable: true
  roles:
  - semuadmin.webmin

  tasks:
  - name: add firewall rule
    firewalld:
      port: 10000/tcp
      permanent: true
      state: enabled
```
* `nano roles/webmin.yml`
* http://ansible02-rune.rune.local:10000
* ![image](https://github.com/user-attachments/assets/66ce344c-5597-46be-b0fe-f009fcda5d77)
***
#### **Apache Server Configuration**
* found role: https://galaxy.ansible.com/ui/standalone/roles/allanroque/deploy_apache_server/
* `ansible-galaxy role install allanroque.deploy`
* make sure ansible01-rune is in the "apache" category in inventory.txt
* `nano roles/apache.yml`
```
---
- hosts: apache
  become: true
  roles:
  - role: allanroque.deploy_apache_server

  tasks:
  - name: add firewall port http
    firewalld:
      port: 80/tcp
      permanent: true
      state: enabled
```
* `ansible-playbook -i inventory.txt roles/apache.yml`
* http://ansible01-rune
* ![image](https://github.com/user-attachments/assets/f40413eb-2727-4955-96df-4d923bb24887)
***
#### **Getting MGMT01 Ready for Ansible**
* OpenSSH Server
  * `Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0`
  * `Start-Service sshd`
  * `Set-Service -Name sshd StartupType 'Automatic'`
  * `Set-ItemProperty "HKLM:\Software\Microsoft\Powershell\1\ShellIds" -Name ConsolePrompting -Value $true`
  * `New-ItemProperty -Path HKLM:\SOFTWARE\OpenSSH -Name DefaultShell -Value "C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe" -PropertyType String -Force`
* SSH from controller01
  * syntax: ssh user@domain@hostname
  * `ssh rune.seregina-adm@rune.local@mgmt01-rune`
  * ![image](https://github.com/user-attachments/assets/62986821-81e5-40d2-ada1-7737274e3333)
* Add mgmt01-rune to inventory.txt
  * `ssh rune@controller-rune`
  * `sudo su - deployer`
  * `cd ~/ansible`
  * `nano inventory.txt`
```
[apache]
ansible01-rune
[webmin]
ansible02-rune
[windows]
mgmt01-rune
[windows:vars]
ansible_connection=ssh
ansible_shell_type=powershell
ansible_user=rune.seregina@rune.local
ansible_ssh_common_args='-o StrictHostKeyChecking=no -o UserKnownHostsFile=/dev/null
```
* `ansible windows -i inventory.txt -m win_ping -u rune.seregina-adm@rune.local --askpass`
***
### **Get wks01 Ready for Ansible**
* Repeat OpenSSH installation on wks01
  * additionally, add firewall rules to allow ICMPv4 (pings) and allow SSH
  * ![image](https://github.com/user-attachments/assets/59877c4e-5de7-4a81-9e58-cceca98c5d50)
  * ![image](https://github.com/user-attachments/assets/7186657c-b7a1-4b18-a7f4-f733a8f1adfa)
* Add wks01 to Windows category in inventory.txt
* Test win_ping again
  * ![image](https://github.com/user-attachments/assets/b1e9bacc-4137-45af-916c-f0eda95eae3e)
```
[windows]
mgmt01-rune
wks01-rune
```
***
#### **Installing Windows Software**
* Install Chocolatey on mgmt01 and wks01 using this guide: https://chocolatey.org/install
* Create ~/ansible/roles/windows_software.yml
```
---
- name: install windows applications
  hosts: windows
  tasks:
    - name: install chocolatey
      win_chocolatey:
        name: chocolatey
        state: present
      become: yes
      become_user: Administrator@rune.local

    - name: Install Firefox, 7zip, and Notepad
      win_chocolatey:
        name:
        - firefox
        - 7zip
        - notepadplusplus
        state: present
      become: yes
      become_user: Administrator@rune.local
```
* add more windows:vars
```
[apache]
ansible01-rune
[webmin]
ansible02-rune
[windows]
mgmt01-rune
wks01-rune
[windows:vars]
ansible_connection=ssh
ansible_shell_type=powershell
ansible_ssh_common_args='-o StrictHostKeyChecking=no'
ansible_become=yes
ansible_become_method=runas
ansible_become_user=Administrator@rune.local
```
* run `ansible-playbook -i inventory.txt roles/windows_software.yml -u Administrator@rune.local --askpass`
***
#### **View Chocolatey Installs**
* ![image](https://github.com/user-attachments/assets/829c9479-3f10-47fb-a360-5037e4b4f910)
***
#### **Troubleshooting**
* I used the useradd command to add the named sudo users and deployer users on controller, ansible01, and ansible02, which had some errors with not creating home directories for users. I bypassed this by using `mkdir /home/(user)` and `chown user:user /home/user`, but then I noticed the name was not showing up in the command line. I found this link:
* https://askubuntu.com/questions/388440/why-is-there-no-name-showing-at-the-command-line
* Following this link, I ran the following command for my accounts: `sudo chsh -s /bin/bash user`
* The webmin playbook off Ansible Galaxy was configured to be for Debian and not Rocky Linux. I changed the configuration file located at ~/ansible/roles/semuadmin.webmin/tasks/webmin.yml to reflect the correct OS to fix this.
* I could not install the OpenSSH Server on mgmt01 with an error saying "Add-WindowsCapability : The service cannot be started, either because it is disabled or because it has no enabled devices associated with it." This turned out to be an issue with wuauserv, Microsoft's download/installation service, which was stopped. Here are the commands I ran to troubleshoot/fix this:
  * `Get-Service wuauserv | Select-Object Name, Status, StartType (returned: Disabled)`
  * `Set-Service wuauserv -StartupType Automatic`
  * `Start-Service wuauserv`
* I had to try SO many things to get windows_software.yml to work properly on mgmt01 and wks01. First, I had to install chocolatey on both these machines (which returned an error where I had to install another software for this to work). After this I still get permissions errors when running the Ansible command for installs. I tried:
  * Restarting sshd service (`Restart-Service sshd`)
  * Checking Firewall Rule (`Get-NetFirewallRule -Name *OpenSSH-Server* | Select Name, Enabled`)
  * adding more Windows Vars for inventory.txt including ansible_become methods
  * Checking verbose ansible-playbook as well as checking Chocolatey logs for errors
  * Checking file permissions for chocolatey (`(Get-Acl -Path "C:\ProgramData\chocolatey").Access | Format-Table IdentityReference,FileSystemRights,AccessControlType,IsInherited -AutoSize`)
  * Deleting and reinstalling Chocolatey
  * Using the Domain admin and not the named administrator account 
***
#### **Reflection** <br></br>
I personally did not working with Ansible, it was incredibly difficult to find compatible roles that actually worked (I must have tried 20...). Understanding the requirements and necessary syntax of the .yml file was also difficult. Overall, I am struggling with this topic more-so than other topics. Also, oh my god, what an absolute headache this was for Windows. I spent 12 hours and barely maneged to get things to work properly on Windows. Never again...
* ![image](https://github.com/user-attachments/assets/52b7bfc8-a688-4cf2-b930-5594acf36453)
