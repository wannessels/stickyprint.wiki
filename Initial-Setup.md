Download the [JavaPOS ADK](https://download.epson-biz.com/modules/pos/index.php?page=single_soft&cid=4713&pcat=3&pid=30). You will have to register :(

The installer will place a bunch of jars & dlls in your jdk

If you get something like "Windows error 2 occured cannot launch the JVM", start the installer with something like
>Epson_JavaPOS_ADK_1141.exe LAX_VM "C:\Program Files\Java\jdk1.8.0_60\bin\java.exe"
via [StackOverflow](http://stackoverflow.com/questions/10920889/windows-error-2-occured-while-loading-the-java-vm)


Now download the ancient technology of [Java Advanced Imaging API](http://www.oracle.com/technetwork/java/javasebusiness/downloads/java-archive-downloads-java-client-419417.html) (JAI)
The JDK install seems incompatible with recent versions, so choose Classpath install and copy the files to your JVM or classpath