### Description of Requirement 2: 
> DHCP1 and DHCP2 should provide DHCP services to your LAN. They should also be redundant. Turn off DHCP1 or 2 and ipconfig/release and /renew from W1.

### Devices Used/Referenced: 
* Dynamic Host Configuration Protocol 1
  * [dhcp01-forbidden](https://github.com/laurathomas-roy/SYS-265-Final-Project/wiki/Dynamic-Host-Configuration-Protocol-1)
* Dynamic Host Configuration Protocol 2 
  * [dhcp02-forbidden](https://github.com/laurathomas-roy/SYS-265-Final-Project/wiki/Dynamic-Host-Configuration-Protocol-2)
* Workstation 1
  * [w01-forbidden](https://github.com/laurathomas-roy/SYS-265-Final-Project/wiki/Workstation-1)
* Domain Controller 1
  * [dc01-forbid](https://github.com/laurathomas-roy/SYS-265-Final-Project/wiki/Domain-Controller-1)
* Domain Controller 2
  * [dc02-forbid](https://github.com/laurathomas-roy/SYS-265-Final-Project/wiki/Domain-Controller-2)

# Test 2.1: 
### This test will verify the DHCP lease from redundant setup with dhcp01 offline.
1. Shut down dhcp01
  * `shutdown -h now`
2. On w01 navigate to command prompt (cmd) and run the following commands: 
    * `ipconfig /release`
    * `ipconfig /renew`
    * `ipconfig /all`

* A successful test will show... 
  * w01 will receive a valid IP address, subnet mask, gateway address, and DNS information while dhcp01 is offline. 

# Test 2.2: 
### This test will verify the DHCP lease from redundant setup with dhcp02 offline.
1. Shut down dhcp02
  * `shutdown -h now`
2. On w01 navigate to command prompt (cmd) and run the following commands: 
    * `ipconfig /release`
    * `ipconfig /renew`
    * `ipconfig /all`

* A successful test will show... 
  * w01 will receive a valid IP address, subnet mask, gateway address, and DNS information while dhcp02 is offline. 

# Test 2.3: 
### This test will show that connectivity between w01 and the default gateway (fw01) remains after the renewal.
1. After performing the renewal for tests 2.1 & 2.2 on w01, ping the default gateway
2. Ping both dc01 and dc02 by its hostname

* A successful test will show...
  * w01 has a working network connectivity and can resolve hostnames within the forbidden domain. 
