### Description of Requirement 1: 
> Redundant AD infrastructure using DC1 + DC2. One should be able to turn off DC1 or DC2, and still be able to manage AD and login via W1 + W2 + MGMT1.

### Devices Used/Referenced: 
* Domain Controller 1
  * [dc01-forbid](https://github.com/laurathomas-roy/SYS-265-Final-Project/wiki/Domain-Controller-1)
* Domain Controller 2
  * [dc02-forbid](https://github.com/laurathomas-roy/SYS-265-Final-Project/wiki/Domain-Controller-2)
* Workstation 1
  * [w01-forbid](https://github.com/laurathomas-roy/SYS-265-Final-Project/wiki/Workstation-1)
* Workstation 2
  *  [w02-forbid](https://github.com/laurathomas-roy/SYS-265-Final-Project/wiki/Workstation-2)
* Management 1
  * [mgmt01-forbid](https://github.com/laurathomas-roy/SYS-265-Final-Project/wiki/Management-1)

# Test 1.1: 
## Verifying the 403 domain login with dc01-forbid offline:
1. Log out of w01-forbid, w02-forbid, & mgmt01-forbid.
2. Shutdown dc01-forbid.
3. Log in to w01-forbid & w02-forbid using a domain user account.
4. Log in to mgmt01-forbid using a domain admin account.
5. Navigate to **Server Manager** > **Tools** > **Active Directory Users and Computers** and make a test user

***
<img width="330" height="283" alt="{150ADB6D-899B-41EC-A403-38035C3019AB}" src="https://github.com/user-attachments/assets/6084f36d-f965-4dcb-a706-67d9391011b4" />

***

### A successful test will show that...
  * The user can log in to w01-forbid, w02-forbid, and mgmt01-forbid while dc01-forbid is turned off.
  * The user can open Tools in AD and create a new user.

# Test 1.2: 
## Verifying the 403 domain login with dc02-forbid offline:
1. Log out of w01-forbid, w02-forbid, & mgmt01-forbid.
2. Shutdown dc02-forbid.
3. Log in to w01-forbid & w02-forbid using a domain user account.
4. Log in to mgmt01-forbid using a domain admin account.
5. Navigate to **Server Manager** > **Tools** > **Active Directory Users and Computers** and make a test user.

### A successful test will show that...
  * The user can log in to w01-forbid, w02-forbid, and mgmt01-forbid while dc02-forbid is turned off.
  * The user can open Tools in AD and create a new user.