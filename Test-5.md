# Test Details: 

### Description of Requirement 5: 
> MGMT1, DC1, DC2, DFS1, DFS2 and your workstations represent your Active Directory Infrastructure. Your domain should be your groupname.local. Join all Windows systems to the domain and at least one of your Linux systems.

### Devices Used/Referenced: 
* Management 1
  * [mgmt01-forbidden](https://github.com/laurathomas-roy/SYS-265-Final-Project/wiki/Management-1)
* Domain Controller 1
  * [dc01-forbidden](https://github.com/laurathomas-roy/SYS-265-Final-Project/wiki/Domain-Controller-1)
* Domain Controller 2
  * [dc02-forbidden](https://github.com/laurathomas-roy/SYS-265-Final-Project/wiki/Domain-Controller-2)
* Distributed File System 1
  * [dfs01-forbidden](https://github.com/laurathomas-roy/SYS-265-Final-Project/wiki/Distributed-File-System-1)
* Distributed File System 2
  * [dfs02-forbidden](https://github.com/laurathomas-roy/SYS-265-Final-Project/wiki/Distributed-File-System-2)
* Workstation 1
  * [w01-forbidden](https://github.com/laurathomas-roy/SYS-265-Final-Project/wiki/Workstation-1)
* Workstation 2
  * [w02-forbidden](https://github.com/laurathomas-roy/SYS-265-Final-Project/wiki/Workstation-2)
* Management 2 
  * [mgmt02-forbidden](https://github.com/laurathomas-roy/SYS-265-Final-Project/wiki/Management-2)

# Test 5.1: 
### This test will show that all Windows systems are connected to forbidden.local.
1. On mgmt01, dc01, dc02, dfs01, dfs02, w01, and w02 open Settings and navigate to System Properties
2. Under the domain section, check that each system says it belongs to the forbidden.local domain. 

* A successful test will show that...
  * All Windows systems are successfully joined to the forbidden.local domain.

***
<img width="587" height="170" alt="{9F183D50-8F6F-4A4E-80C0-5A5209F6BFA1}" src="https://github.com/user-attachments/assets/0def3b72-daca-4814-9b1d-4b4618b7ca68" />

***


# Test 5.2: 
### This test will show that at least one of our Linux systems (mgmt02) has been joined to the forbidden.local domain
1. Open your mgmt02 machine and run the following command: 
  * `realm list`


* A successful test will show that...
  * mgmt02 has been successfully joined to the forbidden.local domain as seen through the realm list command. 



