### Description of Requirement 9: 
> Create a Domain Group Policy that applies corporate wallpaper to W1 + W2 + MGMT1.

### Devices Used/Referenced: 
* Management 1
  * [mgmt01-forbid](https://github.com/laurathomas-roy/SYS-265-Final-Project/wiki/Management-1)
* Workstation 1
  * [w01-forbid](https://github.com/laurathomas-roy/SYS-265-Final-Project/wiki/Workstation-1)
* Workstation 2
  * [w02-forbid](https://github.com/laurathomas-roy/SYS-265-Final-Project/wiki/Workstation-2)

# Test 9.1: 
## Verify that the wallpaper GPO is applied:
1. On mgmt01-forbid, w01-forbid, and w02-forbid run the following command: 
    * `gpupdate /force`
2. Log off and back on if necessary.

### A successful test will show that...
  * The wallpaper policy exists and is applied to mgmt01-forbid, w01-forbid, and w02-forbid.

***
_picture of a successful test_
***

# Test 9.2: 
## Verify the correct wallpaper is being displayed:
1. Open mgmt01-forbid, w01-forbid, and w02-forbid and confirm the wallpaper is displayed on the three machines. 

### A successful test will show that...
  * All three systems display the corporate wallpaper.

***
_picture of a successful test_
***

# Test 9.3: 
## Verify users can't override the policy and change the wallpaper manually. 
1. On mgmt01-forbid, go to Settings and try to change the wallpaper. 

### A successful test will show that...
  * The wallpaper cannot be changed by users, proving that the GPO was properly applied.

***
_picture of a successful test_
***