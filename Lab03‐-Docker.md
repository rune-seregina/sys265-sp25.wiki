**Objective** <br></br>
The objective of this lab was to configure the docker01 VM and gain familiarity with basic docker concepts and commands.
***
**Table of Contents**
* Intro
  * [Vocab](#vocab)
  * [Resources Used](#resources-used)
  * [IP Assignments](#ip-assignments)
  * [Accounts](#accounts)

* Technical Content
  * [docker01 Networking & Setup](#docker01-networking--setup)
  * [Install Docker and Docker-Compose](#install-docker--docker-compose)
  * [Creating a Sample Python Web App Using Docker](#creating-a-sample-python-web-app-using-docker)
  * [Dockerized Wordpress](#dockerized-wordpress)

* Conclusion
  * [Troubleshooting](#troubleshooting)
  * [Reflection](#reflection)
***
#### **Vocab**
* Docker: a software platform for operating applications in containers
  * Containers: isolated environments with all requirements needed to run an application
  * Docker image: read-only templates containing instructions for creating a specific container
  * Dockerfiles: text files containing instructions for creating a docker image
* Containerization: the method of packaging software code into a single unit (container)
***
#### **Resources used:**
* SYS255 Labs: https://docs.google.com/document/d/1fGtUcwb7131nRH1fk4nGSGXXOA4GkZb4n1snCJmlGeU/edit?tab=t.0#heading=h.2ijma45asmp2
* SYS265 Labs: https://docs.google.com/document/d/1549pq-JNdN6JLoh6C89aoi4PEQvcrqgThyiJgsuOAIE/edit?usp=sharing
* https://linuxconfig.org/how-to-configure-static-ip-address-on-ubuntu-18-04-bionic-beaver-linux
* https://stackoverflow.com/questions/38113380/how-do-i-stop-cloud-init-from-overwriting-my-hostname-on-aws-centos
* https://www.theserverside.com/blog/Coffee-Talk-Java-News-Stories-and-Opinions/How-to-edit-the-Ubnutu-hosts-file-and-ping-a-domain-name-locally
* https://ubuntu.com/server/docs/member-server-in-an-active-directory-domain
* https://www.softwarelearningacademy.com.tr/docker-nedir/#:~:text=DEVOPS%20(%20DOCKER%20).%20DevOps%2C%20yaz%C4%B1l%C4%B1m%20geli%C5%9Ftirme,operations)%20aras%C4%B1ndaki%20i%C5%9Fbirli%C4%9Fini%20ve%20ileti%C5%9Fimi%20g%C3%BC%C3%A7lendirmeyi%20ama%C3%A7layan
* Perplexity AI
***
#### **IP Assignments:**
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
#### **Accounts:**
* rune.seregina-loc: password A (local admin. wks01)
* RUNE\Administrator: password A (domain admin)
* rune.seregina & rune.seregina1: password A (domain named users)
* rune.seregina-adm: password A (domain named admin)
* rune@nmon01: password A (nmon01 sudo user)
* rune@web01: password A (web01 sudo user)
* rune@docker01: password A
***
#### **docker01 networking & setup**
* Using netplan to configure a static IP
  * netplan // guide used: https://linuxconfig.org/how-to-configure-static-ip-address-on-ubuntu-18-04-bionic-beaver-linux
    * `sudo vi /etc/netplan/00-installer-config.yaml`
    * configurations should be as follows
    * ![image](https://github.com/user-attachments/assets/0cbb95fd-1771-441e-8208-d240bd207429)
      * all indentation needs to be correct!
  * `sudo netplan` apply to apply config
  * double checking all IP settings:
    * `ifconfig` (`install using sudo install net-tools`)
    * `ip route | grep default`
* Change hostname, Hosts file, and Using cloud.cfg
  * `hostnamectl set-hostname docker01-rune`
  * /etc/hosts // guide used: https://www.theserverside.com/blog/Coffee-Talk-Java-News-Stories-and-Opinions/How-to-edit-the-Ubnutu-hosts-file-and-ping-a-domain-name-locally
    * `sudo vi /etc/hosts`
    * `add docker01-rune to ipv4 section`
    * ![image](https://github.com/user-attachments/assets/1a0c4917-d24d-4161-9240-c55d0bc63e31)
  * cloud.cfg // guide used: https://stackoverflow.com/questions/38113380/how-do-i-stop-cloud-init-from-overwriting-my-hostname-on-aws-centos
    * `sudo vi /etc/cloud/cloud.cfg`
    * change the preserve_hostname to true and add hostname
    * ![image](https://github.com/user-attachments/assets/b866e5aa-926c-41c0-8772-63b5fc38e4e5)
* Named sudo user
  * usermod -aG sudo // guide used: https://phoenixnap.com/kb/how-to-create-sudo-user-on-ubuntu
    * `sudo adduser rune` (set password and other values)
    * `sudo usermod -aG sudo rune`
    * `groups rune` (to double check)
* Disable root SSH
  * `sudo vi /etc/ssh/ssh_config`
  * set PermitRootLogin to no
  * ![image](https://github.com/user-attachments/assets/c850bf81-962d-4084-9715-117fd43a0aba)
* Use RealMD to join docker01 to domain
  * realmd // guide used: https://docs.google.com/document/d/1fGtUcwb7131nRH1fk4nGSGXXOA4GkZb4n1snCJmlGeU/edit?tab=t.0#heading=h.d3f7p27afzlu
    * `sudo apt-get update`    
    * `sudo apt install realmd samba`
    * `sudo realm discover rune.local`
      * install necessary packages
      * ![image](https://github.com/user-attachments/assets/28f38973-bc56-4a64-9683-15759610288c)
    * `sudo realm join rune.local`
    * `realm list` to double check
* Add DNS records on mgmt01
  * mgm01 > Server Manager > ad01-rune > DNS manager > Forward Lookup Zones > rune.local > New Host (A or AAAA) > Add in details as so
  * ![image](https://github.com/user-attachments/assets/bf11d381-25b6-4604-8778-d7cf373502fa)
***
#### **Install Docker & Docker Compose**
* docker // guide used: https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-20-04
  * `sudo apt install apt-transport-https ca-certificates curl software-properties-common`
  * `curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -`
  * `sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu focal stable"`
  * `apt-cache policy docker-ce`
  * `sudo apt install docker-ce`
  * `sudo systemctl status docker`
  * `sudo usermod -aG docker rune`
  * `su - rune`
  * `groups`
  * `docker version` (test)
* docker compose // guide used: https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-compose-on-ubuntu-20-04
  * `sudo curl -L "https://github.com/docker/compose/releases/download/1.29.2/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose`
  * `sudo chmod +x /usr/local/bin/docker-compose`
  * `docker-compose --version`
* test docker container with hello message
  * `docker run --rm archlinux:latest /bin/echo "HELLO SYS265 FROM RUNE"`
    * `docker run` runs a command from a new container.
***
#### **Creating a sample Python web app using Docker:**
* Resources used: https://www.softwarelearningacademy.com.tr/docker-nedir/#:~:text=DEVOPS%20(%20DOCKER%20).%20DevOps%2C%20yaz%C4%B1l%C4%B1m%20geli%C5%9Ftirme,operations)%20aras%C4%B1ndaki%20i%C5%9Fbirli%C4%9Fini%20ve%20ileti%C5%9Fimi%20g%C3%BC%C3%A7lendirmeyi%20ama%C3%A7layan
* Perplexity AI
<br></br>
* `mkdir python-docker-app`
* `cd python-docker-app`
* `vi app.py`
  * ![image](https://github.com/user-attachments/assets/9b2a3a35-a33e-44b6-a36a-6e43590a8336)
* `vi requirements.txt`
  * ![image](https://github.com/user-attachments/assets/14e60428-8f2b-4cb1-9828-0d73e097945b)
* `vi Dockerfile`
  * ![image](https://github.com/user-attachments/assets/daa61f6a-7ae1-40e0-b65b-538c768f3dfa)
* `docker build -t python-docker-image .`
* `docker run -d -p 8000:5000 python-docker-image`
* `docker ps`
* browse to docker01-rune:8000
  * PowerShell > Start-Process "http:docker01-rune:8000"
  * ![image](https://github.com/user-attachments/assets/32318ed6-220f-4983-b9be-24465b4bbd65)
***
#### **Dockerized Wordpress**
* dockerized wordpress // guide used: https://github.com/docker/awesome-compose/tree/master/wordpress-mysql
* `mkdir DockerizedWordPress`
* `cd /DockerizedWordPress`
* `nano docker-compose.yml`
* config from the guide:
  * ![image](https://github.com/user-attachments/assets/3f53c104-d81f-4d25-97cb-51e4d8170632)
  * ![image](https://github.com/user-attachments/assets/0d6f0f68-f425-4c40-b4cf-847889cf038a)
* `docker compose up -d`
* `docker ps`
  * ![image](https://github.com/user-attachments/assets/cc6b5c49-7b83-4a6c-95bf-acc6d96f9dd2)
* Browse to docker01-rune/wp-admin/install.php
  * ![image](https://github.com/user-attachments/assets/d7f2ff3b-5e51-48ee-b653-95192be57b58)
***
#### **Troubleshooting**
* Had some trouble with errors popping up when trying to join docker01-rune to the rune.local domain. Ended up referencing the SYS255 lab using realmd and tweaking the commands to use Ubuntu's apt package management system.
* docker run -d -P training/webapp python app.py was too depreciated and didn't work. I decided to make my own sample Python webapp for Docker!
* My IE Enhanced Security Configuration was messing up a lot of things during the Dockerized WordPress install. I found out that it was bugged in my Server Manager and was refusing to shut off. I found this command which worked to shut it off:
  * `function Disable-InternetExplorerESC {
    $AdminKey = "HKLM:\SOFTWARE\Microsoft\Active Setup\Installed Components\{A509B1A7-37EF-4b3f-8CFC-4F3A74704073}"
    $UserKey = "HKLM:\SOFTWARE\Microsoft\Active Setup\Installed Components\{A509B1A8-37EF-4b3f-8CFC-4F3A74704073}"
    Set-ItemProperty -Path $AdminKey -Name "IsInstalled" -Value 0
    Set-ItemProperty -Path $UserKey -Name "IsInstalled" -Value 0
    Stop-Process -Name Explorer -Force
    Write-Host "IE Enhanced Security Configuration (ESC) has been disabled." -ForegroundColor Green
}
Disable-InternetExplorerESC`
***
#### **Reflection** <br></br>
What a doozy. Not only did this lab have a lot of new concepts but had a lot of troubleshooting to get things working as they should. I was not previously familiar with the uses and configuration of dockers so this was a great learning opportunity.