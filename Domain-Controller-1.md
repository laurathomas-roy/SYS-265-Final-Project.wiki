| User | Password | IP | Domain | Hostname|
| --- | --- | --- | --- | --- |
| forbidden\administrator | redacted | 172.16.1.12/24| forbidden.local | dc01-forbid |

***

# Configuring dc01:
* Password change upon starting up VM

***
<img width="778" height="227" alt="image" src="https://github.com/user-attachments/assets/f7e38a09-bdb6-4b75-85bf-605a54106df0" />

***

## Network Config
1. S-Config setup should be automatically pulled up after startup showing the following screen
2. Select ****8**** to configure network settings, then ****1**** to configure the IP address
3. In the Network Adapter settings, we will first select 1 to configure the network adapter address
  * Select ****S**** for Static IP address
  * IP: 172.16.1.12
  * Subnet: 255.255.255.0
  * Default Gateway: 172.16.1.2

4. Press enter to continue...
5. Go back to the network adapter settings and select 2 to set the preferred DNS 
  * Preferred DNS: 172.16.1.2



***
<img width="1087" height="687" alt="image" src="https://github.com/user-attachments/assets/228ecdd9-84df-4aa7-9c87-3d77fe25a0fc" />

***
<img width="419" height="142" alt="image" src="https://github.com/user-attachments/assets/1b4cdda1-154c-45d5-9d04-37c48e335b87" />

***
<img width="389" height="301" alt="image" src="https://github.com/user-attachments/assets/07cf8aae-96c2-48d3-852f-d6823c9f433e" />

***
<img width="734" height="507" alt="image" src="https://github.com/user-attachments/assets/f9de937d-8ff5-4244-b1ce-263b325e1aaf" />

***

## Set Hostname
1. On the main config page select 2 to set a hostname
2. Enter new hostname: dc01-forbid
3. Type y to allow the machine to restart

***
<img width="682" height="206" alt="image" src="https://github.com/user-attachments/assets/c9de801e-f4fd-4bfa-a7dd-acce09da5f40" />

***
<img width="908" height="133" alt="image" src="https://github.com/user-attachments/assets/8083be2e-37ba-4b61-9cf2-bf080b9507f0" />

***
<img width="407" height="112" alt="image" src="https://github.com/user-attachments/assets/597e2974-d289-4605-94fe-d99c716815e8" />

***

## Creating forbidden.local Domain
1. Select 15 to enter the PowerShell cmd
2. Enter the following command: 
  * `Install-WindowsFeature AD-Domain-Services -IncludeManagementTools`
  * `Install-ADDSForest -DomainName forbidden.local`

***
<img width="651" height="233" alt="image" src="https://github.com/user-attachments/assets/3075029d-e42e-4178-be1c-5427f96e6910" />

***
<img width="1025" height="301" alt="image" src="https://github.com/user-attachments/assets/870a4134-6692-4086-bbe9-862b04ebbc87" />

***
<img width="439" height="127" alt="image" src="https://github.com/user-attachments/assets/2f4324fa-85e9-42fe-bcea-d45b743ede9a" />

***
Ill fix this later I just want to cry rn

* Run the following commands to add and start up openssh
  * `Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0`
  * `Start-Service sshd`
  * `Set-Service -Name sshd -StartupType 'Automatic'`
  * `Set-ItemProperty "HKLM:\Software\Microsoft\Powershell\1\ShellIds" -Name ConsolePrompting -Value $true`
  * `New-ItemProperty -Path HKLM:\SOFTWARE\OpenSSH -Name DefaultShell -Value C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe" -PropertyType String -Force`

***
<img width="711" height="213" alt="image" src="https://github.com/user-attachments/assets/e040dc24-224b-4ff4-883f-626338b1d118" />

<img width="960" height="202" alt="image" src="https://github.com/user-attachments/assets/c03688e4-db20-4629-9784-0bb374855e32" />
