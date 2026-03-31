# Snapshot
1. We will begin by taking an initial snap of the firewall VM in our Proxmox environment.
2. Select your fw01 VM, and navigate to the Snapshot tab in the sidebar.
3. Click Take Snapshot and name your initial snap.

***
<img width="734" height="222" alt="image" src="https://github.com/user-attachments/assets/551af619-ff8a-4745-830a-b3eb25e819c8" />

***

# Network Adapters
1. In the same sidebar as the Snapshot tab, navigate to Hardware, click Add, and select Network Device
* You will add two network devices, one for the LAN and the other for the WAN
  * WAN -> SYS-265-01-WAN
  * LAN --> SYS-265-02-LAN-GroupH2

***
<img width="956" height="348" alt="image" src="https://github.com/user-attachments/assets/a58f7ae1-720a-4dd2-8499-cfcad1dc4d5d" />

***

# Assign Interfaces
1. Select 1 to reassign Network Interfaces and follow the following steps:
* "Should VLANS be set up now?" 
  * No

* WAN Interface Name
  * vtnet0

* LAN Interface Name
  * vtnet1

* "Would you like to proceed?"
  * Yes

***
<img width="638" height="356" alt="image" src="https://github.com/user-attachments/assets/7f67fa1e-9d15-431e-bd3f-8ac59176ee38" />

***


