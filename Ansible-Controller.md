### Goal:
> Similar to the Automation with Ansible Lab we did earlier in the semester, there will be an Ansible controller (mgmt02) and two nodes (dhcp01 and dhcp02). This page will show the setup steps for setting up our Ansible controller. 

### Devices Used: 
* Management 2
  * [mgmt02-forbid](https://github.com/laurathomas-roy/SYS-265-Final-Project/wiki/Management-2)
* DHCP 1
  * [dhcp01-forbid](https://github.com/laurathomas-roy/SYS-265-Final-Project/wiki/Dynamic-Host-Configuration-Protocol-1)
* DHCP 2
  * [dhcp02-forbid](https://github.com/laurathomas-roy/SYS-265-Final-Project/wiki/Dynamic-Host-Configuration-Protocol-2)

# Setting up VMs for Ansible:
1. On mgmt02, dhcp01, and dhcp02, create user accounts named deployer (make sure they all have the same passwords). 
* Creating a user named deployer
  * `sudo adduser deployer`
* Creating a password for deployer
  * `sudo user passwd deployer`
* Adding the user to the sudo/wheel groups
  * `sudo usermod -aG wheel deployer`
  * `sudo usermod -aG sudo deployer`

2. Create the directory and file /etc/sudoers.d/forbidden on all Linux systems (mgmt02, dhcp01, and dhcp02). This file will allow the deployer user to elevate without having to use credentials, which is necessary for Ansible deployments. Add the following lines to the file: 
  * `cd /etc/sudoers.d`
  * `sudo vi forbidden`

***
<img width="896" height="220" alt="image" src="https://github.com/user-attachments/assets/4d18c981-f9f1-4b94-8acf-900ecb688760" />

***

3. As the deployer user on mgmt02, create an RSA keypair with a passphrase-protected private key and using ssh-copy-id, add deployer@mgmt02-forbid public key to the deployer accounts on dhcp01 and dhcp02. Make sure that you are using your deployer acc and not your name acc, and that this is all on mgmt02.
  * Generate the key:
    * `ssh-keygen`
  * Copy key to dhcp01/02:
    * `ssh-copy-id -i ~/.ssh/id_ed25519 deployer@dhcp01-forbid`
    * `ssh-copy-id -i ~/.ssh/id_ed25519 deployer@dhcp02-forbid`
  * Start the agent:
    * `eval $(ssh-agent)`
  * Increase the time needed before requiring credentials (This sets it to 4 hours in between)
    * `ssh-add -t 14400`

4. Install Ansible 
* `sudo apt install ansible sshpass python3-paramiko`




