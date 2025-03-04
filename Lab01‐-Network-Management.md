**Objective** <br></br>
In this lab, I configured SNMP Services on 3 of my machines: fw01, web01, and ad01. I also set up my networking monitoring machine, nmon01.  <br></br>
***
**Table of Contents**
* Intro
  * [Vocab](#vocab)
  * [Resources Used](#resources-used)
  * [IP Assignments](#ip-assignments)
  * [Accounts](#accounts)

* Technical Content
  * [Enabling SNMP on pfSense](#enabling-snmp-on-pfsense)
  * [nmtui (wks01 and nmon01)](#nmtui-wks01nmon01)
  * [Named sudo User and Disabling Root SSH (wks01 and nmon01)](#nmon01--web01---named-sudo-user-and-disabling-root-ssh)
  * [Installing & Testing SNMP Client on nmon01](#installing--testing-snmp-client-on-nmon01)
  * [Installing SNMPD on web01](#install-snmpd-on-web01)
  * [Installing SNMP Using Server Manager (mgmt01 and ad01)](#installing-snmp-using-server-manager)
  * [Remote Computer Management Error](#remote-computer-management-error)
  * [SNMP Service Security Properties](#snmp-service-security-properties)
  * [Querying ad01 From nmon01](#querying-ad01-from-nmon01)
  * [tcpdump](#tcpdump)

* Conclusion
  * [Troubleshooting](#troubleshooting)
  * [Reflection](#reflection)
***
#### **Vocab**
* SNMP: "Simple Network Management Protocol" industry standard management protocol designed for IP networks. Good for sharing information within a network. It uses UDP port 161/162 and is an application layer protocol that can monitor networks and detect faults. Its known to be easy to implement with minimal overhead, but does not scale well. https://www.geeksforgeeks.org/simple-network-management-protocol-snmp/
* snmpwalk: an SNMP application that uses the snmp utility "GETNEXT" to collect SNMP related data from a network or device, usually used to test or troubleshoot network devices and SNMP communication. https://www.solarwinds.com/resources/it-glossary/snmp-walk
* Community String: a sort of password or key used to authenticate communication in the SNMP protocol, and are an integral part of SNMP security. In this lab, we use a Read-Only community string which allow viewing of information about a device but does not grant the ability to make changes. In Linux, SNMP community strings are stored in /etc/snmp/snmpd.conf. https://blog.domotz.com/product-bytes/snmp-community-strings/
* Daemon: a program that runs in the background of the OS (as opposed to being under user control) and provides system services. In Linux, Daemon process names are usually a service name + d (eg. "snmpd"). https://en.wikipedia.org/wiki/Daemon_(computing)
* tcpdump: a Unix CLI tool that captures and prints content of network packets for analyzing network traffic https://en.wikipedia.org/wiki/Tcpdump
***
#### **Resources used:**
* SYS255 Labs: https://docs.google.com/document/d/1fGtUcwb7131nRH1fk4nGSGXXOA4GkZb4n1snCJmlGeU/edit#heading=h.23gysb7e448l <br></br>
* SYS265 Labs: https://docs.google.com/document/d/1549pq-JNdN6JLoh6C89aoi4PEQvcrqgThyiJgsuOAIE/edit?usp=sharing
* https://www.comparitech.com/net-admin/snmpwalk-examples-windows-linux/
***
#### **IP Assignments:**
* WAN IP (synonymous with fw interface 1/em0): 10.0.17.117/24
* LAN IP (synonymous with fw interface 2/em1): 10.0.5.2/24
* Upstream Gateway: 10.0.17.2/24
* wks01-rune IP: 10.0.5.100/24
* wks01/ad01/mgmt01 default gateway: 10.0.5.2/24
* ad01-rune ip: 10.0.5.5/24
* mgmt01-rune ip: 10.0.5.10/24
* web01-rune ip: 10.0.5.200/24
* nmon01-rune ip: 10.0.5.11
***
#### **Accounts:**
* rune.seregina-loc: password A (local admin. wks01)
* RUNE\Administrator: password A (domain admin)
* rune.seregina & rune.seregina1: password A (domain named users)
* rune.seregina-adm: password A (domain named admin)
* rune@nmon01: password A (nmon01 sudo user)
* rune@web01: password A (web01 sudo user)
***
#### **Enabling SNMP on pFsense**
* Navigate to pfSense via web interface (wks01: http://10.0.5.2)
* Service > SNMP
  * ![image](https://github.com/user-attachments/assets/5fcd4725-9576-4b5f-868c-07758aa3ef6c)
* Fill out Daemon
  * ![image](https://github.com/user-attachments/assets/b40b4cfc-bacb-4686-97ec-fda365b653c4)
***
#### **nmtui: wks01/nmon01**
* ![image](https://github.com/user-attachments/assets/389db823-b291-4bb3-ae3a-a122f2b1da5e)
***
#### **nmon01 & web01 - named sudo user and disabling root SSH**
* Named user
  * useradd rune
  * passwd rune
  * usermod -aG wheel rune
* Disabling Root SSH
  * Config is in the /etc/ssh/sshd_config file
    * vi /etc/ssh/sshd_config
  * Change PermitRootLogin from yes to no
  * Restart sshd
    * systemctl restart sshd
  * SSH from mgmt01 using "ssh rune@nmon01-rune" or "ssh rune@web01-rune"
***
#### **Installing & Testing SNMP Client on nmon01**
* sudo yum install net-snmp-utils
* test on firewall: snmpwalk -Os -c SYS265 -v2c fw01-rune system
    * ![image](https://github.com/user-attachments/assets/95e39198-be7a-462b-af90-4bfbc10f6a87)
  * Command breakdown: 
      * general syntax: snmpwalk -v[version] -c [community] [ip address] [OID] 
      * snmpwalk:  uses SNMP GETNEXT requests to query a network entity for information
      * -Os: shows last symbolic element of object ID of the SNMP variable being walked
      * -c: (community), the SNMP community string (SYS265 in this case)
      * -v2c: the SNMP version, in this case 2c
      * "fw01-rune" serves as they IP address since DNS can resolve this to an IP address
      * "system" is an OID, stating that the object is a system
***
#### **Install SNMPD on web01**
* ssh rune@web01-rune
* sudo yum install net-snmp-utils net-snmp
* backup default conf file
* sudo cp /etc/snmp/snmpd.conf /etc/snmp/snmpd2.conf
* config file
  * clear default config file
  * cp /dev/null /etc/snmp/snmpd.conf
  * verify: wc -c input.txt
  * new config:
  * ![image](https://github.com/user-attachments/assets/cfab7cd9-307c-4fbd-9fee-7cce75b3fc01)
* start, enable, & status
* sudo systemctl enable snmpd.service && sudo systemctl start snmpd.service && sudo systemctl status snmpd.service
* sudo firewall-cmd --permanent --add-port=161/udp OR sudo firewall-cmd --permanent --add-service=snmp
  * sudo firewall-cmd --reload
* Test from nmon01: snmpwalk -Os -c SYS265 -v2c web01-rune system
  * ![image](https://github.com/user-attachments/assets/97bdca18-906f-4ebf-b0e2-015b3a7ad691)
***
#### **Installing SNMP Using Server Manager**
* SNMP Services on AD01
  * On mgmt01 > Server Manager > All Servers > ad01 > Add Roles and Features > Find "SNMP Services" under Features > Install
    * ![image](https://github.com/user-attachments/assets/71c71402-582e-4be4-abd6-7aa6db583144)
* SNMP Tools-Remote Administration Feature of mgmt01**
  * On mgmt01 > Server Manager > All Servers > mgmt01 > Add Roles and Features > Find "SNMP Services" under Features > Click yes to this popup 
    * ![image](https://github.com/user-attachments/assets/7fba5769-e5cb-43dc-b30e-317df01e498c)
* SNMP tools can be found under Tools > Services > SNMP Service
  * ![image](https://github.com/user-attachments/assets/8c88f8f6-be1f-4a82-b378-0305674b6c97)
*** 
#### **Remote Computer Management Error**
* ![image](https://github.com/user-attachments/assets/ef136055-2b19-4d57-9102-a5bf461a3f8e)
* Fix:
  * Invoke remote PowerShell to ad01 from mgmt01 
    * Enter-PSSession ad01-rune
  * Set -NetFirewallRule -DisplayGroup "Remote Log Management" -Enabled True
***
#### **SNMP Service Security Properties**
* From ad01 > Computer Management > Services and Applications > Services > SNMP Service, I made the followign security adjustments:
  * ![image](https://github.com/user-attachments/assets/e2c258ac-8f91-481e-86a3-3ed4ad6ab336)
* I changed the Accepted community names to SYS265 with the rights READ ONLY
* I changed the hosts to accept SNMP packets from to nmon01-rune
* Restart SNMP Service
  * ![image](https://github.com/user-attachments/assets/b08f2489-8e02-41ec-85f2-0c9de2b4dba5)
***
#### **Querying ad01 from nmon01**
* ssh rune@nmon01-rune 
* Find out how much SNMP information is available
* snmpwalk -Os -c SYS265 -v2c ad01-rune | wc -l
  * ![image](https://github.com/user-attachments/assets/2f9a926e-26de-499f-b554-66861cd60fa7)
  * 12037 lines
* SNMP system values
  * snmpwalk -Os -c SYS265 -v2c ad01-rune system
  * ![image](https://github.com/user-attachments/assets/45ca41ed-bef6-4b4b-87b7-4f048bd63c2a)
***
#### **tcpdump**
* ssh rune@web01-rune
* sudo yum install tcpdump
* sudo tcpdump -i ens192 port 161 -c10 -AAA
* on second PowerShell window...
  * ssh rune@nmon01-rune
  * snmpwalk -Os -c SYS265 -v2c web01-rune system
* ![image](https://github.com/user-attachments/assets/ed8ee56d-c1dd-40ee-b5f5-6809c4ed5921)
***
#### **Troubleshooting**
* Even though I was logged into the named domain administrator account on mgmt01, I got an error stating that I did not have adequate permissions to add SNMP features. I ran Server Manager as administrator and used the domain administrator credentials to bypass this error.
* The tcpdump returned "command not found", so I realized that tcpdump was not present on my web01 server. To fix this, I installed tcpdump using "sudo yum install tcpdump" and reran the command.
***
#### **Reflection** <br></br>
This lab was a lot of setup rather than experimental or hands-on learning about the installed services, but my outside research was very helpful to explain the use of the tools we will be working with. I'm interested to see the continuation of this lab by installing and using a network monitoring system.