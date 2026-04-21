### Description of Requirement 14: 
> Use Ansible to add a new Windows domain user.

### Devices Used/Referenced: 
* Management 1
  * [mgmt01-forbid](https://github.com/laurathomas-roy/SYS-265-Final-Project/wiki/Management-1)
* Management 2
  * [mgmt02-forbid](https://github.com/laurathomas-roy/SYS-265-Final-Project/wiki/Management-2)

# Test 14.1: 
## Verify Ansible playbook runs successfully:
1. On mgmt02-forbid, run the Ansible playbook that creates the new Windows domain user.

### A successful test will show that...
  * The playbook completes successfully without errors.

***
_picture of a successful test_
***

# Test 14.2: 
## Verify domain user exists in AD:
1. On mgmt01-forbid, open **Active Directory Users and Computers**.
2. Find the newly created domain user.

### A successful test will show that...
  * The new user appears in the expected OU/container.

***
_picture of a successful test_
***

# Test 14.3: 
## Verify authentication with new domain user:
1. Log in to w01-forbid or w02-forbid using the new domain user.

### A successful test will show that...
  * The new domain user can log in successfully.

***
_picture of a successful test_
***
