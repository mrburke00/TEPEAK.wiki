This example is for Mac. 


1.    Check Current Version:

First, verify the current version of the JDK installed on your Mac.

`java -version`

2. Download JDK

https://www.oracle.com/java/technologies/downloads/#jdk17-mac

Locate download '.dmg' or '.pkg' download and double click. Follow on screen instructions

3. Verify installation

`java -version`

4. (Optional, but recommended) Update `JAVA_HOME`

`export JAVA_HOME=$(/usr/libexec/java_home)`


If you are getting mismatch java version errors when running picard try updating your java path to match that of `JAVA_HOME`

`echo 'export PATH=$JAVA_HOME/bin:$PATH' >> ~/.bash_profile`
`source ~/.bash_profile`