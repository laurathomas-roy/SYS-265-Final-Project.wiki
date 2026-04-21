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

<img width="354" height="266" alt="image" src="https://github.com/user-attachments/assets/0773bca7-ea08-465b-9929-465a992a52da" />

### A successful test will show that...
  * The playbook completes successfully without errors.

***
<img width="315" height="191" alt="image" src="https://github.com/user-attachments/assets/2abccaea-5bdd-4603-8736-66ccc63457d1" />

***

# Test 14.2: 
## Verify domain user exists in AD:
1. On mgmt01-forbid, open **Active Directory Users and Computers**.
2. Find the newly created domain user.

### A successful test will show that...
  * The new user appears in the expected OU/container.

***
<img width="554" height="214" alt="image" src="https://github.com/user-attachments/assets/829cfd2e-eb1e-4ab9-b22e-20d212ca9246" />

***

# Test 14.3: 
## Verify authentication with new domain user:
1. Log in to w01-forbid or w02-forbid using the new domain user.

### A successful test will show that...
  * The new domain user can log in successfully.

***
<img width="359" height="200" alt="image" src="https://github.com/user-attachments/assets/e014cfdb-cfc0-4ab6-a12d-8e5e97860ba1" />

***
