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
## Installing Smoove
Install Smoove from https://github.com/brentp/smoove?tab=readme-ov-file. You can use singularity instead of docker to install Smoove onto a remote machine. After installation, make sure the `smoove_latest.sif` file is placed inside the TEPEAK directory. 

## Installing Picard
Run the following commands inside the TEPEAK directory:
```bash
$ git clone https://github.com/broadinstitute/picard.git
$ cd picard/
$ ./gradlew shadowJar
$ java -jar build/libs/picard.jar
```

If you run into Java version issues, go to installing Java JDK.

## Installing Java JDK
Picard requires Java 17 and up to work properly. You can verify the current version of the JDK installed on your system by running `java -version`. At the time of writing, Picard doesn't work with Java 22. 

If you need to install a newer version of java, go to https://www.oracle.com/java/technologies/downloads/ and follow the onscreen instructions. 

After installing the appropriate version of Java, we recommend updating the `JAVA_HOME` environment variable. Do this by running <br>`export JAVA_HOME=$(/path/to/installed/jdk)`

If you are getting mismatch Java version errors when running Picard try updating your Java path to match that of `JAVA_HOME`
```bash
$ echo 'export PATH=$JAVA_HOME/bin:$PATH' >> ~/.bash_profile
$ source ~/.bash_profile
```

In some rare cases, Java installations do not have the appropriate `tzdb.dat` file installed. If you encounter this error, install the appropriate time zone data file from https://www.oracle.com/java/technologies/tzdata-versions.html and move the file into `jdk-xx.x.x/lib/`.