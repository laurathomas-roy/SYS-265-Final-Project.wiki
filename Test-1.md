### Description of Requirement 1: 
> Redundant AD infrastructure using DC1 + DC2. One should be able to turn off DC1 or DC2, and still be able to manage AD and login via W1 + W2 + MGMT1.

### Devices Used/Referenced: 
* Domain Controller 1
  * [dc01-forbidden](https://github.com/laurathomas-roy/SYS-265-Final-Project/wiki/Domain-Controller-1)
* Domain Controller 2
  * [dc02-forbidden](https://github.com/laurathomas-roy/SYS-265-Final-Project/wiki/Domain-Controller-2)
* Workstation 1
  * [w01-forbidden](https://github.com/laurathomas-roy/SYS-265-Final-Project/wiki/Workstation-1)
* Workstation 2
  *  [w02-forbidden](https://github.com/laurathomas-roy/SYS-265-Final-Project/wiki/Workstation-2)
* Management 1
  * [mgmt01-forbidden](https://github.com/laurathomas-roy/SYS-265-Final-Project/wiki/Management-1)

# Test 1.1: 
### Verifying the 403 domain login with dc01 offline:

1. Log out of w01, w02, & mgmt01
2. Shutdown dc01 

***
<img width="724" height="565" alt="{D8A6C1AD-372D-45C1-A44F-3C94DF2B754E}" src="https://github.com/user-attachments/assets/2cfab2ff-31aa-4eb4-8da0-7f6e0ed841ad" />

***

3. Log in to w01 & w02 using a domain user account

* w01:

***
<img width="419" height="380" alt="{3ADF7CD8-604D-4AEF-BE68-9728E9C69D35}" src="https://github.com/user-attachments/assets/0b0a1d09-cda2-4da7-9022-b7e73ea2631d" />

***

* w02: 

***
<img width="419" height="380" alt="{3ADF7CD8-604D-4AEF-BE68-9728E9C69D35}" src="https://github.com/user-attachments/assets/965ebad4-2ddc-4a50-9246-131b5314b5b3" />

***

4. Log in to mgmt01 using a domain admin account
* mgmt01

***
<img width="710" height="532" alt="{19E24F96-56BA-49CC-B1D5-C49D5957B0DC}" src="https://github.com/user-attachments/assets/32fa3569-1f3f-4b24-ab21-074d23812e5e" />

***

5. Navigate to Server Manager > Tools > Active Directory Users and Computers and make a test user

***
<img width="330" height="283" alt="{150ADB6D-899B-41EC-A403-38035C3019AB}" src="https://github.com/user-attachments/assets/6084f36d-f965-4dcb-a706-67d9391011b4" />

***

* A successful test will show that...
  * The user can log in to w01, w02, and mgmt01 while dc01 is turned off
  *  The user can open Tools in AD and create a new user

# Test 1.2: 
### Verifying the 403 domain login with dc02 offline:

1. Log out of w01, w02, & mgmt01
2. Shutdown dc02 
3. Log in to w01 & w02 using a domain user account
4. Log in to mgmt01 using a domain admin account
5. Navigate to Server Manager > Tools > Active Directory Users and Computers and make a test user

* A successful test will show that...
  * The user can log in to w01, w02, and mgmt01 while dc02 is turned off
  *  The user can open Tools in AD and create a new user