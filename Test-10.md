### Description of Requirement 10: 
> Create a Domain group policy that moves W1 and W2 user profiles and home directories to a DFS share.


### Devices Used/Referenced: 
* Workstation 1
  * [w01-forbid](https://github.com/laurathomas-roy/SYS-265-Final-Project/wiki/Workstation-1)
* Workstation 2
  * [w02-forbid](https://github.com/laurathomas-roy/SYS-265-Final-Project/wiki/Workstation-2)

# Test 10.1: 
## Verify GPO/folder redirection applies:
1. On w01-forbid and w02-forbid, log in as a test domain user.
2. Run the following commands: 
  * `gpresult /r`
3. Confirm the folder redirection/profile policy is applied.

### A successful test will show that...
  *  The correct GPO is listed and applied on both workstations.

***
<img width="319" height="237" alt="image" src="https://github.com/user-attachments/assets/95e8e286-7a97-4d1f-9ca1-a9b14d15bf38" />

***
<img width="278" height="212" alt="image" src="https://github.com/user-attachments/assets/9954b999-3259-468b-93c5-1953d8163d0a" />

***

# Test 10.2: 
## Verify files are redirected to DFS share:
1. While logged in as the test user on w01-forbid, create a file in the redirected home/profile-related folder.
2. Browse to the DFS share location from mgmt01-forbid or the workstation.

### A successful test will show that...
  * The created file appears in the correct DFS-backed location.

***
_picture of a successful test_
***

# Test 10.3: 
## Verify access from second workstation:
1. Log in as the same user on w02-forbid.
2. Open the redirected folder and confirm the file created on w01-forbid is present.

### A successful test will show that...
  *  User data follows the user between w01-forbid and w02-forbid through the DFS share.

***
_picture of a successful test_
***
