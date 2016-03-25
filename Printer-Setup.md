*This assumes you're using the Epson TM-T88 IV printer on Windows with a recent JDK.*

Download the [JavaPOS ADK](https://download.epson-biz.com/modules/pos/index.php?page=single_soft&cid=4713&pcat=3&pid=30) for the specific Epson POS <sup>(Point Of Sale)</sup>. You will have to register :(

The installer will place a bunch of jars & dlls in your `%JAVA_HOME%/jre/lib/ext`

If you get something like "Windows error 2 occured cannot launch the JVM", start the installer with something like
`Epson_JavaPOS_ADK_1141.exe LAX_VM "C:\Program Files\Java\jdk1.8.0_60\bin\java.exe"`
<sup>(via [StackOverflow](http://stackoverflow.com/questions/10920889/windows-error-2-occured-while-loading-the-java-vm))</sup>

Now download the ancient technology of [Java Advanced Imaging API](http://www.oracle.com/technetwork/java/javasebusiness/downloads/java-archive-downloads-java-client-419417.html) (JAI)
The JDK install seems incompatible with recent versions, so choose Classpath install and copy `*jai*.jar` to your `%JAVA_HOME%/jre/lib/ext` or classpath.

Next, configure the printer. Run `C:\Program Files\epson\JavaPOS\SetupPOS\SetupPOS.exe` as administrator. Click add, use "POSPrinter" as Logical Device Name. If you have multiple printers connected you can use different names, however all code here assumes POSPrinter. As port, choose USB Port and Create New Port. For Device Settings, the default values are good. Now save this configuration as jpos.xml in the proposed location.
