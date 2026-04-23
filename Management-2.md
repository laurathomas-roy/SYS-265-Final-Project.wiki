| User | Password | Hostname | IP |
| --- | --- | --- | --- |
| joe | redacted | mgmt02-forbid | 172.16.1.16/24 |
| deployer | redacted | mgmt02-forbid | 172.16.1.16/24 |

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
<img width="840" height="361" alt="image" src="https://github.com/user-attachments/assets/59b0911c-9fc3-4459-a703-c19de63e7cd3" />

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
<img width="311" height="289" alt="image" src="https://github.com/user-attachments/assets/4bd53206-4d22-4410-a9b7-7f8c60e4d499" />

***

3. Apply the changes via `sudo netplan apply`
4. Check configuration (`ip addr`)

***
<img width="526" height="208" alt="image" src="https://github.com/user-attachments/assets/83857566-af34-4367-8346-13a1f26441bd" />

***

# Domain Join:
1. On mgmt01 go to Server Manager > Tools > DNS then create a forward and reverse PTR for mgmt02 so the DNS name can be resolved.

***
<img width="273" height="247" alt="image" src="https://github.com/user-attachments/assets/d77e0c23-0dc2-4be3-a5e9-3665d97fb1b9" />

***
2. To join mgmt02 to the realm, run the following commands: 
  * `sudo apt-get update`
  * `sudo apt install realmd samba samba-common oddjob oddjob-mkhomedir sssd sssd-tools adcli`
  * `sudo realm discover forbidden.local`
  * `sudo realm join forbidden.local`
  * `realm list`

***
<img width="416" height="365" alt="image" src="https://github.com/user-attachments/assets/cd05ffdb-1d39-4454-a048-557c8f373138" />

***
# Creating an Ansible Playbook
The first two Ansible Playbook tasks are to install apt and snap packages:

<img width="479" height="461" alt="image" src="https://github.com/user-attachments/assets/ce43c91c-f5d9-4368-9be6-a30dcb771d79" />

***
Next, the configuration for adding a domain user on Windows devices:

<img width="551" height="610" alt="image" src="https://github.com/user-attachments/assets/37b0cba6-1fca-4971-93ee-c1f7637e57f7" />

***
Making a new local user on Linux followed a few extra steps.

1. Install `whois`, so the `mkpasswd` command can be utilized.

<img width="550" height="96" alt="image" src="https://github.com/user-attachments/assets/4c60102f-6d8d-4bdd-8e0f-5c8b0a584d36" />

***
2. Use `mkpasswd` to create a new password (the one to be used for the Linux local user) with SHA-512 specified.

<img width="699" height="69" alt="image" src="https://github.com/user-attachments/assets/8e99e683-f31e-482f-b96b-b0e6532b2912" />

***
3. Place the hashed password into the configuration file (and write the configuration file as such) so /etc/passwd can register the password correctly.

<img width="520" height="271" alt="image" src="https://github.com/user-attachments/assets/beab9315-a475-4296-a4bb-678d8a00ed90" />



