| User | Password | IP | Domain | Hostname|
| --- | --- | --- | --- | --- |
| joe.eastman-loc | redacted | 172.16.1.14/24 | forbidden.local | mgmt01-forbid |

# Snapshot
1. We will begin by taking an initial snap of the Management 1 VM in our Proxmox environment.
2. Select your mgmt01 VM, and navigate to the Snapshot tab in the sidebar.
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
6. Rename: mgmt01-forbidden

***
<img width="348" height="97" alt="image" src="https://github.com/user-attachments/assets/b8fb7e2f-f7f4-42e9-9931-bd974d093424" />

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
<img width="605" height="324" alt="image" src="https://github.com/user-attachments/assets/96d091a2-367c-44c1-808c-e22afdca4a4d" />

***
<img width="397" height="277" alt="image" src="https://github.com/user-attachments/assets/45938cb7-11fb-4887-8f07-6c98bc832ca6" />

***

# Network Configuration
1. Network and Sharing Center -> Ethernet0 -> Properties -> Select Internet Protocol Version (TCP/IPv4) and click Properties
2. Select "Use the following IP address"
3. IP Address: 172.16.1.14
4. Subnet Mask: 255.255.255.0
5. Default Gateway: 172.16.1.2
6. Select "Use the following DNS server address"
7. Preferred DNS Server: 172.16.1.2
8. Click Ok to save work

***
<img width="530" height="564" alt="image" src="https://github.com/user-attachments/assets/f42d0356-3866-4772-a255-cbfa45dc3f38" />

***

# Domain Join 
1. Go to network settings and change the preferred DNS to dc01 and dc02
1. Navigate to Control Panel > System & Security > System > Advanced System Settings > Computer name (tab)
2. Click Change to edit the domain name
4. Use admin credentials 
  * forbidden\administrator

***
<img width="305" height="346" alt="image" src="https://github.com/user-attachments/assets/ef133610-25f6-45c5-b4c6-5591e69da7cf" />

***
<img width="477" height="239" alt="image" src="https://github.com/user-attachments/assets/ae3e2b03-d5a2-4ff1-8692-f46705d4459b" />

***
<img width="278" height="137" alt="image" src="https://github.com/user-attachments/assets/59f48a5b-9f3e-4d88-b71f-aacb72d47866" />

***

# Adding dc01 to Server Manager
1. Open up Server Manager and click Add Roles and Features for mgmt01
2. Add the following features and install: 

***
<img width="878" height="838" alt="image" src="https://github.com/user-attachments/assets/8b747275-e165-4c9d-b865-38ad0cc51583" />

***

3. Once the installation is complete, go to All Servers and right-click it, select Add Server, and search dc01-forbid.
4. Select dc01 and click ok

***
<img width="646" height="478" alt="image" src="https://github.com/user-attachments/assets/cbacecb8-d700-4914-bc1b-82dd33221412" />

***
<img width="438" height="314" alt="image" src="https://github.com/user-attachments/assets/1080b2a7-c8fc-4ee9-bf0c-137e5bbb76f3" />

***




***

***
