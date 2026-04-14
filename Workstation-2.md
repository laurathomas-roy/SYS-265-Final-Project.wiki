| User | Password | Hostname | IP |
| --- | --- | --- | --- |
| joe.eastman-loc | Ch@mpl@1n!25 | w01-forbidden | DHCP: 172.16.1.100-125/24 |

# Snapshot
1. We will begin by taking an initial snap of the Workstation 2 VM in our Proxmox environment.
2. Select your w02 VM, and navigate to the Snapshot tab in the sidebar.
3. Click Take Snapshot and name your initial snap.

***
<img width="640" height="305" alt="image" src="https://github.com/user-attachments/assets/ad3a0068-eae8-420e-a09b-88d751ca8d92" />

***

# Network Adapters
1. In the same sidebar as the Snapshot tab, navigate to Hardware, click Add, and select Network Device
  * LAN --> SYS-265-02-LAN-GroupH2

***
<img width="625" height="238" alt="image" src="https://github.com/user-attachments/assets/78b4d476-0792-4e2c-add1-1637466a3cb9" />

***

# Computer Hostname
1. Open File Explorer
2. Right-click on This PC
3. Click Properties
4. Click on Change Settings
5. Click Change next to To rename this computer…
6. Rename: w01-forbidden

***
<img width="537" height="346" alt="image" src="https://github.com/user-attachments/assets/af6f293d-0947-48f5-a86d-693566df5c93" />

***
<img width="438" height="275" alt="image" src="https://github.com/user-attachments/assets/25159b97-5da0-43a9-90b9-e67d65f7d8fa" />

***

# Admin Privileges
1. In the Windows search type lusrmgr.msc
2. Right-click on Users and select New User
3. Username: joe.eastman-loc
4. Full Name: Joe Eastman the Magical Wizard
5. Description: New Local Admin Acct
6. Create a password
7. Select Password never expires and then Create
8. Add your user to the local administrator's group.
9. Under Users click on the user you just added
10. Enter the following information:

***
<img width="301" height="306" alt="image" src="https://github.com/user-attachments/assets/a87a2f86-3eed-4d34-bad5-291abe4b5d26" />

***
<img width="453" height="250" alt="image" src="https://github.com/user-attachments/assets/5f840e0f-a014-4958-8a8a-dd9384935b71" />

***
<img width="397" height="277" alt="image" src="https://github.com/user-attachments/assets/45938cb7-11fb-4887-8f07-6c98bc832ca6" />

***

# Network Configuration
1. Network and Sharing Center -> Ethernet0 -> Properties -> Select Internet Protocol Version (TCP/IPv4) and click Properties
2. Select "Use the following IP address"
3. IP Address: 172.16.1.102
4. Subnet Mask: 255.255.255.0
5. Default Gateway: 172.16.1.2
6. Select "Use the following DNS server address"
7. Preferred DNS Server: 172.16.1.2
8. Click Ok to save work

***
<img width="403" height="453" alt="image" src="https://github.com/user-attachments/assets/1b82c4be-cf24-446b-991a-959bfcfe46ca" />

***

# Domain Joining
1. Network and Sharing Center -> Ethernet0 -> Properties -> Select Internet Protocol Version (TCP/IPv4) and click Properties
2. Preferred DNS Server: 172.16.1.12
3. Alternate DNS Server: 172.16.1.13

***
<img width="492" height="137" alt="image" src="https://github.com/user-attachments/assets/520902fd-e82f-4335-9006-c51f6bbf0bd7" />

***

4. Search System Properties > View advanced system settings > Computer Name > Change domain

***

<img width="431" height="524" alt="image" src="https://github.com/user-attachments/assets/4a0a05dc-af04-4614-88ca-dc0218e51120" />

***
<img width="404" height="201" alt="image" src="https://github.com/user-attachments/assets/c0a502bd-10cd-4db5-a221-2c22a6f43ecb" />

***

# Enable Firewall Rules
To allow pinging, we enabled two firewall rules:

***
<img width="758" height="89" alt="image" src="https://github.com/user-attachments/assets/b1fc5138-bb80-4801-ac3d-13122aa33090" />

***
<img width="729" height="75" alt="image" src="https://github.com/user-attachments/assets/472e7ac1-1a9c-4b87-ab54-9e7ded92b01c" />

***
# Enabling DHCP
From the IPv4 properties, we set it to obtain an IP address automatically:

<img width="395" height="453" alt="image" src="https://github.com/user-attachments/assets/772058a5-1812-46f8-a131-1cd9940e84eb" />

***
We then released and renewed the IP address to get our new DHCP address!

<img width="622" height="448" alt="image" src="https://github.com/user-attachments/assets/50046c04-e52b-4adc-98d0-985919a8653b" />

<img width="733" height="545" alt="image" src="https://github.com/user-attachments/assets/20db88a0-cebc-47a1-85eb-af77e586769d" />