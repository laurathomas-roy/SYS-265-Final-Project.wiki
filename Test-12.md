### Description of Requirement 12: 
> Use Ansible to install a ~~yum~~ snap package.

### Devices Used/Referenced: 
* DHCP 1
  * [dhcp01-forbid](https://github.com/laurathomas-roy/SYS-265-Final-Project/wiki/Dynamic-Host-Configuration-Protocol-1)
* DHCP 2
  * [dhcp02-forbid](https://github.com/laurathomas-roy/SYS-265-Final-Project/wiki/Dynamic-Host-Configuration-Protocol-2)
* Util 1
  * [util01-forbid](https://github.com/laurathomas-roy/SYS-265-Final-Project/wiki/Util)
* Management 2
  * [mgmt02-forbid](https://github.com/laurathomas-roy/SYS-265-Final-Project/wiki/Management-2)

# Test 12.1: 
## Verify the playbook runs successfully:
1. On mgmt02-forbid, run the Ansible playbook that installs the snap package.

`ansible-playbook -i inventory.txt roles/three/wizard.yml`

<img width="349" height="165" alt="image" src="https://github.com/user-attachments/assets/50563523-14f1-47d8-bbe7-2c3d163cd940" />

### A successful test will show that...
  * The playbook is successfully run. 

***
Below shows that the playbook is run without errors (does not say changed due to being run before):

<img width="320" height="190" alt="image" src="https://github.com/user-attachments/assets/61f52b8e-0c40-4c73-aac8-a9670cc8118b" />

Below shows the change on util01-forbid, as tree (or htop, in the case of the demo) is installed.

<img width="477" height="162" alt="image" src="https://github.com/user-attachments/assets/e2ad324e-02f6-475e-a778-c524639aacff" />

***