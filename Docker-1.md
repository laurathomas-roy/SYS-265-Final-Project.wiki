| User | Password | IP | Domain | Hostname|
| --- | --- | --- | --- | --- |
| --- | redacted | 172.16.1.5/24 | forbidden.local | docker01-forbid |

# Snapshot
1. We will begin by taking an initial snap of the Docker VM in our Proxmox environment.
2. Select your docker01 VM, and navigate to the Snapshot tab in the sidebar.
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
  - `sudo hostnamectl set-hostname docker-forbid`
2. Navigate to the hostname config file (`/etc/hostname`) and change ubuntu to **docker-forbid**

***
<img width="187" height="52" alt="image" src="https://github.com/user-attachments/assets/60459561-d034-47a7-afea-3975fdc15f15" />

***
3. Repeat this process in the `/etc/hosts` file:

***
<img width="629" height="226" alt="image" src="https://github.com/user-attachments/assets/c3b6bba1-8e2f-4a68-ad76-4faf0b983bd1" />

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
<img width="846" height="439" alt="image" src="https://github.com/user-attachments/assets/30c87509-7a4c-4a21-ab2a-2c4419af4e03" />

***

3. Apply the changes via `sudo netplan apply`
4. Check configuration (`ip addr`)

***
<img width="1086" height="323" alt="image" src="https://github.com/user-attachments/assets/cc9aa4ca-f250-4571-833c-76628b339e3c" />

***
# Realm Join
1. On mgmt01, navigate to Server Manager > Tools > DNS and create Forward/Reverse lookup records for docker01. This allows DNS resolution for docker01.

***
<img width="458" height="336" alt="image" src="https://github.com/user-attachments/assets/050e77ff-602b-463c-b796-27ba949fe2e4" />

***
2. To join docker01 to the realm, run the following commands:
* `sudo apt-get update`
* `sudo apt install realmd samba samba-common oddjob oddjob-mkhomedir sssd sssd-tools adcli`
* `sudo realm discover forbidden.local`
* `sudo realm join forbidden.local`
* `realm list`

***
<img width="411" height="349" alt="image" src="https://github.com/user-attachments/assets/e94f2c25-b944-488a-9e67-90ef69adf25b" />

***
# Docker Installation

Commands used in order:
* `curl -fsSL https://get.docker.com | sudo sh`
* `mkdir -p ~/homepage/config && cd ~/homepage`
* `newgrp docker`
* `sudo usermod -aG docker joe`
* `sudo vi docker-compose.yml`

Enter the following configurations:

<img width="438" height="196" alt="{77529D35-1D77-43C0-A253-BE98B0A8AE74}" src="https://github.com/user-attachments/assets/c7e9f60a-15b2-416a-bb8e-e687bac4b4af" />

* `docker compose up -d`

Go to a web browser and enter the following URL:

* `http://172.16.1.5:3000`

<img width="1026" height="705" alt="{27DB9B03-50F0-4398-932E-A5DF834B507A}" src="https://github.com/user-attachments/assets/2ede2043-a456-4721-946f-0214d52aa5c6" />
