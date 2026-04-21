# Test Details: 

### Description of Requirement 4: 
> Util will be a system that you can provision with a new application via MGMT2 and Ansible. It can also be used to assist in meeting other requirements. Deploy an application that has not been covered in class to util, using an Ansible playbook.

### Devices Used/Referenced: 
* Management 2
  * [mgmt02-forbid](https://github.com/laurathomas-roy/SYS-265-Final-Project/wiki/Management-2)
* Util 1
  * [util01-forbid](https://github.com/laurathomas-roy/SYS-265-Final-Project/wiki/Util)

# Test 4.1: 
## This test will verify that the application was successfully deployed on mgmt02-forbid using Ansible:
1. On mgmt02-forbid, run the playbook command that installs the new application.
  * `ansible-playbook -i inventory.txt fun.yml`

### A successful test will show...
  * The playbook was successfully run without errors.

***
<img width="619" height="186" alt="image" src="https://github.com/user-attachments/assets/20087057-80a8-4ec6-889e-7d8e7d2c39de" />

***

# Test 4.2: 
## This test will verify that the new application was installed and is running on util01-forbid:
1. Log into util01-forbid and check the status of the applications package with the following command: 
  * `echo "joe" | figlet | cowsay | lolcat -a`
  * `cmatrix`

### A successful test will show...
  * The application is installed, running, and accessible on util01-forbid.

***
<img width="559" height="316" alt="image" src="https://github.com/user-attachments/assets/f9841788-130b-4253-9e34-8181f4577e2d" />

***
<img width="1273" height="852" alt="image" src="https://github.com/user-attachments/assets/80f89b48-0b20-42d8-a504-0a9e99329ff1" />

***