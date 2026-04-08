| User | Password | IP | Domain | Hostname|
| --- | --- | --- | --- | --- |
| joe | redacted | 172.16.1.15/24 | forbidden.local | util01-forbid |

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
# User Creation
1. Add a user named joe
  - `sudo adduser joe`
2. Add joe to the sudo group
  - `sudo usermod -aG sudo joe`

***
<img width="762" height="474" alt="image" src="https://github.com/user-attachments/assets/ca44f467-ca4e-4bed-ab4b-91a76e3576c7" />

***

# Changing Hostname
1. Run hostnamectl command
  - `sudo hostnamectl set-hostname util01-forbid`
2. Navigate to the hostname config file (`/etc/hostname`) and change ubuntu to **util01-forbid**

***
<img width="170" height="65" alt="image" src="https://github.com/user-attachments/assets/8faf6969-53c7-436c-8fb9-c23b47f31dca" />

***
3. Repeat this process in the `/etc/hosts` file:

***
<img width="640" height="203" alt="image" src="https://github.com/user-attachments/assets/fd48a5d6-a62c-4b1b-a705-b5c013ca26df" />

***
# Disable Root Login
1. Navigate to `/etc/ssh/sshd_config`
2. Find "PermitRootLogin", change it no and uncomment:

***
<img width="303" height="200" alt="image" src="https://github.com/user-attachments/assets/632a4955-86c5-4ccd-9983-b4b1af65afeb" />

***
3. Save, reset, and restart the service:
  - `service ssh restart`
  - `service ssh start`

***
# Network Configuration
1. Navigate to `/etc/netplan/50-cloud-init.yaml`
2. Edit the file accordingly (save/close via `:wq`):

***
<img width="850" height="442" alt="image" src="https://github.com/user-attachments/assets/944b4f09-76ef-448d-a36c-8785c21f2a38" />

***

3. Apply the changes via `sudo netplan apply`
4. Check configuration (`ip addr`)

***
<img width="1086" height="323" alt="image" src="https://github.com/user-attachments/assets/cc9aa4ca-f250-4571-833c-76628b339e3c" />

***
# Realm Join
1. On mgmt01, navigate to Server Manager > Tools > DNS and create Forward/Reverse lookup records for DHCP01. This allows DNS resolution for DHCP01.

***
<img width="394" height="216" alt="image" src="https://github.com/user-attachments/assets/87b8fb70-ac5d-4739-9c0c-780b021c5da0" />

***
2. To join DHCP01 to the realm, run the following commands:
* `sudo apt-get update`
* `sudo apt install realmd samba samba-common oddjob oddjob-mkhomedir sssd sssd-tools adcli`
* `sudo realm discover forbidden.local`
* `sudo realm join forbidden.local`
* `realm list`

***
<img width="414" height="366" alt="image" src="https://github.com/user-attachments/assets/43576fc6-219c-4c4d-86ed-68b94f4a56c7" />

***