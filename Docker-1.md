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
  - `sudo hostnamectl set-hostname util01-forbid`
2. Navigate to the hostname config file (`/etc/hostname`) and change ubuntu to **util01-forbid**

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
Commands used in order:
* `curl -fsSL https://get.docker.com | sudo sh`
* `mkdir -p ~/homepage/config && cd ~/homepage`
* `newgrp docker`
* `sudo usermod -aG docker joe`
* `sudo vi docker-compose.yml`

* `docker compose up -d`



<img width="378" height="21" alt="{02420F6A-D9F5-4866-9144-2762AE845318}" src="https://github.com/user-attachments/assets/b6aa0ae5-3727-499a-8f3b-dac46b2cefd6" />
<img width="542" height="68" alt="{0F3B42F2-731D-4D0E-AD66-02211BCB5085}" src="https://github.com/user-attachments/assets/f9b7ca7e-1894-4844-a32e-4648c7d86ba3" />
<img width="1283" height="85" alt="{7D2899EC-FB15-4636-9F94-B1FA7E35D786}" src="https://github.com/user-attachments/assets/087ce9dc-dc26-49ed-9cdf-22503149154f" />
<img width="1024" height="267" alt="{020E3197-CD0C-4238-A745-7DCA3B336E0D}" src="https://github.com/user-attachments/assets/6e5f8a78-a821-446e-8319-217e313e982c" />
