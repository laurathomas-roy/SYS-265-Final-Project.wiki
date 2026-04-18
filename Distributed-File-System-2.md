| User | Password | IP | Domain | Hostname|
| --- | --- | --- | --- | --- |
| --- | redacted | 172.16.1.4 | forbidden.local | dfs02-forbid |

***
# Configuring dfs02:
* Password change upon starting up VM

***
<img width="778" height="227" alt="image" src="https://github.com/user-attachments/assets/f7e38a09-bdb6-4b75-85bf-605a54106df0" />

***
## Network Config
1. S-Config setup should be automatically pulled up after startup showing the following screen
2. Select ****8**** to configure network settings, then ****1**** to configure the IP address
3. In the Network Adapter settings, we will first select 1 to configure the network adapter address
  * Select ****S**** for Static IP address
  * IP: 172.16.1.4
  * Subnet: 255.255.255.0
  * Default Gateway: 172.16.1.2

4. Press enter to continue...
5. Go back to the network adapter settings and select 2 to set the preferred DNS 
  * Preferred DNS: 172.16.1.12
  * Secondary DNS: 172.16.1.13

***
<img width="1087" height="687" alt="image" src="https://github.com/user-attachments/assets/228ecdd9-84df-4aa7-9c87-3d77fe25a0fc" />

***
<img width="419" height="142" alt="image" src="https://github.com/user-attachments/assets/1b4cdda1-154c-45d5-9d04-37c48e335b87" />

***
<img width="463" height="380" alt="image" src="https://github.com/user-attachments/assets/f41654e5-b1f1-4dfc-b892-b73c6bfdcbe7" />

***
<img width="436" height="291" alt="image" src="https://github.com/user-attachments/assets/548caf28-19f4-4d92-841f-b3faef3f8112" />

***
## Set Hostname
1. On the main config page select 2 to set a hostname
2. Enter new hostname: dfs02-forbid
3. Type y to allow the machine to restart
***
<img width="713" height="151" alt="image" src="https://github.com/user-attachments/assets/f12de7e8-192f-4cb6-ab83-9be62ddf7b8f" />

***
# Joining the domain: 
1 On the main config page, select 1
2. Choose D to join a domain and type forbidden.local
3. Enter admin credentials
  * forbidden\administrator

***
<img width="658" height="236" alt="image" src="https://github.com/user-attachments/assets/ee7466ba-9508-421b-abe2-349f3ec2855e" />

<img width="650" height="134" alt="image" src="https://github.com/user-attachments/assets/33be0789-3c83-422d-af30-fc9452300cb0" />

***
