[sophias ansible lab documentation](https://github.com/sophialevasseur/SYS-265/wiki/Automation-with-Ansible-%7C-Environment-Setup)
***
| User | Password | Hostname | IP |
| --- | --- | --- | --- |
| joe.eastman-loc | Ch@mpl@1n!25 | mgmt02-forbidden | 172.16.1.101/24 |

# Snapshot
1. We will begin by taking an initial snap of the Workstation 1 VM in our Proxmox environment.
2. Select your w01 VM, and navigate to the Snapshot tab in the sidebar.
3. Click Take Snapshot and name your initial snap.

***
<img width="646" height="298" alt="image" src="https://github.com/user-attachments/assets/878072c3-cdc7-487e-bfc9-982acd67855f" />

***

# Network Adapters
1. In the same sidebar as the Snapshot tab, navigate to Hardware, click Add, and select Network Device
  * LAN --> SYS-265-02-LAN-GroupH2

***
<img width="617" height="215" alt="image" src="https://github.com/user-attachments/assets/9bb923c9-aa66-4a05-aacd-05d264f0d0a7" />

***

# Computer Hostname
1. Open File Explorer
2. Right-click on This PC
3. Click Properties
4. Click on Change Settings
5. Click Change next to To rename this computer…
6. Rename: w01-forbidden

***
<img width="438" height="275" alt="image" src="https://github.com/user-attachments/assets/25159b97-5da0-43a9-90b9-e67d65f7d8fa" />

***

# Admin Privileges
1. In the Windows search type lusrmgr.msc
2. Right-click on Users and select New User
3. Username: joe.eastman-loc
4. Full Name: joe.eastman-loc
5. Description: New Local Admin Acct
6. Create a password
7. Select Password never expires and then Create
8. Add your user to the local administrator's group.
9. Under Users click on the user you just added
10. Enter the following information:

***
<img width="301" height="306" alt="image" src="https://github.com/user-attachments/assets/a87a2f86-3eed-4d34-bad5-291abe4b5d26" />

***
<img width="359" height="200" alt="image" src="https://github.com/user-attachments/assets/a60b5949-02dd-4f68-b7ca-78e08916054f" />

***
<img width="397" height="277" alt="image" src="https://github.com/user-attachments/assets/45938cb7-11fb-4887-8f07-6c98bc832ca6" />

***

# Network Configuration
1. Network and Sharing Center -> Ethernet0 -> Properties -> Select Internet Protocol Version (TCP/IPv4) and click Properties
2. Select "Use the following IP address"
3. IP Address: 172.16.1.101
4. Subnet Mask: 255.255.255.0
5. Default Gateway: 172.16.1.2
6. Select "Use the following DNS server address"
7. Preferred DNS Server: 172.16.1.2
8. Click Ok to save work

***
<img width="281" height="323" alt="image" src="https://github.com/user-attachments/assets/ad8b4793-933d-4836-8e24-9c901bf5de5d" />

***


