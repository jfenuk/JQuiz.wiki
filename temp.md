#!/bin/bash
sudo add-apt-repository ppa:webupd8team/java --yes
sudo apt-get update --yes
sudo apt-get upgrade --yes
echo oracle-java7-installer shared/accepted-oracle-license-v1-1 select true | sudo debconf-set-selections
sudo apt-get install -y oracle-java7-installer oracle-java7-set-default maven tomcat7 tomcat7-docs tomcat7-admin tomcat7-examples libxml2-utils -y

cd /usr/share/tomcat7
sudo ln -s /var/lib/tomcat7/conf conf
sudo ln -s /etc/tomcat7/policy.d/03catalina.policy conf/catalina.policy
sudo ln -s /var/log/tomcat7 log
sudo chmod -R 777 /usr/share/tomcat7/conf

sudo chgrp -R tomcat7 /etc/tomcat7
sudo chmod -R g+w /etc/tomcat7 

sudo -H -u tomcat7 bash -c "sed -i 's/<tomcat-users>/<tomcat-users>\n<user username=\"admin\" password=\"password\" roles=\"manager-gui,admin-gui,manager-script\"\/>/' /etc/tomcat7/tomcat-users.xml"


sudo service tomcat7 restart

cd ~/Downloads
wget ftp.halifax.rwth-aachen.de/eclipse/technology/epp/downloads/release/release.xml
 
eclipse_version=`xmllint --xpath '//present/text()' release.xml`
directory=$eclipse_version
filename=${eclipse_version////-}
 
 
if [ "$HOSTTYPE" = "x86_64" ]; then
	eclipse_bit="-x86_64"
else
	eclipse_bit=""
fi
 
url="ftp.halifax.rwth-aachen.de/eclipse/technology/epp/downloads/release/"$directory"/eclipse-jee-"$filename"-linux-gtk"$eclipse_bit".tar.gz"

wget $url

tar xzf "eclipse-jee-"$filename"-linux-gtk"$eclipse_bit".tar.gz"
 
sudo mv eclipse /opt/eclipse
sudo chmod -R 755 /opt/eclipse
sudo chmod +x /opt/eclipse/eclipse

eclipse_desktop_entry_and_programming_shortcut_group="
[Desktop Entry]
Version=4.3.0
Type=Application
Terminal=false
Exec=/opt/eclipse/eclipse
Name=Eclipse
Icon=/opt/eclipse/icon.xpm
X-Ayatana-Desktop-Shortcuts=Eclipse
 
[Programming Shortcut Group]
Name=Eclipse
Exec=/opt/eclipse/eclipse
TargetEnviropment=Unity"
 
echo -e "$eclipse_desktop_entry_and_programming_shortcut_group" | sudo tee /usr/share/applications/eclipse.desktop
 
wget -q -O - https://dl-ssl.google.com/linux/linux_signing_key.pub | sudo apt-key add -
sudo sh -c 'echo "deb http://dl.google.com/linux/chrome/deb/ stable main" >> /etc/apt/sources.list.d/google.list'
sudo apt-get update
sudo apt-get install google-chrome-stable

sudo apt-get install git --yes
git config --global user.email "jfenuk@gmail.com"
git config --global user.name "Eugene Fenuk"

sudo add-apt-repository ppa:rabbitvcs/ppa --yes
sudo sh -c 'codename=`lsb_release --codename | cut -f2` && echo "deb http://ppa.launchpad.net/rabbitvcs/ppa/ubuntu "$codename" main" >> /etc/apt/sources.list.d/rabbitvcs.list'
sudo apt-get update
sudo apt-get install rabbitvcs-nautilus3 rabbitvcs-thunar rabbitvcs-gedit rabbitvcs-cli --yes

sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv 7F0CEB10
echo 'deb http://downloads-distro.mongodb.org/repo/ubuntu-upstart dist 10gen' | sudo tee /etc/apt/sources.list.d/mongodb.list
sudo apt-get update
sudo apt-get install -y mongodb-org

sudo service mongod start

echo Done!