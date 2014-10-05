**Step 1:** Remove older version

`sudo apt-get remove maven2`

**Step 2:** Add following lines to sources.list

`sudo add-apt-repository "deb http://ppa.launchpad.net/natecarlson/maven3/ubuntu precise main"`

**Step 3:** Update Repository and Install

`sudo apt-get update`

`sudo apt-get install maven3`

**Step 4:** Add Symbolic Link

`sudo ln -s /usr/share/maven3/bin/mvn /usr/bin/mvn`
![](http://www.sysads.co.uk/wp-content/uploads/2014/05/apache-maven-01a.png)

**Step 5:** Remove PPA from sources.list

Remove Repository via Software Center and update
![](http://www.sysads.co.uk/wp-content/uploads/2014/05/apache-maven-02.png)

**Step 6:**
`sudo apt-get update`