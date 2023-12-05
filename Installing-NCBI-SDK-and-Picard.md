## Installing NCBI SDK

Download the appropriate NCBI SDK binary from https://github.com/ncbi/sra-tools/wiki/01.-Downloading-SRA-Toolkit and place in TEPEAK directory.

1. Unarchive the file by running `tar -vxzf <name of downloaded file>.tar.gz`
2. Remove the archive file by running `rm <name of downloaded file>.tar.gz`
3. Run `export PATH=$PATH:$PWD/<sratoolkit foldername>/bin` to access the sratoolkit commands. 
4. Validate by running `which fastq-dump`. This should print out the entire path to the `fastq-dump` command.
5. Run  `mkdir prefetch_tmp` then `vdb-config -i` 
6. Navigate to Cache tab, check enable local file-caching, and set location of user-repository to `TEPEAK/prefetch_tmp`
7. Save and Exit.

Run  `fastq-dump --stdout -X 2 SRR390728` to verify correct installation. This should take less than one minute to execute and should produce
```
Read 2 spots for SRR390728
Written 2 spots for SRR390728
@SRR390728.1 1 length=72
CATTCTTCACGTAGTTCTCGAGCCTTGGTTTTCAGCGATGGAGAATGACTTTGACAAGCTGAGAGAAGNTNC
+SRR390728.1 1 length=72
;;;;;;;;;;;;;;;;;;;;;;;;;;;9;;665142;;;;;;;;;;;;;;;;;;;;;;;;;;;;;96&&&&(
@SRR390728.2 2 length=72
AAGTAGGTCTCGTCTGTGTTTTCTACGAGCTTGTGTTCCAGCTGACCCACTCCCTGGGTGGGGGGACTGGGT
+SRR390728.2 2 length=72
;;;;;;;;;;;;;;;;;4;;;;3;393.1+4&&5&&;;;;;;;;;;;;;;;;;;;;;<9;<;;;;;464262
```


## Installing Picard
Run the following commands inside the TEPEAK directory:
```bash
$ git clone https://github.com/broadinstitute/picard.git
$ cd picard/
$ ./gradlew shadowJar
$ java -jar build/libs/picard.jar
```

If you run into Java version issues navigate to installing Java JDK wiki page.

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
```bash
$ echo 'export PATH=$JAVA_HOME/bin:$PATH' >> ~/.bash_profile
$ source ~/.bash_profile
```