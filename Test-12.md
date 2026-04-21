### Description of Requirement 12: 
> Use Ansible to install a yum package.

### Devices Used/Referenced: 
* Management 2
  * [mgmt02-forbid](https://github.com/laurathomas-roy/SYS-265-Final-Project/wiki/Management-2)
* Util 1
  * [util01-forbid](https://github.com/laurathomas-roy/SYS-265-Final-Project/wiki/Util)

# Test 12.1: 
## Verify the playbook runs successfully:
1. On mgmt02-forbid, run the Ansible playbook that installs the yum package.
  * `PLAYBOOK COMMAND`

### A successful test will show that...
  * The playbook is successfully run. 

***
_picture of a successful test_
***

# Test 12.2: 
## Verify package is installed: 
1. On util01-forbid, run the following commands:
  * `VERIFICATION COMMAND`

### A successful test will show that...
  * The yum package is successfully installed on util01-forbid.

***
_picture of a successful test_
***

# Test 12.3: 
## Verify the yum package works
1. Run the installed package’s version or help command:
  * `Status Command`

### A successful test will show that...
  * The installed package runs successfully.

***
_picture of a successful test_
***