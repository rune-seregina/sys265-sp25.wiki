**Objective** <br></br>
In this lab, I set out to create an OU and a GPO within my domain, and use this to deploy software.
***
**Table of Contents**
* Intro
  * [Vocab](#vocab)
  * [Resources Used](#resources-used)
  * [IP Assignments](#ip-assignments)
  * [Accounts](#accounts)

* Technical Content
  * [Preparing Test OU](#preparing-test-ou)
  * [Deploying PuTTY Software via GPO](#deploying-putty-software-via-gpo)

* Conclusion
  * [Troubleshooting](#troubleshooting)
  * [Reflection](#reflection-)
***
#### **Vocab**
* OU: Organizational Unit- container objects in Active Directory that allows management of network resources (users, computers, and other objects)
* Group Policy: provides centralized, policy-based approach to system management that can be applied at different AD container levels, such as domains, sites or organizational units (OUs)
  * Group Policy Object (GPO): describes one specific set of rules or settings to control how Windows systems and applications behave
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
* Administrator@ad01-rune: password B
* rune.seregina & rune.seregina1: password A (domain named users)
* RUNE\rune.seregina-adm: password A (domain named admin)
* RUNE\rune@nmon01: password A (nmon01 sudo user)
* rune@web01: password A (web01 sudo user)
* rune@docker01: password A
* rune@controller: password A
* deployer@controller: password C
* deployer@ansible01: password C
* deployer@ansible02: password C
***
#### **Preparing Test OU**
* Through Server Manager: mgmt01 > Server Manager > ad01 > Active Directory Users and Computers > rune.local > New Object > Organizational Unit > Group Name = Test OU
* Through PS on ad01 from mgmt01: `Enter-PSSession ad01-rune`
* Make new OU "Software Deploy":
  * `New-ADOrganizationalUnit -Name "Software Deploy" -Path "DC=rune,DC=local"`
* Add wks01 to Software Deploy
  * `Move-ADObject -Identity "CN=WKS01,CN=Computers,DC=rune,DC=local" -TargetPath "OU=Software Deploy,DC=rune,DC=local"`
* Add regular named user(s) to Software Deploy
  * `Move-ADObject -Identity "CN=Rune Seregina,CN=Users,DC=rune,DC=local" -TargetPath "OU=Software Deploy,DC=rune,DC=local"`
* `Move-ADObject -Identity "CN=Rune Seregina1,CN=Users,DC=rune,DC=local" -TargetPath "OU=Software Deploy,DC=rune,DC=local"`
* Turn accidental OU deletion protection off for Test OU
  * `Set-ADOrganizationalUnit -Identity "OU=Test OU,DC=rune,DC=local" -ProtectedFromAccidentalDeletion $false`
* Delete Test OU
  * `Remove-ADOrganizationalUnit -Identity "OU=Test OU,DC=rune,DC=local" -Confirm:$false`
***
#### **Deploying Putty Software via GPO**
* On mgmt01: Server Manager > Manage > Select Roles and Features > Features > Remote Server Administration Tools > Role Administration Tools > File Services Tools > File Server Resource Manager Tools
* On mgmt01: Server Manager > Manage > Select Roles and Features > Server Roles > File and Storage Services > File and iSCSI Services > File Server Resource Manager
* Creating a Share on mgmt01: File and Storage Services > Shares > start the New Share Wizard > SMB Share - Quick > Enter Name ("Software")
* Add puTTy to share: open share, drag from downloads to C:\Shares\Software (after downloading it off the putty website)
* on mgmt01: `netsh advfirewall firewall set rule group=”Remote File Server Resource Manager Management” new enable=yes`
* set GPO perms: 
  * first, a security group under the GPO needs to be set. I created a new group under Software Deploy called Software Deploy Access and added 
  * ![{098DA776-1B6F-44B7-9594-86EA1E7C9A44}](https://github.com/user-attachments/assets/e31b34c6-fb6e-42a5-95ec-cd6c945895dc)
  * Software Properties > Permissions > Customize Permissions > Share > "Allow Everyone" to "Allow Software Deploy Access" (also add: mgmt01-rune, Administrator)
  * ![{EFEF4F8C-AE03-4105-BD0A-B07E02C5B20D}](https://github.com/user-attachments/assets/a3fb5930-a919-4665-8bf0-525728a30645)
  * Now the share can be accessed from rune.seregina@wks01-rune by visiting \\mgmt01\Shares\Software!
* Creating a GPO: visit Group Policy Management (from start)
  * Navigate to: Forest: rune.local > Software Deploy > "Create a GPO in this domain, and Link it here" (name= Deploy SW)
  * ![{30D88438-E0AD-46C5-9D2C-470967A0BF09}](https://github.com/user-attachments/assets/f78c8914-274d-4a68-92a0-f8fa895f36d2)
  * Edit Deploy SW: Computer Configuration > Software Settings > Software Installation (right-click) > New Package > Select PUtty installer > Assigned
  * `gpupdate /force` on wks01
* View this change on event viewer
  * Launch Event Viewer > Windows Logs > System > Filter Current Logs > Find "The install of application PuTTY release 0.83 (64-bit) from policy Deploy SW succeeded” on WKS01 from source Application Management Group Policy (eg. Filter last hour + information, sort by name), then filter by event ID to only have that one show
  * ![{33B59E88-B6F4-4BBA-BFE3-9BDCFF136872}](https://github.com/user-attachments/assets/f2989c09-0bb3-4c16-a66d-fd5185b9086a)
* View this change on PowerShell
```
Get-WinEvent -FilterHashtable @{
>> LogName='System';
>> ProviderName='Application Management Group Policy';
>> ID=302
} | Where-Object { $_.Message -like "*PuTTY release 0.83 (64-bit)*" -and $_.Message -like "*Deploy SW*" } | Select-Object -First 1 | Format-List
```
***
#### **Troubleshooting**
* My password for RUNE\Administrator expired, but this was not clear to me because I was getting a lot of nondescript errors when attempting to make changes to ad01 and mgmt01from mgmt01. Luckily this was an easy fix, as I was prompted to change my password upon logging in to ad01. 
* In order for the PuTTY software to be properly installed on wks01, I gave mgmt01 and RUNE\Administrator permissions to view the share so that wks01 could access the software directly from the share.
***
#### **Reflection** <br></br>
Pretty straightforward lab, but a good review for OU's and GPO! Also was fun being able to deploy software remotely, a good skill to have.
