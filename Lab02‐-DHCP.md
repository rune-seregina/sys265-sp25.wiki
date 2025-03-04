**Objective** <br></br>
Configure ad01 to be a DHCP server and configure wks01 to receive DHCP services from ad01.
***
**Table of Contents**
* Intro
  * [Resources Used](#resources-used)
  * [IP Assignments](#ip-assignments)
  * [Accounts](#accounts)

* Technical Content
  * [Adding DHCP Server on ad01](#adding-dhcp-server-on-ad01)
  * [Installing DHCP Features on ad01](#installing-dhcp-features-on-ad01)
  * [Configuring DHCP](#configuring-dhcp)
  * [Configuring wks01](#configuring-wks01)
  * [dhcp_check.ps1*](#dhcp_checkps1)

* Conclusion
  * [Troubleshooting](#troubleshooting)
  * [Reflection](#reflection)
***
#### **Resources used:**
* SYS255 Labs: https://docs.google.com/document/d/1fGtUcwb7131nRH1fk4nGSGXXOA4GkZb4n1snCJmlGeU/edit#heading=h.23gysb7e448l <br></br>
* SYS265 Labs: https://docs.google.com/document/d/1549pq-JNdN6JLoh6C89aoi4PEQvcrqgThyiJgsuOAIE/edit?usp=sharing
* https://learn.microsoft.com/en-us/windows-server/networking/technologies/dhcp/quickstart-install-configure-dhcp-server?tabs=powershell
* https://learn.microsoft.com/en-us/powershell/module/?view=windowsserver2025-ps
* Perplexity AI
***
#### **IP Assignments:**
* WAN IP (synonymous with fw interface 1/em0): 10.0.17.117/24
* LAN IP (synonymous with fw interface 2/em1): 10.0.5.2/24
* Upstream Gateway: 10.0.17.2/24
* wks01-rune IP: 10.0.5.100/24
* wks01/ad01/mgmt01 default gateway: 10.0.5.2/24
* ad01-rune ip: 10.0.5.5/24
* mgmt01-rune ip: 10.0.5.10/24
* web01-rune ip: 10.0.5.150/24 (or as configured by DHCP)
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
#### **Adding DHCP Server on AD01**
* Server Manager on mgmt01 > ad01 > Add Roles and Features > Server Roles > DHCP Server > Features > DHCP Server Tools > Install 
  * ![image](https://github.com/user-attachments/assets/8bea6071-cb9b-4889-881a-7e12f3d83ed4)
  * ![image](https://github.com/user-attachments/assets/8beaf6ad-52d4-4925-be3c-91ceb77f5a72)
* Open DHCP Post-Install configuration wizard
  * ![image](https://github.com/user-attachments/assets/27d06eb3-cff9-41f5-8b4c-b07b76dd88b2)
  * Authorize using domain administrator
***
#### **Installing DHCP Features on AD01**
* Invoke remote PowerShell to ad01 from mgmt01
  * Enter-PSSession ad01-rune
  * Install-WindowsFeature DHCP -IncludeManagementTools
      * Installs the DHCP server role on the machine,
    * ![image](https://github.com/user-attachments/assets/15bf974b-ed21-492b-8c61-3754bfc028e3)
  * Validation:
    * Get-DhcpServerInDc
      * Retrieves the list of authorized computers that run the DHCP server service from Active Directory
    * ![image](https://github.com/user-attachments/assets/1ca8de8a-8cca-4756-8e21-f74e74cbf9ad)
***
#### **Configuring DHCP**
* Open DHCP Manager
  * ![image](https://github.com/user-attachments/assets/b5c31c6a-0389-4d8e-849c-456b3b227ada)
* ad01 > IPv4 > New Scope
  * ![image](https://github.com/user-attachments/assets/ef17f95d-3868-4c83-ad9d-413fbec2f612)
  * Name: Rune's Network Scope
  * Start IP address: 10.0.5.150
  * End IP address: 10.0.5.175
  * Subnet Mask: /24 (255.255.255.0)
    * ![image](https://github.com/user-attachments/assets/c41f9651-b06d-4766-99ae-878645b5ee97)
  * No exclusions needed
  * Leave lease time as default
  * Router: 10.0.5.2 > Add
    * ![image](https://github.com/user-attachments/assets/7b3bdb5d-6227-4b3d-a17d-89f5c34a1f6c)
  * DNS: 10.0.5.5
    * ![image](https://github.com/user-attachments/assets/7d3dfabf-803d-4e5d-8ef7-4519b52da401)
  * No WINS Servers
  * Activate scope now and finish wizard
* On the Remote PowerShell session from mgmt01 to ad01, check to make sure the new scope applied
  * Get-DhcpServerv4Scope -ComputerName "ad01-rune"
    *  returns the IPv4 scope configuration of the specified scopes, such as all that run on a certain computer (ad01-rune). The command returned the scope I had created named "Rune's Network Scope".
  * ![image](https://github.com/user-attachments/assets/983c56cc-d1b8-46b7-88ff-d855af267757)
***
#### **Configuring wks01**
* Log in as named domain admin account (rune.seregina-adm)
* Network Connections > Ethernet0 > Properties > IPv4 > Obtain IP address automatically
  * ![image](https://github.com/user-attachments/assets/c5abb49f-e798-455a-a15e-a836963ef946)
***
#### **dhcp_check.ps1***
* This is a PowerShell script I created that displays some relevant data elements related to DHCP for the given computer. I included the domain named user (full name and username), IPv4 address, DHCP server address, the default gateway address, and the DNS server's address.
* Creating a PowerShell script is easiest in NotePad. I did this by typing my cmdlets into NP, then saving the files as a ".ps1" file in the "All Files" category.
* To execute a PS script, the following command needs to be run to set the execution policy to allow users to run scripts:
  * Set-ExecutionPolicy -Scope CurrentUser RemoteSigned
  * Now, change directory to where the script is (eg. cd Desktop) and execute commands with ./
* ![image](https://github.com/user-attachments/assets/20eb5066-29f4-4b9c-bed3-44923714afd0)
* ![image](https://github.com/user-attachments/assets/1aec1698-8882-46f1-bb33-88d9e68dc737)
* ![image](https://github.com/user-attachments/assets/59a40e8b-0e25-49c8-b103-a912352d9a62)
* My comments explain what each step is doing, and the output of each cmdlet is at the very end.
  * First, the variable $userName is a "Windows Identity", which represents a Windows user, within the namespace of System Security Principal. This would return the full domain and user name in the DOMAIN\username format. To only display the username portion, I used the ".Split('\')" to only assign the second part of this cmdlet to the function (the username). Now this variable stores "rune.seregina-adm".
  * Next, $fullName stores the Display Name (full name) of the user, by calling on the $userName variable and getting the display name of this user using the cmdlet "Get-ADUser". 
  * $ netConfig retrieves and stores network configuration, using the cmdlet "Get-WmiObject" and retrieving all network adapters "Win_32NetworkAdapterConfiguration", and then narrowing this down to only obtain the network adapters that have IP enabled and DHCP enabled "$ _.IPEnabled -eq $true -and $ _.DHCPEnabled -eq $true". This variable is used when obtaining the IPv4 address, DHCP server, default gateway, and DNS server for the specific adapter.
  * $dhcpServer calls on $netConfig and obtains the DHCP server of that network adapter
  * $ipv4Address calls on $netConfig and obtains the IPv4 address of that network adapter. The [0] is a way of calling on PowerShell arrays, referring to the first element of the array.
  * $gateway calls on $netConfig and obtains the default gateway of that network adapter
  * $dnsServer calls on $netConfig and obtains the DNS server of that network adapter
  * Write-Host is used to display all the variables and other text to create an organized way of displaying the results of the script.
*** 
#### **Troubleshooting**
* It took a while for wks01's network adapter to update to use DHCP instead of the manual IP configuration. I reset the entire machine multiple times and re-configured before realizing it was just a time issue, so I let it sit for 5 minutes and my IP address switched over to DHCP.
* When making dhcp_check.ps1, I found that one cmdlet (Get-ADUser) I found and wanted to include was not automatically installed on my PowerShell. I ran the command "Get-WindowsCapability -Online | Where-Object {$_.Name -like "*ActiveDirectory.DS-LDS*" | Add-Windows-Capability -Online" 
***
#### **Reflection** <br></br>
This lab was a good refresh on how to configure DHCP using a Windows Machine. I also appreciated the exercise in PowerShell scripting since I want to have more familiarity with cmdlets and I got to learn and get familiar with them.