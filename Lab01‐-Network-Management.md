**Objective** <br></br>
x <br></br>
***
**Vocab**
* x
***
**Resources used:**
* Perplexity AI
* SYS255 Labs: https://docs.google.com/document/d/1fGtUcwb7131nRH1fk4nGSGXXOA4GkZb4n1snCJmlGeU/edit#heading=h.23gysb7e448l <br></br>
* SYS265 Labs: https://docs.google.com/document/d/1549pq-JNdN6JLoh6C89aoi4PEQvcrqgThyiJgsuOAIE/edit?usp=sharing
***
**IP Assignments:**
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
**Accounts:**
* rune.seregina-loc: password A (local admin. wks01)
* RUNE\Administrator: password A (domain admin)
* rune.seregina & rune.seregina1: password A (domain named users)
* rune.seregina-adm: password A (domain named admin)
* rune@nmon01: password A (nmon01 sudo user)
* rune@web01: password A (web01 sudo user)
***
**Enabling SNMP on pFsense**
* Navigate to pfSense via web interface (wks01: http://10.0.5.2)
* Service > SNMP
  * ![image](https://github.com/user-attachments/assets/5fcd4725-9576-4b5f-868c-07758aa3ef6c)
* Fill out Daemon
  * ![image](https://github.com/user-attachments/assets/b40b4cfc-bacb-4686-97ec-fda365b653c4)
***
**nmtui: wks01/nmon01**
* ![image](https://github.com/user-attachments/assets/389db823-b291-4bb3-ae3a-a122f2b1da5e)
***
**nmon01 & web01 - named sudo user and disabling root SSH**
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
**Installing & Testing SNMP Client on nmon01**
* sudo yum install net-snmp-utils
* snmpwalk -Os -c SYS265 -v2c fw01-rune system
***
**Install SNMPD on web01**
* ssh yum install net-snmp-utils net-snmp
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
***
**Troubleshooting**
* x
***
**Reflection** <br></br>
x