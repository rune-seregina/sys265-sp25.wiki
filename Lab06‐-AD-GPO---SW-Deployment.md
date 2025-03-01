**Objective** <br></br>
x
***
**Vocab**
* x
*** 
**Resources used:**
* SYS255 Labs: https://docs.google.com/document/d/1fGtUcwb7131nRH1fk4nGSGXXOA4GkZb4n1snCJmlGeU/edit?tab=t.0#heading=h.2ijma45asmp2
* SYS265 Labs: https://docs.google.com/document/d/1549pq-JNdN6JLoh6C89aoi4PEQvcrqgThyiJgsuOAIE/edit?usp=sharing
* Perplexity AI
***
**IP Assignments:**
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
**Accounts:**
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
**Preparing Test OU**
* Through Server Manager: mgmt01 > Server Manager > ad01 > Active Directory Users and Computers > rune.local > New Object > Organizational Unit > Group Name = Test OU
* Through PS on ad01 from mgmt01: `Enter-PSSession ad01-rune`
* Make new OU "Software Deploy":
  * `New-ADOrganizationalUnit -Name "Software Deploy" -Path "DC=rune,DC=local"
* Add wks01 to Software Deploy
  * `Move-ADObject -Identity "CN=WKS01,CN=Computers,DC=rune,DC=local" -TargetPath "OU=Software Deploy,DC=rune,DC=local"`
* Add regular named user(s) to Software Deploy
  * `Move-ADObject -Identity "CN=Rune Seregina,CN=Users,DC=rune,DC=local" -TargetPath "OU=Software Deploy,DC=rune,DC=local"
* `Move-ADObject -Identity "CN=Rune Seregina1,CN=Users,DC=rune,DC=local" -TargetPath "OU=Software Deploy,DC=rune,DC=local"
* Turn accidental OU deletion protection off for Test OU
  * `Set-ADOrganizationalUnit -Identity "OU=Test OU,DC=rune,DC=local" -ProtectedFromAccidentalDeletion $false`
* Delete Test OU
  * `Remove-ADOrganizationalUnit -Identity "OU=Test OU,DC=rune,DC=local" -Confirm:$false`
***
**Deploying Putty Software via GPO**
* On mgmt01 and ad01: Server Manager > Manage > Select Roles and Features > Features > Remote Server Administration Tools > Role Administration Tools > File Services Tools > File Server Resource Manager Tools
***
**Troubleshooting**
* x
***
**Reflection** <br></br>
x
