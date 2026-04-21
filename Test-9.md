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
    * `gpresult /r`
2. Log off and back on if necessary.

### A successful test will show that...
  * The wallpaper policy exists and is applied to mgmt01-forbid, w01-forbid, and w02-forbid.

***
<img width="266" height="179" alt="image" src="https://github.com/user-attachments/assets/393926c4-e15c-493a-8569-85fcd338310e" />

***
<img width="242" height="188" alt="image" src="https://github.com/user-attachments/assets/f19cb3b0-1c45-49e6-afc0-10af8786e1ee" />

***
<img width="241" height="176" alt="image" src="https://github.com/user-attachments/assets/133d7c13-b431-4a80-af46-cd3a34d1d6ac" />

***

# Test 9.2: 
## Verify the correct wallpaper is being displayed:
1. Open mgmt01-forbid, w01-forbid, and w02-forbid and confirm the wallpaper is displayed on the three machines. 

### A successful test will show that...
  * All three systems display the corporate wallpaper.

***
<img width="437" height="344" alt="image" src="https://github.com/user-attachments/assets/59968db2-350b-49bb-92a0-a88355d44596" />

***
<img width="461" height="360" alt="image" src="https://github.com/user-attachments/assets/52bee9dc-5ef1-4475-aa29-7c2de0a641d0" />

***
<img width="428" height="367" alt="image" src="https://github.com/user-attachments/assets/3f7b33f5-0368-4a97-9855-dcbfdefe8149" />

***

# Test 9.3: 
## Verify users can't override the policy and change the wallpaper manually. 
1. On mgmt01-forbid, go to Settings and try to change the wallpaper. 

### A successful test will show that...
  * The wallpaper cannot be changed by users, proving that the GPO was properly applied.

***
<img width="438" height="345" alt="image" src="https://github.com/user-attachments/assets/1246de9e-e75f-475a-85b2-d497a707249d" />

***