* Find out Installed JDK `optional`:

> dpkg --list | grep jdk

* If you’ve already installed OpenJDK. Remove it `optional`:

> sudo apt-get purge openjdk*

* To add the ppa:

> sudo add-apt-repository ppa:webupd8team/java

* Update:

> sudo apt-get update

* To install Oracle Java 8 `optional`:

> sudo apt-get install oracle-java8-installer

* To install Oracle Java 7:

> sudo apt-get install oracle-java7-installer

* To install the Java 6 `optional`:

> sudo apt-get install oracle-java6-installer

* Setting Java environment variables:

To automatically set up the Java 7 environment variables, you can install the following package:

> sudo apt-get install oracle-java7-set-default

To automatically set up the Java 8 environment variables `optional`:

> sudo apt-get install oracle-java8-set-default

* Removing Oracle Java 7 `optional`:

If you don't want to use Oracle Java (JDK) 7 anymore and want to go back to OpenJDK, all you have to do is remove the Oracle JDK7 Installer and the previous Java (OpenJDK, etc.) version will be used:

> sudo apt-get remove oracle-java7-installer

* Check that all JDK packages have been removed `optional`:

> sudo dpkg --list | grep -i jdk




Links:

[UbuntuHandbook](http://ubuntuhandbook.org/index.php/2013/07/install-oracle-java-6-7-8-on-ubuntu-13-10/)

[www.webupd8.org](http://www.webupd8.org/2012/01/install-oracle-java-jdk-7-in-ubuntu-via.html)