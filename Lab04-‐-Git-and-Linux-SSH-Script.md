**Objective** <br></br>
Understanding and working with Git - gain familiarity with git on Ubuntu, CentOS, and Windows, how to clone repositories, commit and push, as well as pull files from Git, and creating a script to add new users with RSA key authentication & no password.
***
**Table of Contents**
* Intro
  * [Vocab](#vocab)
  * [Resources Used](#resources-used)
  * [IP Assignments](#ip-assignments)
  * [Accounts](#accounts)

* Technical Content
  * [Installing Git on Ubuntu (docker01)](#installing-git-on-ubuntu-docker01)
  * [Installing Git on Windows (mgmt01)](#installing-git-on-windows-mgmt01)
  * [Installing Git on CentOS (web01)](##installing-git-on-centos-web01-rune)
  * [RSA Key Pair](#rsa-key-pair)
  * [Manual Creation: New User that Uses the RSA Private Key](#manual-creation-new-user-that-uses-the-rsa-private-key)
  * [Script: New User that Uses the RSA Private Key](#script-new-user-that-uses-the-rsa-private-key)

* Conclusion
  * [Troubleshooting](#troubleshooting)
  * [Reflection](#reflection)
***
#### **Vocab**
* Git: an open-source DevOps tool used for source code management, specifically for tracking changes in source code.
  * git clone: clones a repository into a new directory, creating remote-tracking branches
  * git add: updates index with the most current content, preparing for a commit
  * git status: displays a summary of which files have been changed according to the latest git add
  * git commit: creates a new commit of the current changes
  * git push: uploads local repository content to a remote repository 
  * git checkout: updates files in the local tree to match the version in the index
  * git pull:  updates a local repo with changes from a remote repo
* .sh file: shell script file to be executed by a Unix shell
*** 
#### **Resources used:**
* SYS255 Labs: https://docs.google.com/document/d/1fGtUcwb7131nRH1fk4nGSGXXOA4GkZb4n1snCJmlGeU/edit?tab=t.0#heading=h.2ijma45asmp2
* SYS265 Labs: https://docs.google.com/document/d/1549pq-JNdN6JLoh6C89aoi4PEQvcrqgThyiJgsuOAIE/edit?usp=sharing
* https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens#creating-a-fine-grained-personal-access-token
* Perplexity AI
* https://git-scm.com/docs/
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
#### **Installing Git on Ubuntu (docker01)**
* **Basic Installation:**
* `sudo apt-get install git`
* `git --version`
* `git clone https://github.com/rune-seregina/sys265-sp25`
  * ![image](https://github.com/user-attachments/assets/b5c147a0-a198-4359-b026-387e952d11f8)
* **Directory Structure**
* `mkdir ~/sys265-sp25/docker01`
* `mkdir ~/sys265-sp25/docker01/dockerproject`
* `mv app.py ~/sys265-sp25/docker01/dockerproject/app.py`
* `mv docker-compose.yml ~/sys265-sp25/docker01/dockerproject/docker-compose.yml`
* `mv Dockerfile ~/sys265-sp25/docker01/dockerproject/Dockerfile`
* `mv requirements.txt ~/sys265-sp25/docker01/dockerproject/requirements.txt`
* `sudo apt install try`
* `tree`
  * ![image](https://github.com/user-attachments/assets/c5d0d1b5-8569-4f1e-85ce-40f8ef1edc61)
* `echo "docker01 configuration" >> README.md`
* `git add .`
* `git status`
  * ![image](https://github.com/user-attachments/assets/2606e142-916f-41db-9095-d362fab46a98)
* `git config user.email rune.seregina@mymail.champlain.edu`
* `git config user.name rune`
* `git commit -m "added a readme`
* **Personal Access Token**
* Guide used: https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens#creating-a-fine-grained-personal-access-token
* Developer Settings > Personal Access Token > Generate new token > Set expiration, scopes, permissions
* Save this token securely
* Use it as a password when prompted such as when using the "git push" command
* `git push`
* ![image](https://github.com/user-attachments/assets/d9182af2-3ad3-4fee-b339-ef5534b89be4)
***
#### **Installing Git on Windows (mgmt01):**
* Visit: https://git-scm.com/downloads/win
* Similar steps, clone repo
  * `git clone https://github.com/rune-seregina/sys265-sp25`
  * `cd sys265-sp25`
  * `mkdir ~/Desktop/sys265-sp25/mgmt01`
  * `cd ~/Desktop/sys265-sp25/mgmt01`
  * `hostname`
  * `echo hostname >> README.md`
  * `git add .`
  * `git status`
  * `git commit -m "mgmt01 readme"`
 * Use a code to authenticate (browser login was finicky)
* ![image](https://github.com/user-attachments/assets/a06c7561-6f14-4176-a84d-8e21b96ba975)
* Uh oh... the word "hostname" was copied instead of the actual hostname. Let's redo this.
  * ![image](https://github.com/user-attachments/assets/008001b6-2a5e-49f7-aa45-b06ed66d39eb)
* Commit
  * ![image](https://github.com/user-attachments/assets/af2f9d75-0cd7-4467-a6ff-913a5e291dc0)
***
#### **Installing Git on CentOS (web01-rune):**
* `sudo yum install git`
* `git clone https://github.com/rune-seregina/sys265-sp25`
* let's organize a bit and make a placeholder file for a new shell script.
* `cd sys265-sp25`
* `mkdir -p linux/{public-keys,centos7}`
* `cd linux`
* `vi centos7/secure-ssh.sh`
  * ![image](https://github.com/user-attachments/assets/79155b16-7482-420c-937c-51d7ea16b1cd)
* `chmod +x centos7/secure-ssh.sh`
* publish:
  * `git config user.email rune.seregina@mymail.champlain.edu`
  * `git config user.name rune`
  * `git add .`
  * `git commit -m "added template secure-ssh.sh"`
  * `git push`
* ![image](https://github.com/user-attachments/assets/b39886a8-eea0-407e-ad21-2f594c32d81f)
***
#### **RSA Key Pair**
* `cd ~/sys265-sp25/linux/public-keys`
* `ssh-keygen -t rsa -C "sys265" (no passphrase)
* `cp ~/.ssh/id_rsa.pub .`
* publish
  * `git add .`
  * `git commit -m "public key"`
  * `git push`
* ![image](https://github.com/user-attachments/assets/9dc06662-84b2-46b1-9c46-d480faf8a92a)
***
#### **Manual Creation: New User that Uses the RSA Private Key**
* Synchronize docker01
  * `ssh rune@docker01-rune`
  * `cd sys265-sp25`
  * `git pull`
* Add user
  * `sudo useradd -m -d /home/sys265 -s /bin/bash sys265`
    * Explanation: creates a new user named "sys265" with a home directory and sets the user's login shell to bash (-m = make home directory if does not exist, -d = set home directory, -s = set login shell)
  * `sudo mkdir /home/sys265/.ssh`
    * Explanation: creates a .ssh directory within the new user's home directory
  * `sudo cp ~/sys265-sp25/linux/public-keys/id_rsa.pub /home/sys265/.ssh/authorized_keys`
    * Explanation: copies a public SSH key to the new user's file called authorized_keys, allowing for SSH access using key-based authentication
  * `sudo chmod 700 /home/sys265/.ssh`
    * Explanation: sets permissions of .ssh directory to rwx------, so only the owner has full access to the directory
  * `sudo chmod 600 /home/sys265/.ssh/authorized_keys`
    * Explanation: sets permissions of authorized_keys file to rw-------, restricting read and write access to only the owner and execute access to nobody
  * `sudo chown -R sys265:sys265 /home/sys265/.ssh`
    * Explanation: recusively (-R) changes ownership of the files and directories under the new user's .ssh directory to the new user
  * All of these commands collectively create a new user account with SSH key-based authentication
* Test Manual Configuration
* ![image](https://github.com/user-attachments/assets/8e301dde-bc48-4201-a332-764a0e68497d)
  * `ssh rune@web01-rune`
  * `ssh sys265@docker01-rune`
***
#### **Script: New User that Uses the RSA Private Key**
<br></br>
```
# secure-ssh.sh
# author: rune
# creates a new ssh user using $1 parameter
# adds a public key from the local repo or curled from the remote repo
# removes roots ability to ssh in

# check if username is provided
if [ $# -eq 0 ]; then
	echo "Please provide a username."
	exit 1
fi

username=$1

# Run commands to create user and necessary directories
sudo useradd -m -s /bin/bash $username
sudo mkdir -p /home/$username/.ssh
sudo cp ~/sys265-sp25/linux/public-keys/id_rsa.pub /home/$username/.ssh/authorized_keys
sudo chmod 700 /home/$username/.ssh
sudo chmod 600 /home/$username/.ssh/authorized_keys
sudo chown -R $username:$username /home/$username/.ssh

# disable root SSH (not necessary on Ubuntu)
sudo sed -i 's/^PermitRootLogin yes/PermitRootLogin no/' /etc/ssh/sshd_config

echo "User $username has been created with SSH access"
echo " Root SSH login has been disabled"
```
<br></br>
* ![image](https://github.com/user-attachments/assets/76bfa088-9862-4f5d-a49c-51249a0b2d0f)
* ![image](https://github.com/user-attachments/assets/368d5918-60fd-4f94-9f87-58bf70dd44ce)
* Looks good, lets commit changes to be able to move it over to docker01
  * `git add .`
  * `git commit -m "edited secure-ssh.sh"`
  * `git push`
* `ssh rune@docker01-rune`
* `cd sys2655-sp25`
* `git pull`
* `cd linux/centos7`
* `./secure-ssh.sh testuser12`
* `exit`
* `ssh rune@web01-rune`
* `ssh testuser12@docker01-rune`
  * ![image](https://github.com/user-attachments/assets/a1f3cd84-4df8-4be6-9d68-52b18bf271c7)
  * ![image](https://github.com/user-attachments/assets/984adc7b-4bcf-409a-8bf5-0e95fff23cde)
***
#### **Troubleshooting**
* No troubleshooting here!
***
#### **Reflection** <br></br>
This was a very fun lab which was very appreciated in helping me learn the applications of Git which I previously did not understand. I also liked working with multiple operating systems that all were connected to the same repository. I can see the contents of this lab being very useful to me in the future.