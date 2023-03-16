# Prerequisites
* Must be on the latest 5.3 patch (Version 5315_2020527)
* If using the scriptable installer - Java 1.8 must be installed in order to run the JAR files
* Download the perc-distribution-tree.jar and delivery-tier-distribution.jar from the [Releases page](https://github.com/percussion/percussioncms/releases/tag/v8.1.2)

# To Install:
1. Shut down all Percussion services.  There will be a Production DTS, an optional Staging DTS, and a CM1 service that need to be shut down.
2. Verify that there are no Java services running:

Windows: Check Task manager for any Java processes and click End Task

Linux:  Run `pgrep java` or `ps aux | grep java` and kill the services if they are running from the Percussion folder

3. Open the command line or terminal.  On windows, make sure to run this as Administrator.
4. Verify that your system java version is Java 1.8.  To do this, run `java -version`.  If it is not version 1.8, you can download the Amazon Corretto distribution of JRE 1.8 [here](https://docs.aws.amazon.com/corretto/latest/corretto-8-ug/downloads-list.html).  Make sure to complete this step before moving forward or the build will fail.
5. Navigate using `cd` to the folder where you downloaded the perc-distribution-tree.jar and delivery-tier-distribution.jar files

To upgrade the **CMS**, run:

`java -jar **perc-distribution-tree.jar** C:\Path\To\CM1InstallationFolder`

Once that completes, you can do the same to upgrade your **DTS** install, but with the delivery-tier-distribution.jar:

`java -jar **delivery-tier-distribution.jar** C:\Path\To\DTSInstallationFolder`