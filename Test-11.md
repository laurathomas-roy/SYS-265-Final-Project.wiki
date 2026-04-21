### Description of Requirement 11: 
> Use Ansible to install an apt-package.

### Devices Used/Referenced: 
* DHCP 1
  * [dhcp01-forbid](https://github.com/laurathomas-roy/SYS-265-Final-Project/wiki/Dynamic-Host-Configuration-Protocol-1)
* DHCP 2
  * [dhcp02-forbid](https://github.com/laurathomas-roy/SYS-265-Final-Project/wiki/Dynamic-Host-Configuration-Protocol-2)
* Util 1
  * [util01-forbid](https://github.com/laurathomas-roy/SYS-265-Final-Project/wiki/Util)
* Management 2
  * [mgmt02-forbid](https://github.com/laurathomas-roy/SYS-265-Final-Project/wiki/Management-2)

# Test 11.1: 
## Verify the playbook runs successfully:
1. On mgmt02-forbid, run the Ansible playbook that installs the apt package.

<img width="418" height="201" alt="image" src="https://github.com/user-attachments/assets/9255f3a7-b18a-48ec-9d91-d6d4002b6c37" />

### A successful test will show that...
  * The playbook is successfully run. 

***
Below shows that the playbook is run without errors (does not say changed due to being run before):

<img width="269" height="188" alt="image" src="https://github.com/user-attachments/assets/0309b31a-7550-479c-aeca-32a3f01a9bd2" />

Below shows the change on util01-forbid, as there is now a new user (wizard) in /etc/passwd:

<img width="502" height="61" alt="image" src="https://github.com/user-attachments/assets/7d889e59-f78d-4b7c-938f-3e9da4eedfc6" />

***