| User | Password | IP | Domain | Hostname|
| --- | --- | --- | --- | --- |
| --- | redacted | 172.16.1.3 | forbidden.local | dfs01-forbid |

***
# Configuring dfs01:
* Password change upon starting up VM

***
<img width="778" height="227" alt="image" src="https://github.com/user-attachments/assets/f7e38a09-bdb6-4b75-85bf-605a54106df0" />

***
## Network Config
1. S-Config setup should be automatically pulled up after startup showing the following screen
2. Select ****8**** to configure network settings, then ****1**** to configure the IP address
3. In the Network Adapter settings, we will first select 1 to configure the network adapter address
  * Select ****S**** for Static IP address
  * IP: 172.16.1.3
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
<img width="892" height="525" alt="image" src="https://github.com/user-attachments/assets/4cafa73f-2f4e-4aa9-9435-5539598ecbd2" />

***
<img width="880" height="443" alt="image" src="https://github.com/user-attachments/assets/2598b842-06fb-4513-b4c8-dcd22271b0cc" />

***
## Set Hostname
1. On the main config page select 2 to set a hostname
2. Enter new hostname: dfs01-forbid
3. Type y to allow the machine to restart
***
<img width="714" height="148" alt="image" src="https://github.com/user-attachments/assets/674a5130-dfc5-41fb-a00d-579e4530eaf2" />

***
# Joining the domain: 
1 On the main config page, select 1
2. Choose D to join a domain and type forbidden.local
3. Enter admin credentials
  * forbidden\administrator

***
<img width="650" height="134" alt="image" src="https://github.com/user-attachments/assets/d0069286-367b-4ec0-b70d-34d68eb2b703" />

***



