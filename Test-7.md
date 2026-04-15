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
_Picture of successful test_
***

# Test 7.2: 
## Verify that the Docker container is up and running:
1. On docker01-forbid, run the following commands: 
    * `docker ps`

### A successful test will show that...
  * The Docker container was set up and is running.

***
_Picture of successful test_
***

# Test 7.3: 
## Verify that the application is accessible to the client:
1. On w01-forbid, open a browser and search *ENTER APPLICATION URL*.

### A successful test will show that...
  * The Docker application is accessible on the network.

***
_Picture of successful test_
***