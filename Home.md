# Group 403s Final Project! :mage_man: 

# . ݁₊ ⊹ . ݁˖ . ݁Introduction . ݁₊ ⊹ .˖ . ݁
> Welcome to the SYS-265 final project wiki! This project was made by group 403: Laura Thomas-Roy, Sophia Levasseur, and Owen Kelly.

## . ݁₊ ⊹ . ݁˖ . Project Overview . ݁₊ ⊹ .˖ . ݁
> The goal of this project is to create a medium-sized enterprise from the ground up for a client. The timespan of this project will last for about three weeks, meeting one milestone for the first two weeks and a final deliverable in week three to stay on track. 

***
<img width="977" height="529" alt="image" src="https://github.com/user-attachments/assets/7d90d9bd-c0b1-4844-b2a4-f18092a3f9ad" />

***

# . ݁₊ ⊹ . ݁˖ . Environment Setup . ݁₊ ⊹ .˖ . ݁
| Name: | Link to Wiki: | LAN/WAN IP ADDR: | Description: |
| --- | --- | --- | --- |
| Domain Controller 1 | [Domain Controller 1 (dc01-403)](https://github.com/laurathomas-roy/SYS-265-Final-Project/wiki/Domain-Controller-1) | 172.1.16.12/24 | Server 2019 Core |
| Domain Controller 2 | [Domain Controller 2 (dc02-403)](https://github.com/laurathomas-roy/SYS-265-Final-Project/wiki/Domain-Controller-2) | 172.1.16.13/24 | Server 2019 Core |
| Distributed File System 1 | [Distributed File System 1 (dfs01-403)](https://github.com/laurathomas-roy/SYS-265-Final-Project/wiki/Distributed-File-System-1) | --- | Server 2019 Core | 
| Distributed File System 2 | [Distributed File System 2 (dfs02-403)](https://github.com/laurathomas-roy/SYS-265-Final-Project/wiki/Distributed-File-System-2) | --- | Server 2019 Core |
| Dynamic Host Configuration Protocol 1 | [Dynamic Host Configuration Protocol 1 (dhcp01-403)](https://github.com/laurathomas-roy/SYS-265-Final-Project/wiki/Dynamic-Host-Configuration-Protocol-1) | 172.16.1.10/24 | RockyOS |
| Dynamic Host Configuration Protocol 2 | [Dynamic Host Configuration Protocol 2 (dhcp02-403)](https://github.com/laurathomas-roy/SYS-265-Final-Project/wiki/Dynamic-Host-Configuration-Protocol-2) | 172.16.1.11/24 | RockyOS |
| Docker 1 | [Docker 1 (docker01-403)](https://github.com/laurathomas-roy/SYS-265-Final-Project/wiki/Docker-1) | 172.16.1.5/24 | Ubuntu |
| Firewall 1 | [Firewall 1 (fw01-403)](https://github.com/laurathomas-roy/SYS-265-Final-Project/wiki/Firewall-1) | WAN -> 10.0.17.250  LAN -> 172.16.1.2/24| PFSense Firewall between SYS265-WAN and GroupH2-LAN |
| Management 1 | [Management 1 (mgmt01-403)](https://github.com/laurathomas-roy/SYS-265-Final-Project/wiki/Management-1) | 172.16.1.14/24 | Server 2019 GUI |
| Management 2 | [Management 2 (mgmt02-403)](https://github.com/laurathomas-roy/SYS-265-Final-Project/wiki/Management-2) | 172.16.1.16/24 | Ubuntu |
| Util 1 | [Util 1 (util01-403)](https://github.com/laurathomas-roy/SYS-265-Final-Project/wiki/Util) | 172.16.1.15/24 | RockyOS |
| Workstation 1 | [Workstation 1 (wks01-403)](https://github.com/laurathomas-roy/SYS-265-Final-Project/wiki/Workstation-1) | 172.16.1.101/24 | Windows 10 |
| Workstation 2 | [Workstation 2 (wks02-403)](https://github.com/laurathomas-roy/SYS-265-Final-Project/wiki/Workstation-2) | 172.16.1.102/24 | Windows 10 |

# . ݁₊ ⊹ . ݁˖ . ݁Table of Contents . ݁₊ ⊹ .˖ . ݁

## [[Milestone 1]]
* Incorporation of Wiki, Issues, Labels, Milestones and Boards
* Build Documentation for each system involved
* Build RVTM that is in progress for each system
* Build a network diagram with relevant details and design
* Provide a quick video proving routing works (system to system, system to internet), WKS1 and WKS2 are AD Domain-joined, ADDS is redundant

## [[Milestone 2]]
* Ensure redundant Linux DHCP works
* Configure Ansible Controller and nodes
* Domain-join Util
* Configure MGMT02
* Update documentation

## [[Milestone 3]]
* Deploy Docker service
* Create DFS based profiles
* Configure Ansible services
* Configure Ansible users
* Complete Group Policy
* Complete Final Documentation