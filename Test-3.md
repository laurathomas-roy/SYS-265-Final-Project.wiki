# Test Details: 

### Description of Requirement 3: 
> MGMT2 will be an Ansible controller system that can control your entire domain, with the exception of Windows workstations and the firewall. You should be able to run interactive commands against all these systems.

### Devices Used/Referenced: 
* Management 2
  * [mgmt02-forbidden](https://github.com/laurathomas-roy/SYS-265-Final-Project/wiki/Management-2)
 

# Test 3.1: 
### This test will verify Ansible connectivity to other hosts on our domain.
1. On mgmt02, ping the Linux and Windows hosts.
    * `ping 172.16.1.12`
    * `ping 172.16.1.13`
    * `ping 172.16.1.10`
    * `ping 172.16.1.11`
    * `ping 172.16.1.14`
    * `ping 172.16.1.15`

* A successful test will prove...
  * Connectivity between Ansible and the other hosts on the system, meaning we can continue on to the next tests to run

# Test 3.2: 
### This test will show interactive commands run via mgmt02 running on other Linux systems on the network. 
1. On mgmt02, run the following interactive commands:
  * `ansible all -a "hostname" -i inventory.txt`
  * `ansible all -a "whoami" -i inventory.txt`
  * `ansible windows -m setup -i inventory.txt -u joe-deployer@forbidden.local --ask-pass`
