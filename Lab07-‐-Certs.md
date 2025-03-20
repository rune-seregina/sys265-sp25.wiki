**Objective** <br></br>
x
***
**Table of Contents**
* Intro
  * [Vocab](#vocab)
  * [Resources Used](#resources-used)
  * [Reading Notes](#reading-notes)
  * [IP Assignments](#ip-assignments)
  * [Accounts](#accounts)

* Technical Content
  * [Installing a Root CA on ad01](#installing-a-root-ca-on-ad01)
  * [Installing Subordinate CA on mgmt01](#installing-subordinate-ca-on-mgmt01

* Conclusion
  * [Troubleshooting](#troubleshooting)
  * [Reflection](#reflection-)
***
#### **Vocab**
* 
*** 
#### **Resources used:**
* SYS255 Labs: https://docs.google.com/document/d/1fGtUcwb7131nRH1fk4nGSGXXOA4GkZb4n1snCJmlGeU/edit?tab=t.0#heading=h.2ijma45asmp2
* SYS265 Labs: https://docs.google.com/document/d/1549pq-JNdN6JLoh6C89aoi4PEQvcrqgThyiJgsuOAIE/edit?usp=sharing
* Reading: Windows Server 2019 Inside Out: Chapter 12: https://library.champlain.edu/record=b2288623
* Reading: Mastering Windows Server 2019: Chapter 6: https://library.champlain.edu/record=b2346341
***
#### **Reading Notes:**
Windows Server 2019 Inside Out: Chapter 12: https://library.champlain.edu/record=b2288623 <br></br>
* You can use the pkiview console (pkiview.msc) to view your current organization’s Certificate Services configuration. 
* CAPolicy.inf file, located in %systemroot% (usually C:\Windows) folder, customize CA settings.
<br></br>
* Deployment Process Overview
  * Install the CA role via the AD CS Configuration Wizard.
  * Choose Enterprise or Standalone CA type.
  * Choose Root or Subordinate CA.
  * Configure cryptographic settings, CA name, and validity period.
  * Install and configure the certificate database.
  * For subordinate CAs, submit a request to the parent CA before activation.
* A parent CA can revoke a child CA’s CA certificate.
  * can’t convert a root CA to a subordinate CA
  * can’t convert a subordinate CA to function as a root CA
  * A subordinate CA’s certificate cannot have a longer lifetime than parent
* An Enterprise CA is fully integrated with AD
  * automatically trusted by domain members
  * signs its own certificate
  * must remain online
  * recommended for small organizations but not the most secure option
* Enterprise Subordinate CA
  * requires a parent CA for its certificate
  * issues certificates automatically to domain members
  * publishes revocation data to Active Directory
* Standalone Root CA
  * not integrated with Active Directory
  * can be deployed outside the domain (e.g., in a perimeter network)
  * can remain offline for security
* Standalone Subordinate CA
  * not integrated with Active Directory
  * requires manual approval for certificate requests
  * used when an offline root CA is required for security
* A Certificate Revocation List (CRL) is a list of certificates that have been issued by a Certificate Authority (CA) but are no longer considered valid
  * Steps to revoke a certificate:
    * locate the Certificate (Open the CA Management console)
    * find the issued certificate by serial number
    * revoke the Certificate (All Tasks > Revoke Certificate)
    * specify a reason code
    * confirm revocation
    * update and publish CRL:
    * revoked certificate appears in the Revoked Certificates node
* By default, CAs issue only a subset of the pre-configured certificate templates stored in Active Directory
* To configure a CA to issue a specific certificate template:
  * Navigate to the Certificate Templates node under the CA in the Certification Authority console.
  * New in the Action menu > select Certificate Template To Issue.
  * Choose desired certificate template and click OK.
* Certificate templates are managed in the Certificate Templates Console. 
  * Settings:
    * General Tab: 
      * configure template name, display name, validity period, and Renewal Period
    * Request Handling Tab: 
      * defines the purpose of the certificate, (encryption, signature)
    * Cryptography Tab: 
      * specifies cryptographic properties, (minimum key size, cryptographic provider settings)
    * Superseded Templates Tab: 
      * newer templates automatically replace older ones if configured correctly.
    * Security Tab: 
      * configures user and group permissions for enrolling and auto-enrolling in the certificate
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
#### **Installing a Root CA on ad01**
* ad01 needs root CA role
* mgmt01 > server manager > all servers > ad01 > add roles and features > server roles > AD CS role (first one) > role is CA 
* make sure named admin account is an Enterprise Admin
  * Active Directory Users and Computers > Enterprise Admins > Properties > Members > Add > rune.seregina-adm
* Configure Active Directory Certificate Services on the destination server > authenticate as administrative user > configure Certification Authority role > setup as Enterprise CA > Specify Root CA > Create New Private Key > SHA512 4096 bits > can leave CA name as is > Validity Period 7 years
  * ![image](https://github.com/user-attachments/assets/5ada30c4-a1cc-4546-b36a-67102889a148)
* mgmt01 needs ad cs tools feature
* server manager > all servers > mgmt01 > add roles and features > features > remote server admin tool > role admin tools > active directory certificate services tools
* ![image](https://github.com/user-attachments/assets/fee12306-b5fb-460c-aa4c-a949637ac00d)
* ado1 > certification authority > rune-ad01-rune-ca ? properties > certificate #0 > details > copy to file > DER encoded binary > name: ad01-rune-cert 
* new share for certs:  File and Storage Services > Shares > start the New Share Wizard > SMB Share - Quick > Enter Name ("Certs")
* move cert from Windows/system32 to \\mgmt01\certs
  * ![image](https://github.com/user-attachments/assets/01484206-52e5-4b36-84af-3275bfc154b7)
***
#### **Installing Subordinate CA on mgmt01**
* mgmt01 > server manager > all servers > amgmt01 > add roles and features > server roles > AD CS role (first one) > roles are CA and CA Enrollment Web Service > leave IIS config as is
* Configure Active Directory Certificate Services on the destination server > CA and CA Enrollment Web Service (do one and then the other if there's an error) > Enterprise CA > Sub CA > Create New Key > SHA512 4096 bits > leave name as is > request cert from parent CA (ad01
  * ![image](https://github.com/user-attachments/assets/3779202c-6966-4847-a95f-0cfd73b5a66e)
* ![image](https://github.com/user-attachments/assets/a9540d23-39bd-4617-947f-6e4bfd24ad92)
* view that this certificate was issued by ad01 by viewing it under rune-ad01-rune-ca issued certs
  * ![image](https://github.com/user-attachments/assets/29e32e1f-774d-467a-8c1d-217e39f1be08)
***
#### **Troubleshooting**
* x
***
#### **Reflection** <br></br>
x
