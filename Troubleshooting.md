# From dc02 joining the domain:
***
<img width="774" height="311" alt="image" src="https://github.com/user-attachments/assets/067a8b75-a79a-41cc-a8f2-706d4d8ce91b" />

***

### Steps to solution: 
1. Navigate to PowerShell cmd with option 15
2. cd to C:\Windows\System32\Sysprep
3. Run the command
  * .\sysprep.exe
4. Select the following options...
  * out of box
  * generalize
  * restart
  * ok

success: 

***
<img width="1062" height="473" alt="image" src="https://github.com/user-attachments/assets/09e53ea6-9dcb-46c1-bb5e-c597e164d406" />

***

# Adding dc02 to server manager on mgmt01

***
<img width="664" height="555" alt="image" src="https://github.com/user-attachments/assets/13332575-ab83-4c79-b734-7f9b313d3e22" />

***
1. Navigate to PowerShell cmd with option 15
2. `Enable-NetFirewallRule -DisplayGroup "Remote Event Log Management"`
3. `Enable-NetFirewallRule -DisplayGroup "Windows Management Instrumentation (WMI)"`
4. `Enable-NetFirewallRule -DisplayGroup "Remote Service Management"`
5. Enable-PSRemoting -Force
6. Start-Service Winmgmt
7. Start-Service RpcSs
8. Start-Service EventLog

***
1. On DC02:
  * `netsh advfirewall firewall set rule group="Windows Management Instrumentation (WMI)" new enable=yes`
  * `netsh advfirewall firewall set rule group="remote event log management" new enable=yes`
2. On mgmt01 via powershell:
  * Set-NetFirewallRule -DisplayGroup 'Windows Management Instrumentation (WMI)' -Enabled true -PassThru
  * Set-NetFirewallRule -DisplayGroup 'Remote Event Log Management' -Enabled true -PassThru

*** 

https://www.cryer.co.uk/brian/windows/hyper-v-server/help_computer_cannot_be_managed.htm

