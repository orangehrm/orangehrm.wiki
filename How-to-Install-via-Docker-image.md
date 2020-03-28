## How to use Docker 
* Build docker image ```docker build -t orangehrm/orangehrm:4.3.5 .```
* Run docker image ```docker run -d --name ohrm-435 orangehrm/orangehrm:4.3.5```
* run $ docker inspect ohrm-435 | grep IPAddress and copy IPAddress
* Access OrangeHRM through browser using above IPAddress with 80 port
* If got installer UI, run DB container
* run docker pull mariadb:10.4
* run $ docker run -d --name mariadb-104 -e MYSQL_ROOT_PASSWORD=<pass> mariadb:10.4
* run $ docker inspect mariadb-104 | grep IPAddress and copy IPAddress
* Check ohrm-434 container IP and mariadb-104 container IP in same subnet.
* Go ahead install OrangeHRM though browser.