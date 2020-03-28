## How to setup web container
* Pull Oranghrm docker image ```docker pull orangehrm/orangehrm```
* Run Oranghrm web image ```docker run -d --name ohrm-web orangehrm/orangehrm```

## How to setup db container
* Pull DB docker image ```docker pull mariadb:10.4```
* Run Oranghrm web image ```docker run -d --name ohrm-db -e MYSQL_ROOT_PASSWORD=<pass> mariadb:10.4```

## How to install Orangehrm application
* Get ohrm-db container ip address via ```docker inspect ohrm-db | grep IPAddress```
* Get ohrm-web container ip address via ```docker inspect ohrm-web | grep IPAddress```
* Run ```http://{ohrm-web-ip-adddress}``` in the browser 