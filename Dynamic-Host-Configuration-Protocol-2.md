| User | Password | IP | Domain | Hostname|
| --- | --- | --- | --- | --- |
| joe | redacted | 172.16.1.11/24 | forbidden.local | dhcp02-forbid |
| deployer | redacted | 172.16.1.10/24 | forbidden.local | dhcp02-forbid |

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
  - `sudo hostnamectl set-hostname dhcp02-forbid`
2. Navigate to the hostname config file (`/etc/hostname`) and change ubuntu to **dhcp02-forbid**

***
<img width="192" height="83" alt="image" src="https://github.com/user-attachments/assets/b16796f4-484b-4f30-abf8-e43fc56cecee" />

***
3. Repeat this process in the `/etc/hosts` file:

***
<img width="635" height="215" alt="image" src="https://github.com/user-attachments/assets/41c251ed-b2fa-4384-bf22-83e70af54cac" />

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

***
<img width="858" height="451" alt="image" src="https://github.com/user-attachments/assets/ebf6722c-5b04-4f26-a44c-76fc1a8ec66a" />

***
3. Apply the changes via `sudo netplan apply`
4. Check configuration (`ip addr`)

***
<img width="1087" height="322" alt="image" src="https://github.com/user-attachments/assets/58869744-5f08-42db-af3e-1096da910e13" />

***
# Realm Join
1. On mgmt01, navigate to Server Manager > Tools > DNS and create Forward/Reverse lookup records for DHCP02. This allows DNS resolution for DHCP02.

***
<img width="517" height="285" alt="image" src="https://github.com/user-attachments/assets/9b6accb9-fe00-40c9-a40e-e413ff296f8d" />

***
2. To join DHCP02 to the realm, run the following commands:
* `sudo apt-get update`
* `sudo apt install realmd samba samba-common oddjob oddjob-mkhomedir sssd sssd-tools adcli`
* `sudo realm discover forbidden.local`
* `sudo realm join forbidden.local`
* `realm list`

***
<img width="407" height="348" alt="image" src="https://github.com/user-attachments/assets/158c61a9-0b62-4392-aea7-3e2f9c4aed8a" />

***
# Install DHCP Server
1. On dhcp02, update and install `isc-dhcp-server`:

```
sudo apt update
sudo apt install isc-dhcp-server
```

***
<img width="554" height="225" alt="image" src="https://github.com/user-attachments/assets/92d07c11-e48f-4513-b595-5c8ddf074fe1" />

***
2. Configure the network interface from `/etc/default/isc-dhcp-server`

***
<img width="625" height="314" alt="image" src="https://github.com/user-attachments/assets/a57d87fe-7b60-48b7-8c0e-62b898ad8dd6" />

***
3. Configure the DHCP server from `/etc/dhcp/dhcpd.conf`

***
<img width="485" height="397" alt="image" src="https://github.com/user-attachments/assets/ee1189ed-d31c-4609-9e7d-1f2d693198ce" />

***
4. Restart and test

```
sudo systemctl restart isc-dhcp-server
sudo systemctl status isc-dhcp-server
```

***
<img width="941" height="384" alt="image" src="https://github.com/user-attachments/assets/7765041e-fdb4-4c1e-af31-0229889f2b40" />

***