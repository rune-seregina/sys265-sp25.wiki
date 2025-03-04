**Objective** <br></br>
In this lab, I set out to revisit the skills I learned from SYS255 to recreate a similar environment as a foundation for future labs. This included setting up and networking a domain and 4 machines (fw01, wks01, ad01, and mgmt01). I practiced using a server core and the server manager application to manage AD and DNS. <br></br>
***
**Table of Contents**
* Intro
  * [3 Concepts I want to Know More About](Lab00%E2%80%90-Routing-&-Windows#3-concepts-i-want-to-know-more-about)
  * [Resources Used](#resources-used)
  * [IP Assignments](#ip-assignments)
  * [Accounts](#accounts)

* Technical Content
  * [FW Networking and Requirements](#fw-networking--requirements)
  * [Workstation Networking and Requirements](#wks01-networking--requirements)
  * [pFsense](#pfsense)
  * [sconfig](#sconfig)
  * [Installing AD on Server core](#installing-ad-on-server-core)
  * [Server Manager on mgmt01](#server-manager-on-mgmt01)
  * [Adding wks01 to the Domain](#adding-wks01-rune-to-the-domain)
  * [PowerShell AD&DNS Testing Cmdlets](#powershell-addns-testing-cmdlets)

* Conclusion
  * [Troubleshooting](#troubleshooting)
  * [Reflection](#reflection-)
***
#### **3 Concepts I want to Know More About**
* 1: PowerShell Cmdlets
  * https://learn.microsoft.com/en-us/training/paths/maintain-system-administration-tasks-windows-powershell/
* * Many uses in System Administration
* 2: Server Core Uses
  *  Used to create high availability clusters, manage servers remotely, and improve performance. 
* * https://learn.microsoft.com/en-us/previous-versions/windows/desktop/legacy/ee391628(v=vs.85)
* 3: More networking tools like pfSense or sconfig
  * pfSense alternatives: OPNsense, IPFire, ClearOS VyOS
  * sconfig alternatives: Kaseye VSA, SolarWinds NPM, Automox
  * Network configuration tools: https://www.bleepingcomputer.com/sysadmin/guides/best-network-config-tools/
***
#### **Resources used:**
* Perplexity AI
* SYS255 Labs: https://docs.google.com/document/d/1fGtUcwb7131nRH1fk4nGSGXXOA4GkZb4n1snCJmlGeU/edit#heading=h.23gysb7e448l <br></br>
* MicroSoft Active Directory Guide: https://learn.microsoft.com/en-us/powershell/module/activedirectory/?view=windowsserver2025-ps
* SYS265 Labs: https://docs.google.com/document/d/1549pq-JNdN6JLoh6C89aoi4PEQvcrqgThyiJgsuOAIE/edit?usp=sharing
***
#### **IP Assignments:**
* WAN IP (synonymous with fw interface 1/em0): 10.0.17.117/24
* LAN IP (synonymous with fw interface 2/em1): 10.0.5.2/24
* Upstream Gateway: 10.0.17.2/24
* wks01-rune IP: 10.0.5.100/24
* wks01/ad01/mgmt01 default gateway: 10.0.5.2/24
* ad01-rune ip: 10.0.5.5/24
* mgmt01-rune ip: 10.0.5.10/24
***
#### **Accounts:**
* rune.seregina-loc: password A (local admin. wks01)
* RUNE\Administrator: password A (domain admin)
* rune.seregina & rune.seregina1: password A (domain named users)
* rune.seregina-adm: password A (domain named admin)
***
#### **FW Networking & Requirements:**
* Add a new Network adapter
  * Net adapter 1: Connected to the WAN
  * Net adapter 2: Connected to the LAN
* ![{3B51BB6E-3D1D-486C-8C58-8C2773679AFA}](https://github.com/user-attachments/assets/6dc698bb-6214-4b4d-a655-aee367148921)
***
#### **WKS01 Networking & Requirements:**
* Change net adapter to LAN
* Change Hostname:
  * ![{3084C384-A2C3-4720-A842-FB00AED00B4C}](https://github.com/user-attachments/assets/e38b36c9-fd46-48e3-aefb-0e0efa4e60d6)
* Make a local admin acc:
  * ![{76A7C8AC-17B0-444F-ABD0-CAA7C950FD05}](https://github.com/user-attachments/assets/ad510637-af4b-4ba1-a68a-e904dea7fbfd)
* Configure IP:
  * Network & Internet Settings (Lower Right Corner)
  * Ethernet > Change Adapter options > IPv4 > Properties > Use the Following IP Address
***
#### **pFsense:**
* Access pfsense using wks01 (networked) and going to https://10.0.5.2
* Settings?
  * ![{790ABADB-C257-4733-92B0-A0927A96EC41}](https://github.com/user-attachments/assets/739f73b5-bd7e-40fb-a875-b393b0793b44)
***
#### **sconfig:**
* Change network configuration: 8) network settings > 1) select available network adapters > 1) set adapter network address > set IP, netmask, default gateway. Select 2) Set DNS servers to add DNS
* Change hostname: 2) Computer Name
***
#### **Installing AD on Server core**
* Invoke PowerShell using...."powershell"
* Install-WindowsFeature AD-Domain-Services -IncludeManagement Tools
* Install-ADDSForest -DomainName rune.local
***
#### **Server Manager on mgmt01**
* Add mgmt01 to domain
  * Control Panel > System & Security > System > Change settings under Computer name, domain, and workgroup settings
  * Change domain > rune.local
  * Type in RUNE\Administrator credentials
  * Restart computer
* Server Manager
  * Manage > Add Roles and Features
  * Select
    * ![Screenshot 2025-01-16 121855](https://github.com/user-attachments/assets/d8cdeea0-f762-4c98-8216-bde46382a609)
* Add Domain Users
  * Tools > Active Directory Users and Computers (ensure you are logged in as domain admin)
  * rune.local > Users > New > User
  * * rune.seregina1 (domain named user)
  * * rune.seregina-adm (domain named admin)
* DNS
  * Manage > Add servers > Type in CN (ad01-rune) > Select & Click Arrow > OK
  * Tools > DNS Manager > Run DNS Services on ad01-rune 
     * Reverse Lookup Zone > New Zone > 10.0.5 Network
    * Create A records: rune.local New Host (A or AAAA) > Name: fw01-rune > IP Address: 10.0.5.2
  * Manually add PTR records:
  * New Pointer (PTR) > Type hostname > Type IP Address
***
#### **Adding wks01-rune to the Domain**
* What needs to be changed? Update DNS server from 8.8.8.8 to 10.0.5.5. Test connectivity and name resolution
  * nslookup rune.local
  * ping ad01-rune.rune.local
* Control Panel > System & Security > System > Change settings under Computer name, domain, and workgroup settings
***
#### **PowerShell AD&DNS Testing Cmdlets**
* Get-ADComputer -Filter *
  * Retrieves information about a computer or multiple computers within an Active Directory domain
  * -Filter sets a filter (query string) for which computers to retrieve, in this case "*" means all (regex!)
  * ![Screenshot 2025-01-16 142914](https://github.com/user-attachments/assets/9a01e895-14ab-457c-a906-18c91c5bdf40)
* Get-ADUser -Filter 'Name -like "rune*"' -Properties MemberOf
  * Retrieves information about user objects within an Active Directory domain
  * -Filter sets a filter (query string) for which users to retrieve, in this case where the "Name" is "-like" "rune*", which means the name should start with rune but have any ("*") characters after the string "rune"
  * -Properties sets which properties of the user should be displayed in the output, in this case, which groups the user is a member of (e.g. Administrator
  * ![Screenshot 2025-01-16 143013](https://github.com/user-attachments/assets/eba9ae78-cb9c-414c-8f68-6528af810ac3)
s)
* Get-DnsClientServerAddress
  * Retrieves information about DNS server(s) IP addresses associated with the computer interfaces
  * ![Screenshot 2025-01-16 143223](https://github.com/user-attachments/assets/9df91d8a-624f-48ad-81dc-12666e6fe63a)

* Get-DnsServerResourceRecord -ZoneName rune.local -ComputerName ad01-rune -RRType A
  * Retrieves all DNS server resource records in a given zone. Information includes: HostName, RecordType, RecordClass, TimeToLive, Timestamp, and RecordData
  * -ZoneName: specifies the zone to retrieve resource record from. Since this is a forward lookup zone retrieval, the zone name is rune.local
  * -ComputerName: specifies a DNS server via CN
  * -RRType A: specifies type of resource record, in this case, A-records (IPv4 addresses)
  * ![Screenshot 2025-01-16 1432232](https://github.com/user-attachments/assets/17352d10-5ab5-431d-a106-e52972956247)
* Get-DnsServerResourceRecord -ZoneName 5.0.10.in-addr-arpa -ComputerName ad01-rune -RRType PTR
  * Retrieves all DNS server resource records in a given zone.
  * -ZoneName: specifies the zone to retrieve resource record from. Since this is a reverse lookup zone retrieval, the zone name is 5.0.10.in-addr-arpa
  * -ComputerName: specifies a DNS server via CN
  * -RRType PTR: specifies type of resource record, in this case, PTR records (hostnames)
  * ![Screenshot 2025-01-16 144044](https://github.com/user-attachments/assets/08f9d0f6-4765-4be3-88e0-1efa45e2262d)
* Test-NetConnection champlain.edu -TraceRoute -Hops 3
  * Displays diagnostic information about a connection, supports ping tests, TCP tests, route tracing
  * -TraceRoute: traces route to remote host
  * -Hops: specifies number of hops to traverse when using trace route command, in this case, 3 hops
  * ![Screenshot 2025-01-16 143323](https://github.com/user-attachments/assets/7208ed3e-9e22-49c2-8dd2-4ef2f978e139)
***
#### **Troubleshooting**
* When using sconfig, if IPv6 is disabled during the internal build process, sconfig will exit with an error code when trying to select a network adapter. Through research, I found a command to bypass this and enable IPv6 on all adapters is:
  * Get-NetAdapterBinding | Enable-NetAdapterBinding -ComponentID ms_tcpip6
  * However this still didn't work :(
  * So I reverted to manually assigning the IP address through the GUI
* I set wks01-rune's DNS to 8.8.8.8 before ad01 was set up. For some reason, when I went to change the DNS 10.0.5.5 to join wks01 to the domain, the updated DNS wouldn't take. I tried restarting the computer, powering on and off in vcenter, flushing the DNS cache, and manually changing the DNS in the command line.
  * ipconfig /flushdns
  * netsh interface ipv4 set dns name="Ethernet" static 10.0.5.5
  * Not sure which fix worked, but eventually the DNS server changed correctly!
***
#### **Reflection** <br></br>
This lab was a good review of previous labs' setup, architecture, tools, and commands. I feel more adequately prepared to tackle new topics after getting reacquainted with topics such as network configurations, AD, and DNS.