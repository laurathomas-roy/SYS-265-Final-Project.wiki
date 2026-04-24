### Description of Requirement 8: 
> Create a Domain Group Policy that allows W1 + W2 to remote desktop between one another.

### Devices Used/Referenced: 
* Workstation 1
  * [w01-forbid](https://github.com/laurathomas-roy/SYS-265-Final-Project/wiki/Workstation-1)
* Workstation 2
  * [w02-forbid](https://github.com/laurathomas-roy/SYS-265-Final-Project/wiki/Workstation-2)

# Test 8.1: 
## Verify that the GPO applied to w01-forbid and w02-forbid:
1. On w01-forbid and w02-forbid run the following commands:
  * `gpupdate /force`
  * `gpresult /r`

### A successful test will show that...
  * The remote desktop GPO was applied on both w01-forbid and w02-forbid.

***
<img width="401" height="168" alt="image" src="https://github.com/user-attachments/assets/88a16541-3264-43a8-9dc8-fe12b94ec2f6" />

***
<img width="424" height="179" alt="image" src="https://github.com/user-attachments/assets/4a3f4b7c-b510-4fc8-a532-bed9f97a7ac8" />

***

# Test 8.2: 
## Verify that the remote desktop works from w01-forbid to w02-forbid:
1. From w01-forbid, open Remote Desktop Connection. 
2. Connect to w02-forbid using the proper credentials. 

### A successful test will show that...
  * w01-forbid can open a remote desktop session to w02-forbid.

***
<img width="720" height="191" alt="image" src="https://github.com/user-attachments/assets/f416a22a-ab31-459b-b4b5-7025d51f3445" />

***

# Test 8.3: 
## Verify that the remote desktop works from w02-forbid to w01-forbid:
1. From w02-forbid, open Remote Desktop Connection. 
2. Connect to w01-forbid using the proper credentials. 

### A successful test will show that...
  * w02-forbid can open a remote desktop session to w01-forbid.

***
<img width="1471" height="691" alt="image" src="https://github.com/user-attachments/assets/5b7e4beb-9c22-4428-aef7-b73852c1b025" />

***
