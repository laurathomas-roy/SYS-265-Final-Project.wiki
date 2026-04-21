# Test Details: 

### Description of Requirement 3: 
> MGMT2 will be an Ansible controller system that can control your entire domain, with the exception of Windows workstations and the firewall. You should be able to run interactive commands against all these systems.

### Devices Used/Referenced: 
* Management 2
  * [mgmt02-forbid](https://github.com/laurathomas-roy/SYS-265-Final-Project/wiki/Management-2)
 

# Test 3.1: 
## This test will verify Ansible connectivity to other hosts on our domain:
1. On mgmt02-forbid, ping the Linux and Windows hosts.
    * `ping 172.16.1.12`
    * `ping 172.16.1.13`
    * `ping 172.16.1.10`
    * `ping 172.16.1.11`
    * `ping 172.16.1.14`
    * `ping 172.16.1.15`

### A successful test will prove...
  * Connectivity between Ansible and the other hosts on the system, meaning we can continue on to the next tests to run.

***
<img width="417" height="316" alt="image" src="https://github.com/user-attachments/assets/d994220d-6308-4dfb-b215-46005b37f161" />

***
<img width="436" height="355" alt="image" src="https://github.com/user-attachments/assets/685795ee-540c-4d95-937e-28601827e1c0" />

***

# Test 3.2: 
## This test will show interactive commands run via mgmt02-forbid running on other Linux systems on the network. 
1. On mgmt02-forbid, run the following interactive commands:
  * `ansible ubuntu -a "hostname" -i inventory.txt`
  * `ansible ubuntu -a "whoami" -i inventory.txt`
  * `ansible all -m setup -i inventory.txt -u joe-deployer@forbidden.local --ask-pass`

### A successful test will prove...
  * Interactive commands can be run using mgmt02-forbid on other Linux machines within the forbid domain.

***
<img width="514" height="123" alt="image" src="https://github.com/user-attachments/assets/f6138d5e-9585-4f3d-ab1f-092a152d15d0" />

***
<img width="503" height="112" alt="image" src="https://github.com/user-attachments/assets/89789780-b5a2-4d5b-8f1a-69b2b7bd2999" />

***