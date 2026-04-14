| User | Password | IP | Domain | Hostname|
| --- | --- | --- | --- | --- |
| joe.eastman-loc | redacted | 172.16.1.14/24 | forbidden.local | mgmt01-forbid |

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

# Computer Hostname
1. Open File Explorer
2. Right-click on This PC
3. Click Properties
4. Click on Change Settings
5. Click Change next to To rename this computer…
6. Rename: mgmt01-forbidden

***
<img width="348" height="97" alt="image" src="https://github.com/user-attachments/assets/b8fb7e2f-f7f4-42e9-9931-bd974d093424" />

***

# Admin Privileges
1. In the Windows search type lusrmgr.msc
2. Right-click on Users and select New User
3. Username: joe.eastman-loc
4. Full Name: joe.eastman-loc
5. Description: New Local Admin Acct
6. Create a password
7. Select Password never expires and then Create
8. Add your user to the local administrator's group.
9. Under Users click on the user you just added
10. Enter the following information:

***
<img width="301" height="306" alt="image" src="https://github.com/user-attachments/assets/a87a2f86-3eed-4d34-bad5-291abe4b5d26" />

***
<img width="605" height="324" alt="image" src="https://github.com/user-attachments/assets/96d091a2-367c-44c1-808c-e22afdca4a4d" />

***
<img width="397" height="277" alt="image" src="https://github.com/user-attachments/assets/45938cb7-11fb-4887-8f07-6c98bc832ca6" />

***
<img width="329" height="293" alt="{A41075A1-FDC4-41B6-943C-25C00C35CC50}" src="https://github.com/user-attachments/assets/9908d014-9801-4696-bbb3-42e805d74e77" />

***


# Network Configuration
1. Network and Sharing Center -> Ethernet0 -> Properties -> Select Internet Protocol Version (TCP/IPv4) and click Properties
2. Select "Use the following IP address"
3. IP Address: 172.16.1.14
4. Subnet Mask: 255.255.255.0
5. Default Gateway: 172.16.1.2
6. Select "Use the following DNS server address"
7. Preferred DNS Server: 172.16.1.2
8. Click Ok to save work

***
<img width="530" height="564" alt="image" src="https://github.com/user-attachments/assets/f42d0356-3866-4772-a255-cbfa45dc3f38" />

***

# Domain Join 
1. Go to network settings and change the preferred DNS to dc01 and dc02
1. Navigate to Control Panel > System & Security > System > Advanced System Settings > Computer name (tab)
2. Click Change to edit the domain name
4. Use admin credentials 
  * forbidden\administrator

***
<img width="305" height="346" alt="image" src="https://github.com/user-attachments/assets/ef133610-25f6-45c5-b4c6-5591e69da7cf" />

***
<img width="477" height="239" alt="image" src="https://github.com/user-attachments/assets/ae3e2b03-d5a2-4ff1-8692-f46705d4459b" />

***
<img width="278" height="137" alt="image" src="https://github.com/user-attachments/assets/59f48a5b-9f3e-4d88-b71f-aacb72d47866" />

***

# Adding dc01 to Server Manager
1. Open up Server Manager and click Add Roles and Features for mgmt01
2. Add the following features and install: 

***
<img width="878" height="838" alt="image" src="https://github.com/user-attachments/assets/8b747275-e165-4c9d-b865-38ad0cc51583" />

***

3. Once the installation is complete, go to All Servers and right-click it, select Add Server, and search dc01-forbid.
4. Select dc01 and click ok

***
<img width="646" height="478" alt="image" src="https://github.com/user-attachments/assets/cbacecb8-d700-4914-bc1b-82dd33221412" />

***
<img width="438" height="314" alt="image" src="https://github.com/user-attachments/assets/1080b2a7-c8fc-4ee9-bf0c-137e5bbb76f3" />

***

## Adding Roles and Features to dc02-forbid
1. In Server Manager, go to Add Roles and Features, and navigate to roles: 
  * Active Directory Domain Services
2. Install
***
<img width="716" height="498" alt="{D3AD608E-F3A6-4ED3-B413-45CDF82B8C98}" src="https://github.com/user-attachments/assets/8e26dba4-51fc-4007-9dbe-78e7c4f3a666" />

***

3. In the post deployment configuration, go to the flag in the upper right hand corner of server manager and click promote this sserver to a domain controller. 
4. follow the screenshots below, then install.

***
<img width="363" height="142" alt="{900A0924-6080-4670-B883-5CCD9B65B701}" src="https://github.com/user-attachments/assets/ece6b4b0-8f4e-4703-8afe-772708a77414" />

***
<img width="681" height="394" alt="{B0E08045-4C10-4FFB-A0C1-43F85DC6B78A}" src="https://github.com/user-attachments/assets/b6880cb5-cddc-476e-bca9-bec8d8e1e38f" />

***
<img width="676" height="336" alt="{A88EFD19-16C4-4FEB-B10A-B9BEEEB23917}" src="https://github.com/user-attachments/assets/bbc0ebaf-7f80-44bf-a33a-483c1c08ab0d" />

***
<img width="675" height="328" alt="{730E0B7E-DFD4-4577-8372-5224238D1CC1}" src="https://github.com/user-attachments/assets/2f021974-14e7-42f6-87d1-099b564fc32d" />

***
<img width="665" height="282" alt="{EEA9A08D-5194-4452-A5BC-A9B078606B89}" src="https://github.com/user-attachments/assets/887cb96b-b3bd-4a7d-a84a-2ef3c25fbae1" />

***
<img width="686" height="502" alt="{D14172D1-E78B-46AD-BAF1-F0DFC366FF00}" src="https://github.com/user-attachments/assets/feb5403b-b22a-46c9-b48a-a70321cabb95" />

***

<img width="395" height="453" alt="image" src="https://github.com/user-attachments/assets/771aa5eb-a36f-4dca-af7c-5dca1c800a50" />

# Adding OpenSSH via PowerShell:
* Run the following commands to add and start up openssh
  * `Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0`
  * `Start-Service sshd`
  * `Set-Service -Name sshd -StartupType 'Automatic'`
  * `Set-ItemProperty "HKLM:\Software\Microsoft\Powershell\1\ShellIds" -Name ConsolePrompting -Value $true`
  * `New-ItemProperty -Path HKLM:\SOFTWARE\OpenSSH -Name DefaultShell -Value C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe" -PropertyType String -Force`

***
<img width="711" height="213" alt="image" src="https://github.com/user-attachments/assets/e040dc24-224b-4ff4-883f-626338b1d118" />

<img width="960" height="202" alt="image" src="https://github.com/user-attachments/assets/c03688e4-db20-4629-9784-0bb374855e32" />

***
