### Goal:
> Similar to the Automation with Ansible Lab we did earlier in the semester, there will be an Ansible controller (mgmt02) and two nodes (dhcp01 and dhcp02). This page will show the setup steps for setting up our Ansible controller. 

### Devices Used: 
* Management 2
  * [mgmt02-forbid](https://github.com/laurathomas-roy/SYS-265-Final-Project/wiki/Management-2)
* DHCP 1
  * [dhcp01-forbid](https://github.com/laurathomas-roy/SYS-265-Final-Project/wiki/Dynamic-Host-Configuration-Protocol-1)
* DHCP 2
  * [dhcp02-forbid](https://github.com/laurathomas-roy/SYS-265-Final-Project/wiki/Dynamic-Host-Configuration-Protocol-2)
* Util 
  * [util01-forbid](https://github.com/laurathomas-roy/SYS-265-Final-Project/wiki/Util)

# Setting up VMs for Ansible and Installation Process:
### 1. On mgmt02, util, dhcp01, and dhcp02, create user accounts named deployer (make sure they all have the same passwords). 
* Creating a user named deployer
  * `sudo adduser deployer`
* Creating a password for deployer
  * `sudo user passwd deployer`
* Adding the user to the sudo group
  * `sudo usermod -aG sudo deployer`

***
<img width="818" height="165" alt="image" src="https://github.com/user-attachments/assets/382550e0-4a8f-41b6-8123-10526d36cd61" />

<img width="817" height="160" alt="image" src="https://github.com/user-attachments/assets/643a306d-ceb9-4777-87dc-add02bc0512b" />

<img width="825" height="163" alt="image" src="https://github.com/user-attachments/assets/095781aa-22ae-4bc0-8fd0-3afa21f2f623" />

***

### 2. Create the directory and file /etc/sudoers.d/forbidden on all Linux systems (mgmt02, util, dhcp01, and dhcp02). This file will allow the deployer user to elevate without having to use credentials, which is necessary for Ansible deployments. Add the following lines to the file: 
  * `cd /etc/sudoers.d`
  * `sudo vi forbidden`

***
<img width="633" height="112" alt="image" src="https://github.com/user-attachments/assets/c3ea7955-0927-492b-8c9e-056b877ed914" />

<img width="650" height="110" alt="image" src="https://github.com/user-attachments/assets/dcce19c6-3f44-490d-a8b0-b5ab8b4bd39e" />

<img width="658" height="137" alt="image" src="https://github.com/user-attachments/assets/485bdb43-1a6b-445a-8065-bc4f77e9dd81" />

***

### 3. As the deployer user on mgmt02, create an RSA keypair with a passphrase-protected private key and using ssh-copy-id, add deployer@mgmt02-forbid public key to the deployer accounts on dhcp01 and dhcp02. Make sure that you are using your deployer acc and not your name acc, and that this is all on mgmt02.
  * Generate the key:
    * `ssh-keygen`
    * Hit enter for no passphrase
  * Copy key to dhcp01/02:
    * `ssh-copy-id -i ~/.ssh/id_ed25519 deployer@dhcp01-forbid`
    * `ssh-copy-id -i ~/.ssh/id_ed25519 deployer@dhcp02-forbid`
    * `ssh-copy-id -i ~/.ssh/id_ed25519 deployer@util01-forbid`
  * Start the agent:
    * `eval $(ssh-agent)`
  * Increase the time needed before requiring credentials (This sets it to 4 hours in between)
    * `ssh-add -t 14400`

***
<img width="467" height="134" alt="image" src="https://github.com/user-attachments/assets/4c31a8dd-1976-4588-846c-a8e9cb3a92a9" />

***
<img width="457" height="97" alt="image" src="https://github.com/user-attachments/assets/cbd507e5-69db-4650-9069-c1e7ea9d66b5" />

***
<img width="725" height="408" alt="image" src="https://github.com/user-attachments/assets/9488230f-f458-4cb4-846a-ab5b76859d1d" />

***

### 4. Check to see if you can ssh from mgmt02 into util and dhcp01/02 without password  
* `ssh deployer@dhcp01-forbid`
* `hostname && whoami`

***
<img width="435" height="134" alt="image" src="https://github.com/user-attachments/assets/1dba8aac-5074-4146-b995-6db8f2d3991a" />

***
<img width="360" height="161" alt="image" src="https://github.com/user-attachments/assets/6020ad5b-39c8-4a1c-a7a7-0be1f7d0011b" />

***
<img width="587" height="288" alt="image" src="https://github.com/user-attachments/assets/69e1c5b9-7fdb-493b-9507-6257519bcc09" />

***

### 5. Install Ansible 
* Command to install Ansible
  * `sudo apt install ansible sshpass python3-paramiko`
* Command to check the Ansible version
  * `ansible --version`

***
<img width="530" height="248" alt="image" src="https://github.com/user-attachments/assets/779f119a-d702-4f84-87eb-92392907942a" />

<img width="737" height="156" alt="image" src="https://github.com/user-attachments/assets/200da7b7-b2d5-4b8f-94e6-ff19a6c2e317" />

***

### 6. Create Ansible directory and add hosts to the directory file.
* Creates an Ansible directory with a nested roles folder:
  * `mkdir -p ansible/roles`
* Moves into the Ansible working directory:
  * `cd ansible/`
* Adds the host dhcp01-forbid to the Ansible inventory file:
  * `echo dhcp01-forbid >> inventory.txt`
* Adds the host dhcp02-forbid to the Ansible inventory file:
  * `echo dhcp02-forbid >> inventory.txt`
* Adds the host util01-forbid to the Ansible inventory file:
  * `echo util01-forbid >> inventory.txt`
* Displays the contents of the inventory file to verify hosts:
  * `cat inventory.txt`
* Tests SSH connectivity to all listed hosts using Ansible’s ping module:
  * `ansible all -m ping -i inventory.txt`

***
<img width="438" height="140" alt="image" src="https://github.com/user-attachments/assets/7ea5dcf3-0de6-4484-b00f-4e04145154fd" />

***
<img width="907" height="441" alt="image" src="https://github.com/user-attachments/assets/e1b9c1c3-8183-46ec-8fc1-4a4176f7fd58" />

***
<img width="418" height="216" alt="image" src="https://github.com/user-attachments/assets/c3f75307-a2d4-49e3-aa1c-68646141bd5f" />

***
<img width="972" height="227" alt="image" src="https://github.com/user-attachments/assets/b8520e88-dc20-4d9a-b095-772425e54792" />

***
<img width="588" height="355" alt="image" src="https://github.com/user-attachments/assets/53477dc4-99b1-4c60-9c30-b2ddfeaf0662" />


### 7. Adding a playbook  
* Create the playbook fun.yml in the roles directory
  * cd ansible/roles
  * sudo vi fun.yml
* Add the following content to your playbook

***
<img width="330" height="226" alt="image" src="https://github.com/user-attachments/assets/4f8eecef-79b4-46bb-8afd-286b2029b9fc" />

***
* Run the playbook
  * ansible-playbook -i inventory.ini fun.yml
* Once installed, try these commands for a successful install

<img width="465" height="143" alt="image" src="https://github.com/user-attachments/assets/e87babe4-72c6-44f2-ac49-580f149f9734" />

***
<img width="384" height="110" alt="image" src="https://github.com/user-attachments/assets/2f7cec3f-634b-4a9b-b13d-49727ea27291" />

***
`cmatrix`

<img width="910" height="513" alt="image" src="https://github.com/user-attachments/assets/6227ff2e-735d-469a-927d-3b0397f06410" />

