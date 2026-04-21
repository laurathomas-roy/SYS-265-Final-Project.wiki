### Description of Requirement 13: 
> Use Ansible to add a new Linux local user can be an SSH user or one with a password.

### Devices Used/Referenced: 
* ...

# Test 13.1: 
## Verify user creation playbook runs successfully: 
1. On mgmt02-forbid, run the Ansible playbook that creates the Linux local user.
  * `Playbook command`

### A successful test will show that...
  * The playbook completes successfully.

***
_picture of a successful test_
***

# Test 13.2: 
## Verify local account exists:
1. On the Linux system, run:
  * `id <username>`

### A successful test will show that...
  * The command returns valid UID/GID information for the new user.

***
_picture of a successful test_
***

# Test 13.3: 
## Verify login or SSH access:
1. Log in locally or over SSH as the new user.
2. If SSH keys were configured, verify key-based login works.

### A successful test will show that...
  * The new account can authenticate as intended.

***
_picture of a successful test_
***
