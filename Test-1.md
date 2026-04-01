### Description of Requirement 1: 
> Redundant AD infrastructure using DC1 + DC2. One should be able to turn off DC1 or DC2, and still be able to manage AD and login via W1 + W2 + MGMT1.

# Test 1: 
### Verifying the 403 domain login with dc01 offline:

1. Log out of w01, w02, & mgmt01
2. Shutdown dc01 
3. Log in to w01 & w02 using a domain user account
4. Log in to mgmt01 using a domain admin account
5. Navigate to Server Manager > Tools > Active Directory Users and Computers and make a test user

* A successful test will show that...
  * The user can log in to w01, w02, and mgmt01 while dc01 is turned off
  *  The user can open Tools in AD and create a new user

# Test 2: 
### Verifying the 403 domain login with dc02 offline:

1. Log out of w01, w02, & mgmt01
2. Shutdown dc02 
3. Log in to w01 & w02 using a domain user account
4. Log in to mgmt01 using a domain admin account
5. Navigate to Server Manager > Tools > Active Directory Users and Computers and make a test user

* A successful test will show that...
  * The user can log in to w01, w02, and mgmt01 while dc02 is turned off
  *  The user can open Tools in AD and create a new user