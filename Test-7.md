### Description of Requirement 7: 
> Install docker and a wiki/application of your choice on docker. (NOT WORDPRESS!)

### Devices Used/Referenced: 
* Docker 1
  * [docker01-forbid](https://github.com/laurathomas-roy/SYS-265-Final-Project/wiki/Docker-1)
* Workstation 1
  * [w01-forbid](https://github.com/laurathomas-roy/SYS-265-Final-Project/wiki/Workstation-1)

# Test 7.1: 
## Verify that Docker is installed and running on the machine:
1. On docker01-forbid, run the following commands: 
    * `docker --version`
    * `systemctl status docker`

### A successful test will show that...
  * Docker is installed and running on docker01-forbid.

***
<img width="738" height="285" alt="{78327DBF-C7C3-41D4-81B3-56ADBCD60EE2}" src="https://github.com/user-attachments/assets/16ecde22-44b6-4dba-8391-73035310b0c4" />
***

# Test 7.2: 
## Verify that the Docker container is up and running:
1. On docker01-forbid, run the following commands: 
    * `docker ps`

### A successful test will show that...
  * The Docker container was set up and is running.

***
<img width="1149" height="99" alt="{1A872772-00B3-4400-A2B0-95E1A0EE6446}" src="https://github.com/user-attachments/assets/d76cf66b-9543-4c4a-9389-d0af22b3d6d2" />
***

# Test 7.3: 
## Verify that the application is accessible to the client:
1. On w01-forbid, open a browser and search *http://172.16.1.5:3000*.

### A successful test will show that...
  * The Docker application is accessible on the network.

***
<img width="1034" height="661" alt="{2A5D193C-5C93-4C04-B1BB-52053BFAA7E6}" src="https://github.com/user-attachments/assets/c8c492f4-f05d-4bf3-896b-441fffa3b4b3" />
***