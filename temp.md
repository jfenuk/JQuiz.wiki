sudo apt-get update
sudo apt-get install tomcat7 tomcat7-docs tomcat7-admin tomcat7-examples -y

echo '<------------ Phrase 1 is done. -------------------->'
sleep 3

sudo update-rc.d tomcat7 disable

echo '<------------ Phrase 2 is done. -------------------->'
sleep 3


cd /usr/share/tomcat7
sudo ln -s /var/lib/tomcat7/conf conf
sudo ln -s /etc/tomcat7/policy.d/03catalina.policy conf/catalina.policy
sudo ln -s /var/log/tomcat7 log
sudo chmod -R 777 /usr/share/tomcat7/conf

echo '<------------ Phrase 3 is done. -------------------->'
sleep 3


sudo chgrp -R tomcat7 /etc/tomcat7
sudo chmod -R g+w /etc/tomcat7 

echo '<------------ Phrase 4 is done. -------------------->'
sleep 3


sudo -H -u tomcat7 bash -c "sed -i 's/<tomcat-users>/<tomcat-users>\n<user username=\"user\" password=\"password\" roles=\"manager-gui,admin-gui\"\/>/' /etc/tomcat7/tomcat-users.xml"

echo '<------------ Phrase 5 is done. -------------------->'
sleep 3



#sudo service tomcat7 start
