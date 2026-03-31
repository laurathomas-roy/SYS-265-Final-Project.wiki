|User
# Snapshot
1. We will begin by taking an initial snap of the firewall VM in our Proxmox environment.
2. Select your fw01 VM, and navigate to the Snapshot tab in the sidebar.
3. Click Take Snapshot and name your initial snap.

***
IMAGE

***

# Network Adapters
1. In the same sidebar as the Snapshot tab, navigate to Hardware, click Add, and select Network Device
* You will add two network devices, one for the LAN and the other for the WAN
  * WAN -> SYS-265-01-WAN
  * LAN --> SYS-265-02-LAN-GroupH2

***
IMAGE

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
3. Username: sophia.levasseur-loc
4. Full Name: sophia.levasseur-loc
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


