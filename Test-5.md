# Test Details: 

### Description of Requirement 5: 
> MGMT1, DC1, DC2, DFS1, DFS2 and your workstations represent your Active Directory Infrastructure. Your domain should be your groupname.local. Join all Windows systems to the domain and at least one of your Linux systems.

### Devices Used/Referenced: 
* Management 1
  * [mgmt01-forbid](https://github.com/laurathomas-roy/SYS-265-Final-Project/wiki/Management-1)
* Domain Controller 1
  * [dc01-forbid](https://github.com/laurathomas-roy/SYS-265-Final-Project/wiki/Domain-Controller-1)
* Domain Controller 2
  * [dc02-forbid](https://github.com/laurathomas-roy/SYS-265-Final-Project/wiki/Domain-Controller-2)
* Distributed File System 1
  * [dfs01-forbid](https://github.com/laurathomas-roy/SYS-265-Final-Project/wiki/Distributed-File-System-1)
* Distributed File System 2
  * [dfs02-forbid](https://github.com/laurathomas-roy/SYS-265-Final-Project/wiki/Distributed-File-System-2)
* Workstation 1
  * [w01-forbid](https://github.com/laurathomas-roy/SYS-265-Final-Project/wiki/Workstation-1)
* Workstation 2
  * [w02-forbid](https://github.com/laurathomas-roy/SYS-265-Final-Project/wiki/Workstation-2)
* Management 2 
  * [mgmt02-forbid](https://github.com/laurathomas-roy/SYS-265-Final-Project/wiki/Management-2)
* Util 1
  * [util01-forbid](url)
* Dynamic Host Configuration Protocol 1
  * [dhcp01-forbid](https://github.com/laurathomas-roy/SYS-265-Final-Project/wiki/Dynamic-Host-Configuration-Protocol-1)
* Dynamic Host Configuration Protocol 2
  * [dhcp02-forbid](https://github.com/laurathomas-roy/SYS-265-Final-Project/wiki/Dynamic-Host-Configuration-Protocol-2)
* Docker 1
  * [docker01-forbid](https://github.com/laurathomas-roy/SYS-265-Final-Project/wiki/Docker-1)

# Test 5.1: 
## This test will show that all Windows systems are connected to forbid.local:
1. On mgmt01-forbid, dc01-forbid, dc02-forbid, dfs01-forbid, dfs02-forbid, w01-forbid, and w02-forbid open Settings and navigate to **System Properties**.
2. Under the domain section, check that each system says it belongs to the forbid.local domain. 

### A successful test will show that...
  * All Windows systems are successfully joined to the forbid.local domain.

***
<img width="587" height="170" alt="{9F183D50-8F6F-4A4E-80C0-5A5209F6BFA1}" src="https://github.com/user-attachments/assets/0def3b72-daca-4814-9b1d-4b4618b7ca68" />

***

# Test 5.2: 
## This test will show that at least one of our Linux systems has been joined to the forbid.local domain:
1. Open your mgmt02 machine and run the following command: 
  * `realm list`

### A successful test will show that...
  * mgmt02-forbid has been successfully joined to the forbid.local domain as seen through the realm list command. 

***
<img width="323" height="127" alt="image" src="https://github.com/user-attachments/assets/2bff5c4c-43da-4f39-8d9b-16b0e5066c02" />

***
<img width="226" height="118" alt="image" src="https://github.com/user-attachments/assets/222df01b-4f72-43e9-a05c-db5dcab4e42d" />

***
<img width="224" height="122" alt="image" src="https://github.com/user-attachments/assets/7396fdb0-8e70-4772-b112-0e814a9fbf26" />

***
<img width="219" height="114" alt="image" src="https://github.com/user-attachments/assets/b5821f07-1b34-4119-af0d-54480aecc731" />

***
<img width="242" height="115" alt="image" src="https://github.com/user-attachments/assets/b4a6151b-649f-422d-8972-46fbe2f5f428" />

***