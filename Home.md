Create fresh workspace for development and flollow the below steps.

Git Plugin for elipse:
*********************************************************************************************************
A git plugin—a popular choice is EGit
The Eclipse Maven plugin—m2e
Maven Integration for WTP
Download from http://download.jboss.org/jbosstools/updates/m2eclipse-wtp/
Or install from the M2E Marketplace (Settings ? Maven ? Discovery ? Open Catalog and search for "wtp")

Jdk Configuration:
*********************************************************************************************************
To make sure Eclipse is using the JDK you want, you can edit your eclipse.ini file to specify the VM it will use. Add the path to the JDK you want to use to your eclipse.ini file, BEFORE the -vmargs line:

-vm

C:/Program Files/Java/jdk1.6.0_27/bin/javaw.exe

...or whatever the path to your JDK is.

Checking out code from the Github:
*********************************************************************************************************
Switch to the Git Repository Exploring perspective in Eclipse.

Click Clone a Git Repository and type the URI https://github.com/erbharat/ExpenseTracker.git. (Make sure you check out the code with the "secure" (https) URL!)

The Host and Repository path fields should populate automatically.(Provide user authentication details of github) Click Next >

Keep the master branch ticked and untick the other checkboxes. Click Next >

Provide path where you wish to keep the project like D:/ExpenseTrackingRepo/ExpenseTracking/ in the Local Destination dialogue, and click Finish


Reference Link 
**********************************************************************************************************
https://github.com/OneBusAway/onebusaway/wiki/Importing-source-code-into-Eclipse

Wait for the repository to be cloned—this may take a couple of minutes

Click Checkout

Select the projects you want—you will probably want all of them. Optionally, add them to a working set. Click Finish.

Wait for the projects to be imported, and the indexing to finish.