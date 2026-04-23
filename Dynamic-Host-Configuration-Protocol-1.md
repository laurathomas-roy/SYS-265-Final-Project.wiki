| User | Password | IP | Domain | Hostname|
| --- | --- | --- | --- | --- |
| joe | redacted | 172.16.1.10/24 | forbidden.local | dhcp01-forbid |
| deployer | redacted | 172.16.1.10/24 | forbidden.local | dhcp01-forbid |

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
  - `sudo hostnamectl set-hostname dhcp01-forbid`
2. Navigate to the hostname config file (`/etc/hostname`) and change ubuntu to **dhcp01-forbid**

***

<img width="157" height="58" alt="image" src="https://github.com/user-attachments/assets/979b4456-15d7-498b-b1e9-67f0d5b2e06b" />

***

3. Repeat this process in the `/etc/hosts` file:

***
<img width="636" height="210" alt="image" src="https://github.com/user-attachments/assets/fc31cd67-6f18-4f06-a523-7f69b7aa4f72" />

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
<img width="853" height="457" alt="image" src="https://github.com/user-attachments/assets/005dc04b-02ef-45f8-9ae0-2204d660b801" />

***

3. Apply the changes via `sudo netplan apply`
4. Check configuration (`ip addr`)

***
<img width="1094" height="342" alt="image" src="https://github.com/user-attachments/assets/41517d1a-f2b0-492c-9508-c4bea785c396" />

***
# Realm Join
1. On mgmt01, navigate to Server Manager > Tools > DNS and create Forward/Reverse lookup records for DHCP01. This allows DNS resolution for DHCP01.

***
<img width="525" height="289" alt="image" src="https://github.com/user-attachments/assets/8536b5c6-6b9f-41c6-b72d-908207e7f64a" />

***
2. To join DHCP01 to the realm, run the following commands:
* `sudo apt-get update`
* `sudo apt install realmd samba samba-common oddjob oddjob-mkhomedir sssd sssd-tools adcli`
* `sudo realm discover forbidden.local`
* `sudo realm join forbidden.local`
* `realm list`

***
<img width="416" height="349" alt="image" src="https://github.com/user-attachments/assets/53b370f1-fab0-4540-8bf6-969df2ddb4c5" />

***
# Install DHCP Server
1. On dhcp01, update and install `isc-dhcp-server`:

```
sudo apt update
sudo apt install isc-dhcp-server
```

***
<img width="556" height="227" alt="image" src="https://github.com/user-attachments/assets/c4ca87de-c9dc-4557-b236-7ff85fe1d330" />

***
2. Configure the network interface from `/etc/default/isc-dhcp-server`

***
<img width="625" height="314" alt="image" src="https://github.com/user-attachments/assets/a57d87fe-7b60-48b7-8c0e-62b898ad8dd6" />

***
3. Configure the DHCP server from `/etc/dhcp/dhcpd.conf`

***
<img width="493" height="443" alt="image" src="https://github.com/user-attachments/assets/a2371ceb-91ab-4187-8fe9-8ad16935c877" />

***
4. Restart and test

```
sudo systemctl restart isc-dhcp-server
sudo systemctl status isc-dhcp-server
```

***
<img width="935" height="385" alt="image" src="https://github.com/user-attachments/assets/ae85ed55-66af-4bb6-a1f6-3fca97de6393" />

***

https://linuxvox.com/blog/dhcp-server-for-ubuntu/<br>
https://www.baeldung.com/linux/multiple-dhcp-servers-network<br>
https://kb.isc.org/docs/aa-00502