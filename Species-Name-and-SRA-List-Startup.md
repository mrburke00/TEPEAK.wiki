## Installing webscraper

Download latest pertinent gecko driver for mozilla firefox and place in TEPEAK directory

https://github.com/mozilla/geckodriver/releases

Note: the webscraper has currently only been implemented for firefox browsers. 

## Installing NCBI SDK

Download pretinent NCBI SDK binary and place in TEPEAK directory 

https://github.com/ncbi/sra-tools/wiki/01.-Downloading-SRA-Toolkit


`tar -vxzf sratoolkit.3.0.7-mac64.tar.gz`

`export PATH=$PATH:$PWD/sratoolkit.3.0.7-mac64/bin`   

Validate by running which `fastq-dump`

Run  `mkdir prefetch_tmp` then `vdb-config -i` 

Navigate to Cache tab, check enable local file-caching, and set location of user-repository to `TEPEAK/prefetch_tmp`

Save and Exit

Run  `fastq-dump --stdout -X 2 SRR390728` to verify correct installation. This should take less then one minute to execute



## Installing Picard

`git clone https://github.com/broadinstitute/picard.git`

`cd picard/`

`./gradlew shadowJar`

`java -jar build/libs/picard.jar`

If you run into java version issues navigate to installing Java JDK wiki page.


## Installing Java JDK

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