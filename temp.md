
sudo add-apt-repository ppa:webupd8team/java --yes
sudo apt-get update --yes
sudo apt-get upgrade --yes
echo oracle-java7-installer shared/accepted-oracle-license-v1-1 select true | sudo debconf-set-selections
sudo apt-get install -y oracle-java7-installer oracle-java7-set-default maven tomcat7 tomcat7-docs tomcat7-admin tomcat7-examples -y

cd /usr/share/tomcat7
sudo ln -s /var/lib/tomcat7/conf conf
sudo ln -s /etc/tomcat7/policy.d/03catalina.policy conf/catalina.policy
sudo ln -s /var/log/tomcat7 log
sudo chmod -R 777 /usr/share/tomcat7/conf

sudo chgrp -R tomcat7 /etc/tomcat7
sudo chmod -R g+w /etc/tomcat7 

sudo -H -u tomcat7 bash -c "sed -i 's/<tomcat-users>/<tomcat-users>\n<user username=\"user\" password=\"password\" roles=\"manager-gui,admin-gui\"\/>/' /etc/tomcat7/tomcat-users.xml"


sudo service tomcat7 restart
