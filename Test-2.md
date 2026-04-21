### Description of Requirement 2: 
> DHCP1 and DHCP2 should provide DHCP services to your LAN. They should also be redundant. Turn off DHCP1 or 2 and ipconfig/release and /renew from W1.

### Devices Used/Referenced: 
* Dynamic Host Configuration Protocol 1
  * [dhcp01-forbid](https://github.com/laurathomas-roy/SYS-265-Final-Project/wiki/Dynamic-Host-Configuration-Protocol-1)
* Dynamic Host Configuration Protocol 2 
  * [dhcp02-forbid](https://github.com/laurathomas-roy/SYS-265-Final-Project/wiki/Dynamic-Host-Configuration-Protocol-2)
* Workstation 1
  * [w01-forbid](https://github.com/laurathomas-roy/SYS-265-Final-Project/wiki/Workstation-1)
* Domain Controller 1
  * [dc01-forbid](https://github.com/laurathomas-roy/SYS-265-Final-Project/wiki/Domain-Controller-1)
* Domain Controller 2
  * [dc02-forbid](https://github.com/laurathomas-roy/SYS-265-Final-Project/wiki/Domain-Controller-2)

# Test 2.1: 
## This test will verify the DHCP lease from redundant setup with dhcp01-forbid offline:
1. Shut down dhcp01-forbid.
  * `shutdown -h now`
2. On w01-forbid navigate to command prompt and run the following commands: 
    * `ipconfig /release`
    * `ipconfig /renew`
    * `ipconfig /all`

### A successful test will show... 
   * w01-forbid will receive a valid IP address, subnet mask, gateway address, and DNS information while dhcp01-forbid is offline. 

***
<img width="823" height="611" alt="image" src="https://github.com/user-attachments/assets/5c50ef19-31db-4221-97f2-98fb7a2c7ab6" />

<img width="987" height="724" alt="image" src="https://github.com/user-attachments/assets/a22d7606-9536-4b86-9bea-18e40f7b1fb6" />

***

# Test 2.2: 
## This test will verify the DHCP lease from redundant setup with dhcp02-forbid offline:
1. Shut down dhcp02-forbid.
  * `shutdown -h now`
2. On w01 navigate to command prompt and run the following commands: 
    * `ipconfig /release`
    * `ipconfig /renew`
    * `ipconfig /all`

### A successful test will show... 
  * w01-forbid will receive a valid IP address, subnet mask, gateway address, and DNS information while dhcp02-forbid is offline. 

***
<img width="818" height="597" alt="image" src="https://github.com/user-attachments/assets/fce71062-9097-4479-91a8-8ce6cb69f022" />

<img width="989" height="726" alt="image" src="https://github.com/user-attachments/assets/75d87858-7f46-4017-ace4-60e3295603b3" />

***

# Test 2.3: 
## This test will show that connectivity between w01-forbid and the default gateway (fw01-forbid) remains after the renewal:
1. After performing the renewal for tests 2.1 & 2.2 on w01-forbid, ping the default gateway.
2. Ping both dc01-forbid and dc02-forbid by its hostname.

### A successful test will show...
  * w01-forbid has a working network connectivity and can resolve hostnames within the forbid domain. 

***
<img width="883" height="260" alt="image" src="https://github.com/user-attachments/assets/8906008a-9ebd-45a1-8ec6-65ab4f66e55b" />

<img width="886" height="259" alt="image" src="https://github.com/user-attachments/assets/7deadbf3-2606-41f8-8d9f-8d3b99051291" />

***