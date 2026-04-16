### Description of Requirement 6: 
> Create an AD security group called linux-admins. Members of this group should be able to sudo to root on one of your Linux systems (this has some implied sub-requirements).

### Devices Used/Referenced: 
* Management 2
  * [mgmt01-forbid](https://github.com/laurathomas-roy/SYS-265-Final-Project/wiki/Management-1)
* Dynamic Host Configuration Protocol 1
  * [dhcp01-forbid](https://github.com/laurathomas-roy/SYS-265-Final-Project/wiki/Dynamic-Host-Configuration-Protocol-1)

# Test 6.1: 
## Verify AD group exists
1. On mgmt01-forbid, open Active Directory Users and Computers.
2. Locate the group linux-admins.

### A successful test will show that...
  * The linux-admins group exists in AD.

***
<img width="454" height="281" alt="image" src="https://github.com/user-attachments/assets/7caed104-7c34-4e23-a964-ba81ecbb55d7" />

***

# Test 6.2: 
## Verify group member can sudo on Linux:
1. Add a domain user to linux-admins.
2. Log on to a Linux machine (dhcp01-forbid) as our normal joe user.
3. Run the following command:
    * `su joe.eastman-adm@forbidden.local`
    * `sudo whoami`

### A successful test will show that...
  * The command returns root, showing that our linux-admins group has root privileges.

***
<img width="466" height="86" alt="image" src="https://github.com/user-attachments/assets/2d29be79-d92f-4102-ac44-a99a86c5524e" />

***

# Test 6.3:
## Verify that a user who isn't in the group can not sudo in:
1. Add a domain user to linux-admins.
2. Log on to a Linux machine (dhcp01-forbid) as our normal joe user.
3. Run the following command:
    * `su test@forbidden.local`
    * `sudo whoami`

### A successful test will show...
  * The command is denied, showing that the user does not have sudo rights.

***
<img width="391" height="160" alt="image" src="https://github.com/user-attachments/assets/4e9aecc1-da7a-416e-850f-b7edeec52c58" />

***
