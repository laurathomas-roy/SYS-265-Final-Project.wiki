### Description of Requirement 13: 
> Use Ansible to add a new Linux local user can be an SSH user or one with a password.

### Devices Used/Referenced: 
* DHCP 1
  * [dhcp01-forbid](https://github.com/laurathomas-roy/SYS-265-Final-Project/wiki/Dynamic-Host-Configuration-Protocol-1)
* DHCP 2
  * [dhcp02-forbid](https://github.com/laurathomas-roy/SYS-265-Final-Project/wiki/Dynamic-Host-Configuration-Protocol-2)
* Util 1
  * [util01-forbid](https://github.com/laurathomas-roy/SYS-265-Final-Project/wiki/Util)
* Management 2
  * [mgmt02-forbid](https://github.com/laurathomas-roy/SYS-265-Final-Project/wiki/Management-2)

# Test 13.1: 
## Verify user creation playbook runs successfully: 
1. On mgmt02-forbid, run the Ansible playbook that creates the Linux local user.
  * `ansible-playbook -i inventory.txt roles/three/wizard.yml`

<img width="520" height="271" alt="image" src="https://github.com/user-attachments/assets/d8cef98a-ad48-4931-8808-38db5db3b35d" />

### A successful test will show that...
  * The playbook completes successfully.

***
<img width="407" height="273" alt="image" src="https://github.com/user-attachments/assets/7c3cae70-4d59-4822-b4ed-431a8125ccc5" />

***

# Test 13.2: 
## Verify local account exists:
1. On the Linux system, run:
  * `id <username>`

### A successful test will show that...
  * The command returns valid UID/GID information for the new user.

***
<img width="432" height="54" alt="image" src="https://github.com/user-attachments/assets/60567ddf-74be-440d-a8dd-775efe5bf4a0" />

***

# Test 13.3: 
## Verify login or SSH access:
1. Log in locally or over SSH as the new user.
2. If SSH keys were configured, verify key-based login works.

### A successful test will show that...
  * The new account can authenticate as intended.

***
<img width="268" height="89" alt="image" src="https://github.com/user-attachments/assets/ad3d5cee-b1b3-4a49-afe2-65c4313fcb95" />

***
