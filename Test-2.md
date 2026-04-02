### Description of Requirement 2: 
> DHCP1 and DHCP2 should provide DHCP services to your LAN. They should also be redundant. Turn off DHCP1 or 2 and ipconfig/release and /renew from W1.

### Devices Used/Referenced: 
* ...

# Test 2.1: 
### This test will verify the DHCP lease from redundant setup with dhcp01 offline.
1. Shut down dhcp01
2. On w01 navigate to command prompt (cmd) and run the following commands: 
  * `ipconfig /release`
  * `ipconfig /renew`
  * `ipconfig /all`

* A successful test will show... 
  * w01 will receive a valid IP address, subnet mask, gateway address, and DNS information while dhcp01 is offline. 

# Test 2.2: 
### This test will verify the DHCP lease from redundant setup with dhcp02 offline.
1. 1. Shut down dhcp02
2. On w01 navigate to command prompt (cmd) and run the following commands: 
  * `ipconfig /release`
  * `ipconfig /renew`
  * `ipconfig /all`

* A successful test will show... 
  * w01 will receive a valid IP address, subnet mask, gateway address, and DNS information while dhcp02 is offline. 

# Test 2.3: 
### This test will show that 









