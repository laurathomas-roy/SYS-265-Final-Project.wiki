[sophias ansible lab documentation](https://github.com/sophialevasseur/SYS-265/wiki/Automation-with-Ansible-%7C-Environment-Setup)
***
| User | Password | Hostname | IP |
| --- | --- | --- | --- |
| joe.eastman-loc | redacted | mgmt02-forbidden | 172.16.1.16/24 |

# Snapshot
1. We will begin by taking an initial snap of the Management 2 VM in our Proxmox environment.
2. Select your mgmt02 VM, and navigate to the Snapshot tab in the sidebar.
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
  - `sudo hostnamectl set-hostname mgmt02-forbid`
2. Navigate to the hostname config file (`/etc/hostname`) and change ubuntu to **mgmt02-forbid**

***

<img width="143" height="76" alt="image" src="https://github.com/user-attachments/assets/70de0207-c6dc-43fa-abb9-e61a13714f4b" />

***

3. Repeat this process in the `/etc/hosts` file:

***

<img width="469" height="157" alt="image" src="https://github.com/user-attachments/assets/f64d5edb-30dd-4f95-bf40-e4de2eb1ddd0" />

***

# Disable Root Login
1. Navigate to `/etc/ssh/sshd_config`
2. Find "PermitRootLogin", change it no and uncomment:

***

<img width="249" height="159" alt="image" src="https://github.com/user-attachments/assets/aeea5d51-5ddd-4f0e-ae63-f8d68ab18021" />

***

3. Save, reset, and restart the service:
  - `service ssh restart`
  - `service ssh start`

***

# Network Configuration
1. Navigate to `/etc/netplan/50-cloud-init.yaml`
2. Edit the file accordingly (save/close via `:wq`):

<img width="627" height="327" alt="image" src="https://github.com/user-attachments/assets/7a0952dc-a8e9-420e-adec-d7ffba768945" />



***
# WAITING FOR DC TO BE CONFIGURED FIRST!
-------------PIC--------------

***

3. Apply the changes via `sudo netplan apply`
4. Check configuration (`ip addr`)

***
--------------PIC--------------
***


# Next steps: add to DNS, realm join