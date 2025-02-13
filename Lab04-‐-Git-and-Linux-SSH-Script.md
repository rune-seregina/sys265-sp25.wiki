**Objective** <br></br>
x
***
**Vocab**
* x
***
**Resources used:**
* SYS255 Labs: https://docs.google.com/document/d/1fGtUcwb7131nRH1fk4nGSGXXOA4GkZb4n1snCJmlGeU/edit?tab=t.0#heading=h.2ijma45asmp2
* SYS265 Labs: https://docs.google.com/document/d/1549pq-JNdN6JLoh6C89aoi4PEQvcrqgThyiJgsuOAIE/edit?usp=sharing
***
**IP Assignments:**
* WAN IP (synonymous with fw interface 1/em0): 10.0.17.117/24
* LAN IP (synonymous with fw interface 2/em1): 10.0.5.2/24
* Upstream Gateway: 10.0.17.2/24
* wks01-rune IP: 10.0.5.100/24
* wks01/ad01/mgmt01/web01/nmon01/docker01 default gateway: 10.0.5.2/24
* ad01-rune ip: 10.0.5.5/24
* mgmt01-rune ip: 10.0.5.10/24
* web01-rune ip: 10.0.5.150/24 (or as configured by DHCP)
* nmon01-rune ip: 10.0.5.11/24
* docker01-rune ip: 10.0.5.12/24
***
**Accounts:**
* rune.seregina-loc: password A (local admin. wks01)
* RUNE\Administrator: password A (domain admin)
* rune.seregina & rune.seregina1: password A (domain named users)
* rune.seregina-adm: password A (domain named admin)
* rune@nmon01: password A (nmon01 sudo user)
* rune@web01: password A (web01 sudo user)
* rune@docker01: password A
***
**Installing Git on Docker01**
* **Basic Installation:**
* `sudo apt-get install git`
* `git --version`
* `git clone https://github.com/rune-seregina/sys265-sp25
  * ![image](https://github.com/user-attachments/assets/b5c147a0-a198-4359-b026-387e952d11f8)
* **Cloning and Directory Structure**
* **Personal Access Token**
***
**Reflection** <br></br>
x