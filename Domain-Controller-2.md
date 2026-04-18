| User | Password | IP | Domain | Hostname|
| --- | --- | --- | --- | --- |
| forbidden\administrator | redacted | 172.16.1.13/24 | forbidden.local | dc02-forbid |

# Configuring dc02
* Password change upon starting up VM

***
<img width="778" height="227" alt="image" src="https://github.com/user-attachments/assets/f7e38a09-bdb6-4b75-85bf-605a54106df0" />

***
# Change SID
Because the VMs were created using a duplicate template, the SIDs are the same. We need to change this to join to the domain.

1. Run `C:\Windows\system32\Sysprep\sysprep.exe` (ignore all my failed attempts)

<img width="734" height="317" alt="image" src="https://github.com/user-attachments/assets/9e4a57b6-8ab6-4d75-81f6-081b0e03a3e5" />

2. Wait for reboot. Check if steps to domain-join can be completed.

# Network Config
1. S-Config setup should be automatically pulled up after startup showing the following screen
2. Select ****8**** to configure network settings, then ****1**** to configure the IP address
3. In the Network Adapter settings, we will first select 1 to configure the network adapter address
  * Select ****S**** for Static IP address
  * IP: 172.16.1.13
  * Subnet: 255.255.255.0
  * Default Gateway: 172.16.1.2
4. Press enter to continue...
5. Go back to the network adapter settings and select 2 to set the preferred DNS 
  * Preferred DNS: 172.16.1.12 
  * (Note how DNS is now changed to dc01)

# Set Hostname
1. On the main config page select 2 to set a hostname
2. Enter new hostname: dc02-forbidden
3. Type y to allow the machine to restart

***
# Joining the domain: 
1 On the main config page, select 1
2. Choose D to join a domain and type forbidden.local
3. Enter admin credentials
  * forbidden\administrator

***
<img width="450" height="182" alt="image" src="https://github.com/user-attachments/assets/e2067fee-a067-4642-acf9-cce8f31c8de6" />

***