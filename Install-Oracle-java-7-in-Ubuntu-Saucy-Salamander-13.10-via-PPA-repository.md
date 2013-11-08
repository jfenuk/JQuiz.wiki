1. Find out Installed JDK:
To generate a list of all installed java implementations on the system, enter:
$ dpkg --list | grep jdk
2. If you’ve already installed OpenJDK. Remove it by running this command:
sudo apt-get purge openjdk*
3. To add the ppa, run:
sudo add-apt-repository ppa:webupd8team/java
4. Then update:
sudo apt-get update
5. To install Oracle Java 8:
sudo apt-get install oracle-java8-installer

To install Oracle Java 7:
sudo apt-get install oracle-java7-installer

To install the Java 6:
sudo apt-get install oracle-java6-installer

6. Setting Java environment variables:
To automatically set up the Java 7 environment variables, you can install the following package:
sudo apt-get install oracle-java7-set-default

7. Removing Oracle Java 7

If you don't want to use Oracle Java (JDK) 7 anymore and want to go back to OpenJDK, all you have to do is remove the Oracle JDK7 Installer and the previous Java (OpenJDK, etc.) version will be used:
sudo apt-get remove oracle-java7-installer











http://ubuntuhandbook.org/index.php/2013/07/install-oracle-java-6-7-8-on-ubuntu-13-10/ (UbuntuHandbook)

l;l;