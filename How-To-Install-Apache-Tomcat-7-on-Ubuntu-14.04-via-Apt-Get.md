* `sudo apt-get update`
* `sudo apt-get install tomcat7`
* `sudo apt-get install tomcat7-docs tomcat7-admin tomcat7-examples`
* add a user who can access the `manager-gui` and `admin-gui`:
* ` sed -i 's/<tomcat-users>/<tomcat-users>\n<user username="user" password="password" roles="manager-gui,admin-gui"\/>/' /etc/tomcat7/tomcat-users.xml`

* prevent the system-wide Tomcat from automatically starting at boot by running:
* `sudo update-rc.d tomcat7 disable`
* `sudo service tomcat7 restart`

1. [http://localhost:8080](http://localhost:8080)
2. [http://localhost:8080/docs/](http://localhost:8080/docs/)
3. [http://localhost:8080/examples/](http://localhost:8080/examples/)
4. [http://localhost:8080/manager/html/](http://localhost:8080/manager/html/)

[www.digitalocean.com](https://www.digitalocean.com/community/tutorials/how-to-install-apache-tomcat-7-on-ubuntu-14-04-via-apt-get)