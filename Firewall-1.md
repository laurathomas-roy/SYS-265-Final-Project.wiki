| User | Password | WAN IP | LAN IP | Domain | Hostname|
| --- | --- | --- | --- | --- | --- |
| admin | redacted | 10.0.17.2/24 | 172.16.1.2/24 | forbidden.local | fw01-forbid |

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
### 1. Select 1 to reassign Network Interfaces and follow the following steps:

***
<img width="708" height="290" alt="image" src="https://github.com/user-attachments/assets/dbc64de5-4450-4941-9a11-295d96458bb0" />

***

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

### 2. Select 2 to Set WAN interface IP address
* "Enter the number of the interface you wish to configure"
 * 1 (WAN)

* "Configure IPv4 address WAN interface via DHPC?"
  * No

* "Enter the new WAN IPv4 address"
  * 10.0.17.250

* "Enter the new WAN IPv4 subnet bit count"
  * 24

* "For a WAN, enter the new WAN IPv4 upstream gateway address"
  * 10.0.17.2

* "Configure IPv6 address WAN interface via DHPC6"
  * No

* "Press enter for none"
* "Do you want to revert to http as the web configurator protocol?"
  * No

* You should be back at the main firewall screen

***

### 3. Select 2 to set the LAN interface IP address
* "Enter the number of the interface you wish to configure"
  * 2 (LAN)

* "Enter the new LAN IPv4 address"
  * 172.16.1.2

* "Enter the new LAN IPv4 subnet bit count"
  * 24

* "For a LAN, enter the new WAN IPv4 upstream gateway address"
  * None

* "Enter the new LAN IPv6 address"
  * No

* "Do you want to enable the DHCP server on LAN?"
  * No

* "Do you want to revert to http as the web configurator protocol?"
  * No

# fw01 Gui Configuration

| Username | Password | --- |
| --- | --- | --- |
| default credentials | admin | pfsense |
| Updated credentials | admin | Ch@mpl@1n!25 |

1. On your wks open up Chrome
2. Type in the IP address of your firewall: 10.0.5.2
3. Click Advanced and then Proceed to 10.0.5.2
4. This will bring you to the pfsense website
5. pfsense username: admin
6. pfsense password: pfsense
7. Click next until you see the following screen:

***
<img width="690" height="549" alt="image" src="https://github.com/user-attachments/assets/bdf2313f-cb45-42c4-a355-abe95c74411c" />

***
<img width="555" height="407" alt="image" src="https://github.com/user-attachments/assets/c64c2ea3-2ccf-4958-a158-685316b940e0" />

***

## Wizard Config 🧙‍♂️ 
* Page 2: 
  * Hostname: fw01-forbidden
  * Domain: forbidden.local
  * Primary DNS Server: 8.8.8.8
  * Ensure Override DNS is checked
  * Click Next

* Page 3: 
  * No changes to the Time Server Information, click Next

* Page 4: 
  * At the bottom of the Configure WAN interface page, uncheck Block private networks from entering via WAN and click Next

***
<img width="953" height="156" alt="image" src="https://github.com/user-attachments/assets/61ce8028-2fb7-4f68-9234-08831afb5f39" />

***

* Page 5: 
  * If the LAN interface page looks like this, then you are all good and click **Next**

***
<img width="611" height="357" alt="image" src="https://github.com/user-attachments/assets/27f45667-fddf-42d1-89bd-248a08a50c18" />

***

* Page 6: 
  * Change admin password to default credentials located at the top of the page

***
<img width="637" height="341" alt="image" src="https://github.com/user-attachments/assets/611caa3e-fad7-4174-9790-6dd1d91468af" />

***
<img width="944" height="503" alt="image" src="https://github.com/user-attachments/assets/aff93ffd-8ea8-4785-a8fa-66adfae277da" />

***