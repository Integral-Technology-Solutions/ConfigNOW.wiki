![](media/image2.jpeg){width="8.26736111111111in"
height="11.6875in"}![](media/image3.png){width="8.26736111111111in"
height="3.4208333333333334in"}

[]{#_Toc315960551 .anchor}

TABLE OF CONTENTS

ConfigNOW Command Reference - RedHat and Apache Extensions
==========================================================

JBoss commands
--------------

Each Jboss command is listed in the following section with parameters
and properties used, as well as example output.

### install\_jboss

Install\_boss command installs JBoss from a zip file to the nominated
location.

#### Command

  -----------------------------------------------------
  ConfigNOW install\_jboss &lt;env&gt; &lt;config&gt;
  -----------------------------------------------------

#### Parameters

  Property   Required   Description
  ---------- ---------- --------------------------------------------------------
  Env        Yes        Environment to use to pickup properties file from
  Config     Yes        Configuration file to read the installation properties

####  {#section .ListParagraph}

#### Properties used

  Property            Required   Description
  ------------------- ---------- ----------------------------------------------
  redhat.jboss.home   Yes        JBoss EAP home directory
  redhat.jboss.zip    Yes        Location of JBoss EAP zip installer location

####  {#section-1 .ListParagraph}

#### Example configuration

  -----------------------------------------------------------

  redhat.jboss.root.dir=C:/
  
  redhat.jboss.home=\${redhat.jboss.root.dir}/jboss-eap-6.4
  
  redhat.jboss.zip=C:/installers/jboss-eap-6.4.0.zip

  -----------------------------------------------------------

#### Example output

  --------------------------------------------------------------------------------------------------------------------------------
  os\_prompt&gt; ConfigNOW install\_jboss local jboss\_example
  
  running jython
  
  INFO =========================================================================
  
  INFO ConfigNOW 4.3
  
  INFO ConfigNOW command line version is available under open source licence and hence is available free for use up to 3
  
  Environments.
  
  INFO If you are intending to use ConfigNOW for more than 3 environments, please get in touch with us via product@inte
  
  graltech.com.au.
  
  INFO =========================================================================
  
  1.8.0\_111
  
  INFO Loading configuration from file: config\\environments\\local\\jboss\_example.properties
  
  INFO WLST support: False
  
  INFO Running command custom\\commands\\ant\\jboss\_commands.xml as ant target in build file: custom\\commands\\ant\\jboss\_com
  
  mands.xml
  
  install\_jboss:
  
  \[unzip\] Expanding: C:\\installers\\Downloads\\jboss-eap-6.4.0.zip into C:\\
  
  \[echo\] jboss installed successfully at C:/
  
  INFO Command completed.
  
  BUILD SUCCESS
  --------------------------------------------------------------------------------------------------------------------------------

###  {#section-2 .ListParagraph}

### add\_user

Add\_user command creates a management user in the nominated JBoss home.

#### Command

  ------------------------------------------------
  ConfigNOW add\_user &lt;env&gt; &lt;config&gt;
  ------------------------------------------------

#### Parameters

  Property   Required   Description
  ---------- ---------- --------------------------------------------------------------------------
  Env        Yes        Environment to use to pickup properties file from
  Config     Yes        Configuration file to read the management user account name and passward

####  {#section-3 .ListParagraph}

#### Properties used

  Property                      Required   Description
  ----------------------------- ---------- --------------------------
  redhat.jboss.home             Yes        JBoss EAP home directory
  redhat.jboss.admin.user       Yes        management user name
  redhat.jboss.admin.password   Yes        Management user password

####  {#section-4 .ListParagraph}

#### Example configuration

  -----------------------------------------------------------

  redhat.jboss.root.dir=C:/
  
  redhat.jboss.home=\${redhat.jboss.root.dir}/jboss-eap-6.4
  
  redhat.jboss.zip=C:/installers/jboss-eap-6.4.0.zip
  
  redhat.jboss.admin.user=adminj
  
  redhat.jboss.admin.password=admin123

  -----------------------------------------------------------

#### Example output

  --------------------------------------------------------------------------------------------------------------------------------
  Os\_prompt&gt;ConfigNOW add\_user local jboss\_example
  
  running jython
  
  INFO =========================================================================
  
  INFO ConfigNOW 4.3
  
  INFO ConfigNOW command line version is available under open source licence and hence is available free for use up to 3
  
  environments.
  
  INFO If you are intending to use ConfigNOW for more than 3 environments, please get in touch with us via product@inte
  
  graltech.com.au.
  
  INFO =========================================================================
  
  1.8.0\_111
  
  INFO Loading configuration from file: config\\environments\\local\\jboss\_example.properties
  
  INFO WLST support: False
  
  INFO Running command custom\\commands\\ant\\jboss\_commands.xml as ant target in build file: custom\\commands\\ant\\jboss\_com
  
  mands.xml
  
  add\_user:
  
  \[echo\] Adding management user as specified by redhat.jboss.admin.user and redhat.jboss.admin.password properties
  
  INFO Command completed.
  
  BUILD SUCCESS
  --------------------------------------------------------------------------------------------------------------------------------

###  {#section-5 .ListParagraph}

### start\_jboss

start\_jboss command starts the given JBoss standalone server.

#### Command

  ---------------------------------------------------
  ConfigNOW start\_jboss &lt;env&gt; &lt;config&gt;
  ---------------------------------------------------

#### Parameters

  Property   Required   Description
  ---------- ---------- --------------------------------------------------------------------------------------
  Env        Yes        Environment name to select JBoss instance
  Config     Yes        Configuration file to read the JBoss connection details for the specific environment

####  {#section-6 .ListParagraph}

#### Properties used

  Property                      Required   Description
  ----------------------------- ---------- -----------------------------------------------------
  redhat.jboss.home             Yes        JBoss EAP home directory
  redhat.jboss.admin.user       Yes        management user name to connect to JBoss server
  redhat.jboss.admin.password   Yes        Management user password to connect to JBoss server

####  {#section-7 .ListParagraph}

#### Example configuration

  -----------------------------------------------------------

  redhat.jboss.root.dir=C:/
  
  redhat.jboss.home=\${redhat.jboss.root.dir}/jboss-eap-6.4
  
  redhat.jboss.zip=C:/installers/jboss-eap-6.4.0.zip
  
  redhat.jboss.admin.user=adminj
  
  redhat.jboss.admin.password=admin123

  -----------------------------------------------------------

#### Example output

  --------------------------------------------------------------------------------------------------------------------------------
  Os\_prompt&gt;ConfigNOW start\_jboss local jboss\_example
  
  running jython
  
  INFO =========================================================================
  
  INFO ConfigNOW 4.3
  
  INFO ConfigNOW command line version is available under open source licence and hence is available free for use up to 3
  
  environments.
  
  INFO If you are intending to use ConfigNOW for more than 3 environments, please get in touch with us via product@inte
  
  graltech.com.au.
  
  INFO =========================================================================
  
  1.8.0\_111
  
  INFO Loading configuration from file: config\\environments\\local\\jboss\_example.properties
  
  INFO WLST support: False
  
  INFO Running command custom\\commands\\ant\\jboss\_commands.xml as ant target in build file: custom\\commands\\ant\\jboss\_com
  
  mands.xml
  
  start\_jboss:
  
  \[echo\] ---------------------------------------
  
  \[echo\] - starting jboss
  
  \[echo\] ---------------------------------------
  
  \[echo\] server started successfully
  
  INFO Command completed.
  
  BUILD SUCCESS
  --------------------------------------------------------------------------------------------------------------------------------

###  {#section-8 .ListParagraph}

### stop\_jboss

stop\_jboss command stops the given JBoss standalone server.

#### Command

  --------------------------------------------------
  ConfigNOW stop\_jboss &lt;env&gt; &lt;config&gt;
  --------------------------------------------------

#### Parameters

  Property   Required   Description
  ---------- ---------- --------------------------------------------------------------------------------------
  Env        Yes        Environment name to select JBoss instance
  Config     Yes        Configuration file to read the JBoss connection details for the specific environment

####  {#section-9 .ListParagraph}

#### Properties used

  Property                      Required   Description
  ----------------------------- ---------- -----------------------------------------------------
  redhat.jboss.home             Yes        JBoss EAP home directory
  redhat.jboss.admin.user       Yes        management user name to connect to Jboss server
  redhat.jboss.admin.password   Yes        Management user password to connect to Jboss server

####  {#section-10 .ListParagraph}

#### Example configuration

  -----------------------------------------------------------

  redhat.jboss.root.dir=C:/
  
  redhat.jboss.home=\${redhat.jboss.root.dir}/jboss-eap-6.4
  
  redhat.jboss.zip=C:/installers/jboss-eap-6.4.0.zip
  
  redhat.jboss.admin.user=adminj
  
  redhat.jboss.admin.password=admin123

  -----------------------------------------------------------

#### Example output

  --------------------------------------------------------------------------------------------------------------------------------
  Os\_prompt&gt;ConfigNOW stop\_jboss local jboss\_example
  
  running jython
  
  INFO =========================================================================
  
  INFO ConfigNOW 4.3
  
  INFO ConfigNOW command line version is available under open source licence and hence is available free for use up to 3
  
  environments.
  
  INFO If you are intending to use ConfigNOW for more than 3 environments, please get in touch with us via product@inte
  
  graltech.com.au.
  
  INFO =========================================================================
  
  1.8.0\_111
  
  INFO Loading configuration from file: config\\environments\\local\\jboss\_example.properties
  
  INFO WLST support: False
  
  INFO Running command custom\\commands\\ant\\jboss\_commands.xml as ant target in build file: custom\\commands\\ant\\jboss\_com
  
  mands.xml
  
  stop\_jboss:
  
  \[echo\] ---------------------------------------
  
  \[echo\] - stopping jboss
  
  \[echo\] ---------------------------------------
  
  \[jboss-cli\] INFO \[org.jboss.modules\] JBoss Modules version 1.5.1.Final-redhat-1
  
  \[jboss-cli\] WARN: can't find jboss-cli.xml. Using default configuration values.
  
  \[jboss-cli\] INFO \[org.xnio\] XNIO version 3.3.6.Final-redhat-1
  
  \[jboss-cli\] INFO \[org.xnio.nio\] XNIO NIO Implementation Version 3.3.6.Final-redhat-1
  
  \[jboss-cli\] INFO \[org.jboss.remoting\] JBoss Remoting version 4.0.18.Final-redhat-1
  
  \[jboss-cli\] INFO \[org.jboss.as.cli.CommandContext\] {"outcome" =&gt; "success"}
  
  \[jboss-cli\] {"outcome" =&gt; "success"}
  
  \[echo\] server stopped successfully
  
  INFO Command completed.
  
  BUILD SUCCESS
  --------------------------------------------------------------------------------------------------------------------------------

###  {#section-11 .ListParagraph}

### deploy\_jboss\_app

deploy\_jboss\_app command deploys an application to local JBoss
instance

#### Command

  --------------------------------------------------------
  ConfigNOW deploy\_boss\_app &lt;env&gt; &lt;config&gt;
  --------------------------------------------------------

#### Parameters

  Property   Required   Description
  ---------- ---------- -----------------------------------------------------------------------------------------------------
  Env        Yes        Environment name to select JBoss instance
  Config     Yes        Configuration file to read the JBoss connection and deployment details for the specific environment

####  {#section-12 .ListParagraph}

#### Properties used

  Property                                  Required   Description
  ----------------------------------------- ---------- -----------------------------------------------------
  redhat.jboss.home                         Yes        JBoss EAP home directory
  redhat.jboss.admin.user                   Yes        management user name to connect to Jboss server
  redhat.jboss.admin.password               Yes        Management user password to connect to JBoss server
  redhat.jboss.appdeployment.dir            Yes        Deployments directory of local JBoss server
  redhat.jboss.appdeployment.war.location   Yes        Location of the war file to be deployed
  redhat.jboss.appdeployment.filename       Yes        Filename of the deployment archive

####  {#section-13 .ListParagraph}

#### Example configuration

  -----------------------------------------------------------------------------

  redhat.jboss.admin.user=adminj
  
  redhat.jboss.admin.password=admin123
  
  redhat.jboss.appdeployment.dir=\${redhat.jboss.home}/standalone/deployments
  
  redhat.jboss.appdeployment.war.location=../../resources/examples
  
  redhat.jboss.appdeployment.filename=sample.war

  -----------------------------------------------------------------------------

#### Example output

  --------------------------------------------------------------------------------------------------------------------------------
  Os\_prompt&gt;ConfigNOW deploy\_jboss\_app local jboss\_example
  
  running jython
  
  INFO =========================================================================
  
  INFO ConfigNOW 4.3
  
  INFO ConfigNOW command line version is available under open source licence and hence is available free for use up to 3
  
  environments.
  
  INFO If you are intending to use ConfigNOW for more than 3 environments, please get in touch with us via product@inte
  
  graltech.com.au.
  
  INFO =========================================================================
  
  1.8.0\_111
  
  INFO Loading configuration from file: config\\environments\\local\\jboss\_example.properties
  
  INFO WLST support: False
  
  INFO Running command custom\\commands\\ant\\jboss\_commands.xml as ant target in build file: custom\\commands\\ant\\jboss\_com
  
  mands.xml
  
  deploy\_jboss\_app:
  
  \[copy\] Copying 1 file to C:\\EAP-7.0.0\\standalone\\deployments
  
  \[echo\] start deployment ...
  
  \[touch\] Creating C:\\EAP-7.0.0\\standalone\\deployments\\sample.war.dodeploy
  
  \[echo\] sample.war is deployed successfully !
  
  INFO Command completed.
  
  BUILD SUCCESS
  --------------------------------------------------------------------------------------------------------------------------------

###  {#section-14 .ListParagraph}

### undeploy\_jboss\_app

undeploy\_jboss\_app command undeploys an application from local jboss
instance

#### Command

  ----------------------------------------------------------
  ConfigNOW undeploy\_boss\_app &lt;env&gt; &lt;config&gt;
  ----------------------------------------------------------

#### Parameters

  Property   Required   Description
  ---------- ---------- -----------------------------------------------------------------------------------------------------
  Env        Yes        Environment name to select JBoss instance
  Config     Yes        Configuration file to read the JBoss connection and deployment details for the specific environment

####  {#section-15 .ListParagraph}

#### Properties used

  Property                              Required   Description
  ------------------------------------- ---------- -----------------------------------------------------
  redhat.jboss.home                     Yes        JBoss EAP home directory
  redhat.jboss.admin.user               Yes        management user name to connect to Jboss server
  redhat.jboss.admin.password           Yes        Management user password to connect to Jboss server
  redhat.jboss.appdeployment.filename   Yes        Filename of the deployment archive

####  {#section-16 .ListParagraph}

#### Example configuration

  -----------------------------------------------------------------------------

  redhat.jboss.admin.user=adminj
  
  redhat.jboss.admin.password=admin123
  
  redhat.jboss.appdeployment.dir=\${redhat.jboss.home}/standalone/deployments
  
  redhat.jboss.appdeployment.war.location=../../resources/examples
  
  redhat.jboss.appdeployment.filename=sample.war

  -----------------------------------------------------------------------------

#### Example output

  --------------------------------------------------------------------------------------------------------------------------------
  Os\_prompt&gt;ConfigNOW undeploy\_jboss\_app local jboss\_example
  
  running jython
  
  INFO =========================================================================
  
  INFO ConfigNOW 4.3
  
  INFO ConfigNOW command line version is available under open source licence and hence is available free for use up to 3
  
  environments.
  
  INFO If you are intending to use ConfigNOW for more than 3 environments, please get in touch with us via product@inte
  
  graltech.com.au.
  
  INFO =========================================================================
  
  1.8.0\_111
  
  INFO Loading configuration from file: config\\environments\\local\\jboss\_example.properties
  
  INFO WLST support: False
  
  INFO Running command custom\\commands\\ant\\jboss\_commands.xml as ant target in build file: custom\\commands\\ant\\jboss\_com
  
  mands.xml
  
  undeploy\_jboss\_app:
  
  \[delete\] Deleting: C:\\EAP-7.0.0\\standalone\\deployments\\sample.war.deployed
  
  \[echo\] sample.war is undeployed successfully !
  
  INFO Command completed.
  
  BUILD SUCCESS
  --------------------------------------------------------------------------------------------------------------------------------

###  {#section-17 .ListParagraph}

### list\_deployed\_apps

list\_deployed\_apps command lists all the application deployments in a
jboss instance

#### Command

  -----------------------------------------------------------
  ConfigNOW list\_deployed\_apps &lt;env&gt; &lt;config&gt;
  -----------------------------------------------------------

#### Parameters

  Property   Required   Description
  ---------- ---------- -----------------------------------------------------------------------------------------------------
  Env        Yes        Environment name to select JBoss instance
  Config     Yes        Configuration file to read the JBoss connection and deployment details for the specific environment

####  {#section-18 .ListParagraph}

#### Properties used

  Property                      Required   Description
  ----------------------------- ---------- -----------------------------------------------------
  redhat.jboss.home             Yes        JBoss EAP home directory
  redhat.jboss.admin.user       Yes        management user name to connect to Jboss server
  redhat.jboss.admin.password   Yes        Management user password to connect to Jboss server

####  {#section-19 .ListParagraph}

#### Example configuration

  --------------------------------------

  redhat.jboss.admin.user=adminj
  
  redhat.jboss.admin.password=admin123

  --------------------------------------

#### Example output

  --------------------------------------------------------------------------------------------------------------------------------
  Os\_prompt&gt; ConfigNOW list\_deployed\_apps local jboss\_example
  
  running jython
  
  INFO =========================================================================
  
  INFO ConfigNOW 4.3
  
  INFO ConfigNOW command line version is available under open source licence and hence is available free for use up to 3
  
  environments.
  
  INFO If you are intending to use ConfigNOW for more than 3 environments, please get in touch with us via product@inte
  
  graltech.com.au.
  
  INFO =========================================================================
  
  1.8.0\_111
  
  INFO Loading configuration from file: config\\environments\\local\\jboss\_example.properties
  
  INFO WLST support: False
  
  INFO Running command custom\\commands\\ant\\jboss\_commands.xml as ant target in build file: custom\\commands\\ant\\jboss\_com
  
  mands.xml
  
  list\_deployed\_apps:
  
  \[echo\] Listing Deployed applications from jBoss server .....
  
  \[jboss-cli\] INFO \[org.jboss.modules\] JBoss Modules version 1.5.1.Final-redhat-1
  
  \[jboss-cli\] WARN: can't find jboss-cli.xml. Using default configuration values.
  
  \[jboss-cli\] INFO \[org.xnio\] XNIO version 3.3.6.Final-redhat-1
  
  \[jboss-cli\] INFO \[org.xnio.nio\] XNIO NIO Implementation Version 3.3.6.Final-redhat-1
  
  \[jboss-cli\] INFO \[org.jboss.remoting\] JBoss Remoting version 4.0.18.Final-redhat-1
  
  \[jboss-cli\] ERROR \[org.jboss.as.cli.CommandContext\] NAME RUNTIME-NAME ENABLED STATUS
  
  \[jboss-cli\] oracle oracle true OK
  
  \[jboss-cli\] sample.war sample.war true OK
  
  \[jboss-cli\]
  
  \[jboss-cli\] NAME RUNTIME-NAME ENABLED STATUS
  
  \[jboss-cli\] oracle oracle true OK
  
  \[jboss-cli\] sample.war sample.war true OK
  
  \[jboss-cli\]
  
  \[jboss-cli\] Java Result: 1
  
  INFO Command completed.
  
  BUILD SUCCESS
  --------------------------------------------------------------------------------------------------------------------------------

### remote\_deploy\_app

remote\_deploy\_app command deploys an application to remote jboss
instance via jboss-cli

#### Command

  ----------------------------------------------------------
  ConfigNOW remote\_deploy\_app &lt;env&gt; &lt;config&gt;
  ----------------------------------------------------------

#### Parameters

  Property   Required   Description
  ---------- ---------- -----------------------------------------------------------------------------------------------------
  Env        Yes        Environment name to select JBoss instance
  Config     Yes        Configuration file to read the JBoss connection and deployment details for the specific environment

####  {#section-20 .ListParagraph}

#### Properties used

  Property                                  Required   Description
  ----------------------------------------- ---------- -----------------------------------------------------
  redhat.jboss.home                         Yes        JBoss EAP home directory
  redhat.jboss.admin.hostname               Yes        Hostname for remote JBoss server
  redhat.jboss.admin.port                   Yes        Port for remote JBoss server
  redhat.jboss.admin.user                   Yes        management user name to connect to Jboss server
  redhat.jboss.admin.password               Yes        Management user password to connect to Jboss server
  redhat.jboss.appdeployment.filename       Yes        filename of the deployment
  redhat.jboss.appdeployment.war.location   Yes        Location of the war file

####  {#section-21 .ListParagraph}

#### Example configuration

  ------------------------------------------------------------------

  redhat.jboss.admin.user=adminj
  
  redhat.jboss.admin.password=admin123
  
  redhat.jboss.admin.hostname=localhost
  
  redhat.jboss.admin.port=9990
  
  redhat.jboss.appdeployment.war.location=../../resources/examples
  
  redhat.jboss.appdeployment.filename=sample.war

  ------------------------------------------------------------------

#### Example output

  --------------------------------------------------------------------------------------------------------------------------------
  Os\_prompt&gt;ConfigNOW remote\_deploy\_app local jboss\_example
  
  running jython
  
  INFO =========================================================================
  
  INFO ConfigNOW 4.3
  
  INFO ConfigNOW command line version is available under open source licence and hence is available free for use up to 3
  
  environments.
  
  INFO If you are intending to use ConfigNOW for more than 3 environments, please get in touch with us via product@inte
  
  graltech.com.au.
  
  INFO =========================================================================
  
  1.8.0\_111
  
  INFO Loading configuration from file: config\\environments\\local\\jboss\_example.properties
  
  INFO WLST support: False
  
  INFO Running command custom\\commands\\ant\\jboss\_commands.xml as ant target in build file: custom\\commands\\ant\\jboss\_com
  
  mands.xml
  
  remote\_deploy\_app:
  
  \[jboss-cli\] INFO \[org.jboss.modules\] JBoss Modules version 1.5.1.Final-redhat-1
  
  \[jboss-cli\] WARN: can't find jboss-cli.xml. Using default configuration values.
  
  \[jboss-cli\] INFO \[org.xnio\] XNIO version 3.3.6.Final-redhat-1
  
  \[jboss-cli\] INFO \[org.xnio.nio\] XNIO NIO Implementation Version 3.3.6.Final-redhat-1
  
  \[jboss-cli\] INFO \[org.jboss.remoting\] JBoss Remoting version 4.0.18.Final-redhat-1
  
  \[echo\] sample.war is deployed successfully !
  
  INFO Command completed.
  
  BUILD SUCCESS
  --------------------------------------------------------------------------------------------------------------------------------

### remote\_undeploy\_app

remote\_undeploy\_app command undeploys an application from remote jboss
instance via jboss-cli

#### Command

  ------------------------------------------------------------
  ConfigNOW remote\_undeploy\_app &lt;env&gt; &lt;config&gt;
  ------------------------------------------------------------

#### Parameters

  Property   Required   Description
  ---------- ---------- -----------------------------------------------------------------------------------------------------
  Env        Yes        Environment name to select JBoss instance
  Config     Yes        Configuration file to read the JBoss connection and deployment details for the specific environment

####  {#section-22 .ListParagraph}

#### Properties used

  Property                              Required   Description
  ------------------------------------- ---------- -----------------------------------------------------
  redhat.jboss.home                     Yes        JBoss EAP home directory
  redhat.jboss.admin.hostname           Yes        Hostname for remote JBoss server
  redhat.jboss.admin.port               Yes        Port for remote JBoss server
  redhat.jboss.admin.user               Yes        management user name to connect to Jboss server
  redhat.jboss.admin.password           Yes        Management user password to connect to Jboss server
  redhat.jboss.appdeployment.filename   Yes        Name of the deployment file

####  {#section-23 .ListParagraph}

#### Example configuration

  ------------------------------------------------------------------

  redhat.jboss.admin.user=adminj
  
  redhat.jboss.admin.password=admin123
  
  redhat.jboss.admin.hostname=localhost
  
  redhat.jboss.admin.port=9990
  
  redhat.jboss.appdeployment.war.location=../../resources/examples
  
  redhat.jboss.appdeployment.filename=sample.war

  ------------------------------------------------------------------

#### Example output

  --------------------------------------------------------------------------------------------------------------------------------
  Os\_prompt&gt;ConfigNOW remote\_undeploy\_app local jboss\_example
  
  running jython
  
  INFO =========================================================================
  
  INFO ConfigNOW 4.3
  
  INFO ConfigNOW command line version is available under open source licence and hence is available free for use up to 3
  
  environments.
  
  INFO If you are intending to use ConfigNOW for more than 3 environments, please get in touch with us via product@inte
  
  graltech.com.au.
  
  INFO =========================================================================
  
  1.8.0\_111
  
  INFO Loading configuration from file: config\\environments\\local\\jboss\_example.properties
  
  INFO WLST support: False
  
  INFO Running command custom\\commands\\ant\\jboss\_commands.xml as ant target in build file: custom\\commands\\ant\\jboss\_com
  
  mands.xml
  
  remote\_undeploy\_app:
  
  \[jboss-cli\] INFO \[org.jboss.modules\] JBoss Modules version 1.5.1.Final-redhat-1
  
  \[jboss-cli\] WARN: can't find jboss-cli.xml. Using default configuration values.
  
  \[jboss-cli\] INFO \[org.xnio\] XNIO version 3.3.6.Final-redhat-1
  
  \[jboss-cli\] INFO \[org.xnio.nio\] XNIO NIO Implementation Version 3.3.6.Final-redhat-1
  
  \[jboss-cli\] INFO \[org.jboss.remoting\] JBoss Remoting version 4.0.18.Final-redhat-1
  
  \[echo\] sample.war is undeployed successfully !
  
  INFO Command completed.
  
  BUILD SUCCESS
  --------------------------------------------------------------------------------------------------------------------------------

### run\_cli

Run\_cli command executes a cli script against a remote jboss instance
via jboss-cli –f option

#### Command

  -----------------------------------------------
  ConfigNOW run\_cli &lt;env&gt; &lt;config&gt;
  -----------------------------------------------

#### Parameters

  Property   Required   Description
  ---------- ---------- -----------------------------------------------------------------------------------------------------
  Env        Yes        Environment name to select JBoss instance
  Config     Yes        Configuration file to read the JBoss connection and deployment details for the specific environment

####  {#section-24 .ListParagraph}

#### Properties used

  Property                         Required   Description
  -------------------------------- ---------- -----------------------------------------------------
  redhat.jboss.admin.hostname      Yes        Hostname for remote JBoss server
  redhat.jboss.admin.port          Yes        Port for remote JBoss server
  redhat.jboss.admin.user          Yes        management user name to connect to Jboss server
  redhat.jboss.admin.password      Yes        Management user password to connect to Jboss server
  redhat.jboss.custom.cli.script   Yes        Jboss cli script to execute

####  {#section-25 .ListParagraph}

#### Example configuration

  -------------------------------------------------------

  redhat.jboss.admin.user=adminj
  
  redhat.jboss.admin.password=admin123
  
  redhat.jboss.admin.hostname=localhost
  
  redhat.jboss.admin.port=9990
  
  redhat.jboss.custom.cli.script=create\_datasource.cli

  -------------------------------------------------------

#### Example output

  --------------------------------------------------------------------------------------------------------------------------------
  Os\_prompt &gt;ConfigNOW run\_cli local jboss\_example
  
  running jython
  
  INFO =========================================================================
  
  INFO ConfigNOW 4.3
  
  INFO ConfigNOW command line version is available under open source licence and hence is available free for use up to 3
  
  environments.
  
  INFO If you are intending to use ConfigNOW for more than 3 environments, please get in touch with us via product@inte
  
  graltech.com.au.
  
  INFO =========================================================================
  
  1.8.0\_111
  
  INFO Loading configuration from file: config\\environments\\local\\jboss\_example.properties
  
  INFO WLST support: False
  
  INFO Running command custom\\commands\\ant\\jboss\_commands.xml as ant target in build file: custom\\commands\\ant\\jboss\_com
  
  mands.xml
  
  run\_cli:
  
  \[jboss-cli\] INFO \[org.jboss.modules\] JBoss Modules version 1.5.1.Final-redhat-1
  
  \[jboss-cli\] WARN: can't find jboss-cli.xml. Using default configuration values.
  
  \[jboss-cli\] INFO \[org.xnio\] XNIO version 3.3.6.Final-redhat-1
  
  \[jboss-cli\] INFO \[org.xnio.nio\] XNIO NIO Implementation Version 3.3.6.Final-redhat-1
  
  \[jboss-cli\] INFO \[org.jboss.remoting\] JBoss Remoting version 4.0.18.Final-redhat-1
  
  INFO Command completed.
  
  BUILD SUCCESS
  --------------------------------------------------------------------------------------------------------------------------------

### configure\_datasource

Configure\_datasource command configures a datasource and associated
drivers in a remote jboss instance via jboss-cli

#### Command

  ------------------------------------------------------------
  ConfigNOW configure\_datasource &lt;env&gt; &lt;config&gt;
  ------------------------------------------------------------

#### Parameters

  Property   Required   Description
  ---------- ---------- -----------------------------------------------------------------------------------------------------
  Env        Yes        Environment name to select JBoss instance
  Config     Yes        Configuration file to read the JBoss connection and datasource details for the specific environment

####  {#section-26 .ListParagraph}

#### Properties used

  Property                                Required   Description
  --------------------------------------- ---------- -----------------------------------------------------
  redhat.jboss.admin.hostname             Yes        Hostname for remote JBoss server
  redhat.jboss.admin.port                 Yes        Port for remote JBoss server
  redhat.jboss.admin.user                 Yes        management user name to connect to Jboss server
  redhat.jboss.admin.password             Yes        Management user password to connect to Jboss server
  redhat.jboss.jdbc.datasources           Yes        List of all datasources
  redhat.jboss.jdbc.MyOracleDS.name       Yes        Datasource name
  redhat.jboss.jdbc.MyOracleDS.Jndi       Yes        JNDI name for the new datasource
  redhat.jboss.jdbc.MyOracleDS.url        Yes        Connection URL for the database
  redhat.jboss.jdbc.MyOracleDS.username   Yes        Database Username
  redhat.jboss.jdbc.MyOracleDS.password   Yes        Database Password

####  {#section-27 .ListParagraph}

#### Example configuration

  ------------------------------------------------------

  redhat.jboss.admin.user=adminj
  
  redhat.jboss.admin.password=admin123
  
  redhat.jboss.admin.hostname=localhost
  
  redhat.jboss.admin.port=9990
  
  redhat.jboss.jdbc.datasources=MyOracleDS
  
  redhat.jboss.jdbc.MyOracleDS.name=myoracleds1
  
  redhat.jboss.jdbc.MyOracleDS.Jndi=myoracleds
  
  redhat.jboss.jdbc.MyOracleDS.url=\${oracle\_ds\_url}
  
  redhat.jboss.jdbc.MyOracleDS.username=oracle
  
  redhat.jboss.jdbc.MyOracleDS.password=oracle

  ------------------------------------------------------

#### Example output

  --------------------------------------------------------------------------------------------------------------------------------
  Os\_prompt &gt;ConfigNOW configure\_datasource local jboss\_example
  
  running jython
  
  INFO =========================================================================
  
  INFO ConfigNOW 4.3
  
  INFO ConfigNOW command line version is available under open source licence and hence is available free for use up to 3
  
  environments.
  
  INFO If you are intending to use ConfigNOW for more than 3 environments, please get in touch with us via product@inte
  
  graltech.com.au.
  
  INFO =========================================================================
  
  1.8.0\_111
  
  INFO Loading configuration from file: config\\environments\\local\\jboss\_example.properties
  
  INFO WLST support: False
  
  INFO Running command custom\\commands\\ant\\jboss\_commands.xml as ant target in build file: custom\\commands\\ant\\jboss\_com
  
  mands.xml
  
  configure\_datasource:
  
  \[jboss-cli\] INFO \[org.jboss.modules\] JBoss Modules version 1.5.1.Final-redhat-1
  
  \[jboss-cli\] WARN: can't find jboss-cli.xml. Using default configuration values.
  
  \[jboss-cli\] INFO \[org.xnio\] XNIO version 3.3.6.Final-redhat-1
  
  \[jboss-cli\] INFO \[org.xnio.nio\] XNIO NIO Implementation Version 3.3.6.Final-redhat-1
  
  \[jboss-cli\] INFO \[org.jboss.remoting\] JBoss Remoting version 4.0.18.Final-redhat-1
  
  \[jboss-cli\] INFO \[org.jboss.modules\] JBoss Modules version 1.5.1.Final-redhat-1
  
  \[jboss-cli\] WARN: can't find jboss-cli.xml. Using default configuration values.
  
  \[jboss-cli\] INFO \[org.xnio\] XNIO version 3.3.6.Final-redhat-1
  
  \[jboss-cli\] INFO \[org.xnio.nio\] XNIO NIO Implementation Version 3.3.6.Final-redhat-1
  
  \[jboss-cli\] INFO \[org.jboss.remoting\] JBoss Remoting version 4.0.18.Final-redhat-1
  
  \[jboss-cli\] ERROR \[org.jboss.as.cli.CommandContext\] WFLYCTL0216: Management resource '\[
  
  \[jboss-cli\] ("subsystem" =&gt; "datasources"),
  
  \[jboss-cli\] ("data-source" =&gt; "myoracleds2")
  
  \[jboss-cli\] \]' not found
  
  \[jboss-cli\] WFLYCTL0216: Management resource '\[
  
  \[jboss-cli\] ("subsystem" =&gt; "datasources"),
  
  \[jboss-cli\] ("data-source" =&gt; "myoracleds2")
  
  \[jboss-cli\] \]' not found
  
  \[jboss-cli\] Java Result: 1
  
  \[jboss-cli\] INFO \[org.jboss.modules\] JBoss Modules version 1.5.1.Final-redhat-1
  
  \[jboss-cli\] WARN: can't find jboss-cli.xml. Using default configuration values.
  
  \[jboss-cli\] INFO \[org.xnio\] XNIO version 3.3.6.Final-redhat-1
  
  \[jboss-cli\] INFO \[org.xnio.nio\] XNIO NIO Implementation Version 3.3.6.Final-redhat-1
  
  \[jboss-cli\] INFO \[org.jboss.remoting\] JBoss Remoting version 4.0.18.Final-redhat-1
  
  \[echo\] Datasource myoracleds2 successfully deployed
  
  \[echo\] Enabling Datasource myoracleds2
  
  \[jboss-cli\] INFO \[org.jboss.modules\] JBoss Modules version 1.5.1.Final-redhat-1
  
  \[jboss-cli\] WARN: can't find jboss-cli.xml. Using default configuration values.
  
  \[jboss-cli\] INFO \[org.xnio\] XNIO version 3.3.6.Final-redhat-1
  
  \[jboss-cli\] INFO \[org.xnio.nio\] XNIO NIO Implementation Version 3.3.6.Final-redhat-1
  
  \[jboss-cli\] INFO \[org.jboss.remoting\] JBoss Remoting version 4.0.18.Final-redhat-1
  
  \[jboss-cli\] INFO \[org.jboss.as.cli.CommandContext\] operation-requires-reload: true
  
  \[jboss-cli\] process-state: reload-required
  
  \[jboss-cli\] operation-requires-reload: true
  
  \[jboss-cli\] process-state: reload-required
  
  INFO Command completed.
  
  BUILD SUCCESS
  --------------------------------------------------------------------------------------------------------------------------------

###  {#section-28 .ListParagraph}

Fuse commands
-------------

Each Fuse command is listed in the following section with parameters and
properties used, as well as example output.

### install\_fuse

Install\_fuse command installs Jboss Fuse from a zip file to the
nominated location.

#### Command

  ----------------------------------------------------
  ConfigNOW install\_fuse &lt;env&gt; &lt;config&gt;
  ----------------------------------------------------

#### Parameters

  Property   Required   Description
  ---------- ---------- --------------------------------------------------------
  Env        Yes        Environment to use to pickup properties file from
  Config     Yes        Configuration file to read the installation properties

####  {#section-29 .ListParagraph}

#### Properties used

  Property               Required   Description
  ---------------------- ---------- --------------------------------------
  redhat.fuse.root.dir   Yes        JBoss Fuse home directory
  redhat.fuse.home       Yes        Jboss Fuse home directory
  redhat.fuse.zip        Yes        Location of the Jboss fuse installer

####  {#section-30 .ListParagraph}

#### Example configuration

  -----------------------------------------------------------------------

  redhat.fuse.root.dir=C:/jboss\_fuse
  
  redhat.fuse.home=\${redhat.fuse.root.dir}/jboss-fuse-6.2.1.redhat-084
  
  redhat.fuse.zip=C:/installers/jboss-fuse-full-6.2.1.redhat-084.zip

  -----------------------------------------------------------------------

#### Example output

  --------------------------------------------------------------------------------------------------------------------------------
  Os\_prompt &gt; ConfigNOW install\_fuse local fuse\_example
  
  running jython
  
  INFO =========================================================================
  
  INFO ConfigNOW 4.3
  
  INFO ConfigNOW command line version is available under open source licence and hence is available free for use up to 3
  
  environments.
  
  INFO If you are intending to use ConfigNOW for more than 3 environments, please get in touch with us via product@inte
  
  graltech.com.au.
  
  INFO =========================================================================
  
  1.8.0\_111
  
  INFO Loading configuration from file: config\\environments\\local\\fuse\_example.properties
  
  INFO WLST support: False
  
  INFO Running command custom\\commands\\ant\\fuse\_commands.xml as ant target in build file: custom\\commands\\ant\\fuse\_comma
  
  nds.xml
  
  install\_fuse:
  
  \[unzip\] Expanding: C:\\installers\\jboss-fuse-full-6.2.1.redhat-084.zip into C:\\jboss\_fuse
  
  \[echo\] JBoss Fuse installed successfully at C:/jboss\_fuse/jboss-fuse-6.2.1.redhat-084.
  
  INFO Command completed.
  
  BUILD SUCCESS
  --------------------------------------------------------------------------------------------------------------------------------

###  {#section-31 .ListParagraph}

### status\_fuse

status\_fuse command checks the status of the Jboss Fuse.

#### Command

  ---------------------------------------------------
  ConfigNOW status\_fuse &lt;env&gt; &lt;config&gt;
  ---------------------------------------------------

#### Parameters

  Property   Required   Description
  ---------- ---------- --------------------------------------------------------
  Env        Yes        Environment to use to pickup properties file from
  Config     Yes        Configuration file to read the installation properties

####  {#section-32 .ListParagraph}

#### Properties used

  Property                     Required   Description
  ---------------------------- ---------- ----------------------------------------------------
  redhat.fuse.admin.hostname   Yes        Hostname for connecting to Jboss fuse server
  redhat.fuse.admin.port       Yes        Port number to connect to Jboss Fuse server
  redhat.fuse.admin.user       Yes        Admin user to connect to Fuse management interface
  redhat.fuse.admin.password   Yes        Password for admin user

####  {#section-33 .ListParagraph}

#### Example configuration

  ----------------------------------------------------------------------------------------

  redhat.fuse.admin.password=redhat01\$
  
  redhat.fuse.admin.user=admin
  
  redhat.fuse.admin.hostname=localhost
  
  redhat.fuse.admin.port=8181
  
  redhat.fuse.admin.url=http://\${redhat.fuse.admin.hostname}:\${redhat.fuse.admin.port}

  ----------------------------------------------------------------------------------------

#### Example output

  --------------------------------------------------------------------------------------------------------------------------------
  Os\_prompt &gt; ConfigNOW status\_fuse local fuse\_example
  
  running jython
  
  INFO =========================================================================
  
  INFO ConfigNOW 4.3
  
  INFO ConfigNOW command line version is available under open source licence and hence is available free for use up to 3
  
  environments.
  
  INFO If you are intending to use ConfigNOW for more than 3 environments, please get in touch with us via product@inte
  
  graltech.com.au.
  
  INFO =========================================================================
  
  1.8.0\_111
  
  INFO Loading configuration from file: config\\environments\\local\\fuse\_example.properties
  
  INFO WLST support: False
  
  INFO Running command custom\\commands\\ant\\fuse\_commands.xml as ant target in build file: custom\\commands\\ant\\fuse\_comma
  
  nds.xml
  
  status\_fuse:
  
  \[echo\] Checking JBoss Fuse Status
  
  \[echo\] Server not running.
  
  INFO Command completed.
  
  BUILD SUCCESS
  --------------------------------------------------------------------------------------------------------------------------------

###  {#section-34 .ListParagraph}

### stop\_fuse

stop\_fuse command stops the Jboss Fuse server.

#### Command

  -------------------------------------------------
  ConfigNOW stop\_fuse &lt;env&gt; &lt;config&gt;
  -------------------------------------------------

#### Parameters

  Property   Required   Description
  ---------- ---------- --------------------------------------------------------
  Env        Yes        Environment to use to pickup properties file from
  Config     Yes        Configuration file to read the installation properties

####  {#section-35 .ListParagraph}

#### Properties used

  Property                     Required   Description
  ---------------------------- ---------- ----------------------------------------------------
  redhat.fuse.admin.hostname   Yes        Hostname for connecting to Jboss fuse server
  redhat.fuse.admin.port       Yes        Port number to connect to Jboss Fuse server
  redhat.fuse.admin.user       Yes        Admin user to connect to Fuse management interface
  redhat.fuse.admin.password   Yes        Password for admin user

####  {#section-36 .ListParagraph}

#### Example configuration

  ----------------------------------------------------------------------------------------

  redhat.fuse.admin.password=redhat01\$
  
  redhat.fuse.admin.user=admin
  
  redhat.fuse.admin.hostname=localhost
  
  redhat.fuse.admin.port=8181
  
  redhat.fuse.admin.url=http://\${redhat.fuse.admin.hostname}:\${redhat.fuse.admin.port}

  ----------------------------------------------------------------------------------------

#### Example output

  --------------------------------------------------------------------------------------------------------------------------------
  Os\_prompt &gt; ConfigNOW stop\_fuse local fuse\_example
  
  running jython
  
  INFO =========================================================================
  
  INFO ConfigNOW 4.3
  
  INFO ConfigNOW command line version is available under open source licence and hence is available free for use up to 3
  
  environments.
  
  INFO If you are intending to use ConfigNOW for more than 3 environments, please get in touch with us via product@inte
  
  graltech.com.au.
  
  INFO =========================================================================
  
  1.8.0\_111
  
  INFO Loading configuration from file: config\\environments\\local\\fuse\_example.properties
  
  INFO WLST support: False
  
  INFO Running command custom\\commands\\ant\\fuse\_commands.xml as ant target in build file: custom\\commands\\ant\\fuse\_comma
  
  nds.xml
  
  stop\_fuse:
  
  \[echo\] ---------------------------------------
  
  \[echo\] =========== Stopping JBoss Fuse ===========
  
  \[echo\] ---------------------------------------
  
  \[echo\] Executing JBoss Fuse Stop Script...
  
  \[exec\] karaf.bat: Ignoring predefined value for KARAF\_HOME
  
  \[exec\] Java HotSpot(TM) 64-Bit Server VM warning: ignoring option PermSize=128M; support was removed in 8.0
  
  \[exec\] Java HotSpot(TM) 64-Bit Server VM warning: ignoring option MaxPermSize=256M; support was removed in 8.0
  
  \[echo\] Server successfully shut down.
  
  INFO Command completed.
  
  BUILD SUCCESS
  --------------------------------------------------------------------------------------------------------------------------------

###  {#section-37 .ListParagraph}

### start\_karaf\_session

start\_karaf\_session command starts a Karaf session for the given Jboss
Fuse server.

#### Command

  ------------------------------------------------------------
  ConfigNOW start\_karaf\_session &lt;env&gt; &lt;config&gt;
  ------------------------------------------------------------

#### Parameters

  Property   Required   Description
  ---------- ---------- --------------------------------------------------------
  Env        Yes        Environment to use to pickup properties file from
  Config     Yes        Configuration file to read the installation properties

####  {#section-38 .ListParagraph}

#### Properties used

  Property                     Required   Description
  ---------------------------- ---------- ----------------------------------------------------
  redhat.fuse.admin.hostname   Yes        Hostname for connecting to Jboss fuse server
  redhat.fuse.admin.port       Yes        Port number to connect to Jboss Fuse server
  redhat.fuse.admin.user       Yes        Admin user to connect to Fuse management interface
  redhat.fuse.admin.password   Yes        Password for admin user

####  {#section-39 .ListParagraph}

#### Example configuration

  ----------------------------------------------------------------------------------------

  redhat.fuse.admin.password=redhat01\$
  
  redhat.fuse.admin.user=admin
  
  redhat.fuse.admin.hostname=localhost
  
  redhat.fuse.admin.port=8181
  
  redhat.fuse.admin.url=http://\${redhat.fuse.admin.hostname}:\${redhat.fuse.admin.port}

  ----------------------------------------------------------------------------------------

#### Example output

  --------------------------------------------------------------------------------------------------------------------------------
  Os\_prompt &gt; ConfigNOW start\_karaf\_session local fuse\_example
  
  running jython
  
  INFO =========================================================================
  
  INFO ConfigNOW 4.3
  
  INFO ConfigNOW command line version is available under open source licence and hence is available free for use up to 3
  
  environments.
  
  INFO If you are intending to use ConfigNOW for more than 3 environments, please get in touch with us via product@inte
  
  graltech.com.au.
  
  INFO =========================================================================
  
  1.8.0\_111
  
  INFO Loading configuration from file: config\\environments\\local\\fuse\_example.properties
  
  INFO WLST support: False
  
  INFO Running command custom\\commands\\ant\\fuse\_commands.xml as ant target in build file: custom\\commands\\ant\\fuse\_comma
  
  nds.xml
  
  start\_karaf\_session:
  
  INFO Command completed.
  
  BUILD SUCCESS
  --------------------------------------------------------------------------------------------------------------------------------

###  {#section-40 .ListParagraph}

### deploy\_fuse\_app

deploy\_fuse\_app command deploys the given application to the nominated
Jboss Fuse server.

#### Command

  --------------------------------------------------------
  ConfigNOW deploy\_fuse\_app &lt;env&gt; &lt;config&gt;
  --------------------------------------------------------

#### Parameters

  Property   Required   Description
  ---------- ---------- --------------------------------------------------------
  Env        Yes        Environment to use to pickup properties file from
  Config     Yes        Configuration file to read the installation properties

####  {#section-41 .ListParagraph}

#### Properties used

  Property                                 Required   Description
  ---------------------------------------- ---------- ----------------------------------------------------
  redhat.fuse.admin.hostname               Yes        Hostname for connecting to Jboss fuse server
  redhat.fuse.admin.port                   Yes        Port number to connect to Jboss Fuse server
  redhat.fuse.admin.user                   Yes        Admin user to connect to Fuse management interface
  redhat.fuse.admin.password               Yes        Password for admin user
  redhat.fuse.appdeployment.filename       Yes        Deployment filename
  redhat.fuse.appdeployment.war.location   Yes        Location of the deployment file

####  {#section-42 .ListParagraph}

#### Example configuration

  ----------------------------------------------------------------------------------------

  redhat.fuse.admin.password=redhat01\$
  
  redhat.fuse.admin.user=admin
  
  redhat.fuse.admin.hostname=localhost
  
  redhat.fuse.admin.port=8181
  
  redhat.fuse.admin.url=http://\${redhat.fuse.admin.hostname}:\${redhat.fuse.admin.port}
  
  redhat.fuse.appdeployment.war.location=../../resources/examples
  
  redhat.fuse.appdeployment.filename=sample.war
  
  redhat.fuse.appdeployment.name=sample

  ----------------------------------------------------------------------------------------

#### Example output

  --------------------------------------------------------------------------------------------------------------------------------
  Os\_prompt &gt; ConfigNOW deploy\_fuse\_app local fuse\_example
  
  running jython
  
  INFO =========================================================================
  
  INFO ConfigNOW 4.3
  
  INFO ConfigNOW command line version is available under open source licence and hence is available free for use up to 3
  
  environments.
  
  INFO If you are intending to use ConfigNOW for more than 3 environments, please get in touch with us via product@inte
  
  graltech.com.au.
  
  INFO =========================================================================
  
  1.8.0\_111
  
  INFO Loading configuration from file: config\\environments\\local\\fuse\_example.properties
  
  INFO WLST support: False
  
  INFO Running command custom\\commands\\ant\\fuse\_commands.xml as ant target in build file: custom\\commands\\ant\\fuse\_comma
  
  nds.xml
  
  deploy\_fuse\_app:
  
  \[echo\] Deploying sample.war: C:/jboss\_fuse/jboss-fuse-6.2.1.redhat-084/standalone/deployments
  
  \[copy\] Copying 1 file to C:\\jboss\_fuse\\jboss-fuse-6.2.1.redhat-084\\deploy
  
  \[copy\] Copying C:\\work\\ConfigNOW-4.3\_new\\custom\\resources\\examples\\sample.war to C:\\jboss\_fuse\\jboss
  
  -fuse-6.2.1.redhat-084\\deploy\\sample.war
  
  \[echo\] sample deployed.
  
  INFO Command completed.
  
  BUILD SUCCESS
  --------------------------------------------------------------------------------------------------------------------------------

###  {#section-43 .ListParagraph}

### undeploy\_fuse\_app

undeploy\_fuse\_app command undeploys the given application from the
nominated Jboss Fuse server.

#### Command

  ----------------------------------------------------------
  ConfigNOW undeploy\_fuse\_app &lt;env&gt; &lt;config&gt;
  ----------------------------------------------------------

#### Parameters

  Property   Required   Description
  ---------- ---------- --------------------------------------------------------
  Env        Yes        Environment to use to pickup properties file from
  Config     Yes        Configuration file to read the installation properties

####  {#section-44 .ListParagraph}

#### Properties used

  Property                         Required   Description
  -------------------------------- ---------- ----------------------------------------------------
  redhat.fuse.admin.hostname       Yes        Hostname for connecting to Jboss fuse server
  redhat.fuse.admin.port           Yes        Port number to connect to Jboss Fuse server
  redhat.fuse.admin.user           Yes        Admin user to connect to Fuse management interface
  redhat.fuse.admin.password       Yes        Password for admin user
  redhat.fuse.appdeployment.name   Yes        Deployment name that need to be undeployed

####  {#section-45 .ListParagraph}

#### Example configuration

  ----------------------------------------------------------------------------------------

  redhat.fuse.admin.password=redhat01\$
  
  redhat.fuse.admin.user=admin
  
  redhat.fuse.admin.hostname=localhost
  
  redhat.fuse.admin.port=8181
  
  redhat.fuse.admin.url=http://\${redhat.fuse.admin.hostname}:\${redhat.fuse.admin.port}
  
  redhat.fuse.appdeployment.war.location=../../resources/examples
  
  redhat.fuse.appdeployment.filename=sample.war
  
  redhat.fuse.appdeployment.name=sample

  ----------------------------------------------------------------------------------------

#### Example output

  --------------------------------------------------------------------------------------------------------------------------------
  Os\_prompt &gt; ConfigNOW undeploy\_fuse\_app local fuse\_example
  
  running jython
  
  INFO =========================================================================
  
  INFO ConfigNOW 4.3
  
  INFO ConfigNOW command line version is available under open source licence and hence is available free for use up to 3
  
  environments.
  
  INFO If you are intending to use ConfigNOW for more than 3 environments, please get in touch with us via product@inte
  
  graltech.com.au.
  
  INFO =========================================================================
  
  1.8.0\_111
  
  INFO Loading configuration from file: config\\environments\\local\\fuse\_example.properties
  
  INFO WLST support: False
  
  INFO Running command custom\\commands\\ant\\fuse\_commands.xml as ant target in build file: custom\\commands\\ant\\fuse\_comma
  
  nds.xml
  
  undeploy\_fuse\_app:
  
  \[delete\] Deleting: C:\\jboss\_fuse\\jboss-fuse-6.2.1.redhat-084\\deploy\\sample.war
  
  \[echo\] sample removed.
  
  INFO Command completed.
  
  BUILD SUCCESS
  --------------------------------------------------------------------------------------------------------------------------------

### start\_fuse

start\_fuse command starts the Jboss Fuse server.

#### Command

  --------------------------------------------------
  ConfigNOW start\_fuse &lt;env&gt; &lt;config&gt;
  --------------------------------------------------

#### Parameters

  Property   Required   Description
  ---------- ---------- --------------------------------------------------------
  Env        Yes        Environment to use to pickup properties file from
  Config     Yes        Configuration file to read the installation properties

####  {#section-46 .ListParagraph}

#### Properties used

  Property                     Required   Description
  ---------------------------- ---------- ----------------------------------------------------
  redhat.fuse.admin.hostname   Yes        Hostname for connecting to Jboss fuse server
  redhat.fuse.admin.port       Yes        Port number to connect to Jboss Fuse server
  redhat.fuse.admin.user       Yes        Admin user to connect to Fuse management interface
  redhat.fuse.admin.password   Yes        Password for admin user

####  {#section-47 .ListParagraph}

#### Example configuration

  ----------------------------------------------------------------------------------------

  redhat.fuse.admin.password=redhat01\$
  
  redhat.fuse.admin.user=admin
  
  redhat.fuse.admin.hostname=localhost
  
  redhat.fuse.admin.port=8181
  
  redhat.fuse.admin.url=http://\${redhat.fuse.admin.hostname}:\${redhat.fuse.admin.port}

  ----------------------------------------------------------------------------------------

#### Example output

  --------------------------------------------------------------------------------------------------------------------------------
  Os\_prompt &gt; ConfigNOW start\_fuse local fuse\_example
  
  running jython
  
  INFO =========================================================================
  
  INFO ConfigNOW 4.3
  
  INFO ConfigNOW command line version is available under open source licence and hence is available free for use up to 3
  
  environments.
  
  INFO If you are intending to use ConfigNOW for more than 3 environments, please get in touch with us via product@inte
  
  graltech.com.au.
  
  INFO =========================================================================
  
  1.8.0\_111
  
  INFO Loading configuration from file: config\\environments\\local\\fuse\_example.properties
  
  INFO WLST support: False
  
  INFO Running command custom\\commands\\ant\\fuse\_commands.xml as ant target in build file: custom\\commands\\ant\\fuse\_comma
  
  nds.xml
  
  start\_fuse:
  
  \[echo\] ---------------------------------------
  
  \[echo\] =========== Starting JBoss Fuse ===========
  
  \[echo\] ---------------------------------------
  
  \[echo\] Executing JBoss Fuse Start Script...
  
  \[echo\] Server started successfully
  
  INFO Command completed.
  
  BUILD SUCCESS
  --------------------------------------------------------------------------------------------------------------------------------

###  {#section-48 .ListParagraph}

Active MQ commands
------------------

Each Active MQ command is listed in the following section with
parameters and properties used, as well as example output.

### install\_activemq

install\_activemq command installs Active MQ from a zip file to the
nominated location.

#### Command

  --------------------------------------------------------
  ConfigNOW install\_activemq &lt;env&gt; &lt;config&gt;
  --------------------------------------------------------

#### Parameters

  Property   Required   Description
  ---------- ---------- --------------------------------------------------------
  Env        Yes        Environment to use to pickup properties file from
  Config     Yes        Configuration file to read the installation properties

####  {#section-49 .ListParagraph}

#### Properties used

  Property              Required   Description
  --------------------- ---------- --------------------------
  redhat.amq.root.dir   Yes        Active MQ root directory
  redhat.amq.home       Yes        Active MQ home directory
  redhat.amq.zip        Yes        Active MQ zip installer

####  {#section-50 .ListParagraph}

#### Example configuration

  ---------------------------------------------------------------------
  redhat.amq.root.dir=C:/TEST/AMQ
  
  redhat.amq.home=\${redhat.amq.root.dir}/jboss-a-mq-6.2.0.redhat-133
  
  redhat.amq.zip=C:/installers/jboss-a-mq-6.2.0.redhat-133.zip

  ---------------------------------------------------------------------

#### Example output

  --------------------------------------------------------------------------------------------------------------------------------
  os\_prompt&gt; ConfigNOW install\_activemq local amq\_example
  
  running jython
  
  INFO =====================================================================
  
  INFO ConfigNOW 4.3
  
  INFO ConfigNOW command line version is available under open source licence and hence is available free for use up to 3
  
  environments.
  
  INFO If you are intending to use ConfigNOW for more than 3 environments, please get in touch with us via product@inte
  
  graltech.com.au.
  
  INFO =========================================================================
  
  1.8.0\_111
  
  INFO Loading configuration from file: config\\environments\\local\\amq\_example.properties
  
  INFO WLST support: False
  
  INFO Running command custom\\commands\\ant\\amq\_commands.xml as ant target in build file: custom\\commands\\ant\\amq\_command
  
  s.xml
  
  install\_activemq:
  
  \[unzip\] Expanding: C:\\installers\\jboss-a-mq-6.2.0.redhat-133.zip into C:\\TEST\\AMQ
  
  \[echo\] ActiveMQ installed successfully at C:/TEST/AMQ
  
  INFO Command completed.
  
  BUILD SUCCESS
  --------------------------------------------------------------------------------------------------------------------------------

### start\_amq

start\_amq command starts a given Active MQ instance.

#### Command

  -------------------------------------------------
  ConfigNOW start\_amq &lt;env&gt; &lt;config&gt;
  -------------------------------------------------

#### Parameters

  Property   Required   Description
  ---------- ---------- --------------------------------------------------------
  Env        Yes        Environment to use to pickup properties file from
  Config     Yes        Configuration file to read the installation properties

####  {#section-51 .ListParagraph}

#### Properties used

  Property                    Required   Description
  --------------------------- ---------- -------------------------------------------
  redhat.amq.root.dir         Yes        Active MQ root directory
  redhat.amq.home             Yes        Active MQ home directory
  redhat.amq.admin.hostname   Yes        Hostname where Active MQ lives
  redhat.amq.admin.port       Yes        Port number on which Active MQ listens
  redhat.amq.admin.user       Yes        Admin user to connect to Active MQ server
  redhat.amq.admin.password   Yes        Password for Active MQ admin user

####  {#section-52 .ListParagraph}

#### Example configuration

  ---------------------------------------------------------------------
  redhat.amq.root.dir=C:/TEST/AMQ
  
  redhat.amq.home=\${redhat.amq.root.dir}/jboss-a-mq-6.2.0.redhat-133
  
  redhat.amq.admin.user=admin
  
  redhat.amq.admin.password=@dmin123
  
  redhat.amq.admin.hostname=localhost
  
  redhat.amq.admin.port=8181

  ---------------------------------------------------------------------

#### Example output

  --------------------------------------------------------------------------------------------------------------------------------
  Os\_prompt &gt; ConfigNOW start\_amq local amq\_example
  
  running jython
  
  INFO =========================================================================
  
  INFO ConfigNOW 4.3
  
  INFO ConfigNOW command line version is available under open source licence and hence is available free for use up to 3
  
  environments.
  
  INFO If you are intending to use ConfigNOW for more than 3 environments, please get in touch with us via product@inte
  
  graltech.com.au.
  
  INFO =========================================================================
  
  1.8.0\_111
  
  INFO Loading configuration from file: config\\environments\\local\\amq\_example.properties
  
  INFO WLST support: False
  
  INFO Running command custom\\commands\\ant\\amq\_commands.xml as ant target in build file: custom\\commands\\ant\\amq\_command
  
  s.xml
  
  start\_amq:
  
  \[echo\] ---------------------------------------
  
  \[echo\] - starting Active MQ
  
  \[echo\] ---------------------------------------
  
  \[echo\] ActiveMQ server started successfully
  
  INFO Command completed.
  
  BUILD SUCCESS
  --------------------------------------------------------------------------------------------------------------------------------

### stop\_amq

stop\_amq command stops a given Active MQ instance.

#### Command

  ------------------------------------------------
  ConfigNOW stop\_amq &lt;env&gt; &lt;config&gt;
  ------------------------------------------------

#### Parameters

  Property   Required   Description
  ---------- ---------- --------------------------------------------------------
  Env        Yes        Environment to use to pickup properties file from
  Config     Yes        Configuration file to read the installation properties

####  {#section-53 .ListParagraph}

#### Properties used

  Property                    Required   Description
  --------------------------- ---------- -------------------------------------------
  redhat.amq.root.dir         Yes        Active MQ root directory
  redhat.amq.home             Yes        Active MQ home directory
  redhat.amq.admin.hostname   Yes        Hostname where Active MQ lives
  redhat.amq.admin.port       Yes        Port number on which Active MQ listens
  redhat.amq.admin.user       Yes        Admin user to connect to Active MQ server
  redhat.amq.admin.password   Yes        Password for Active MQ admin user

####  {#section-54 .ListParagraph}

#### Example configuration

  ---------------------------------------------------------------------
  redhat.amq.root.dir=C:/TEST/AMQ
  
  redhat.amq.home=\${redhat.amq.root.dir}/jboss-a-mq-6.2.0.redhat-133
  
  redhat.amq.admin.user=admin
  
  redhat.amq.admin.password=@dmin123
  
  redhat.amq.admin.hostname=localhost
  
  redhat.amq.admin.port=8181

  ---------------------------------------------------------------------

#### Example output

  --------------------------------------------------------------------------------------------------------------------------------
  Os\_prompt &gt; ConfigNOW stop\_amq local amq\_example
  
  running jython
  
  INFO =========================================================================
  
  INFO ConfigNOW 4.3
  
  INFO ConfigNOW command line version is available under open source licence and hence is available free for use up to 3
  
  environments.
  
  INFO If you are intending to use ConfigNOW for more than 3 environments, please get in touch with us via product@inte
  
  graltech.com.au.
  
  INFO =========================================================================
  
  1.8.0\_111
  
  INFO Loading configuration from file: config\\environments\\local\\amq\_example.properties
  
  INFO WLST support: False
  
  INFO Running command custom\\commands\\ant\\amq\_commands.xml as ant target in build file: custom\\commands\\ant\\amq\_command
  
  s.xml
  
  stop\_amq:
  
  \[echo\] ---------------------------------------
  
  \[echo\] =========== Stopping Active MQ ===========
  
  \[echo\] ---------------------------------------
  
  \[exec\] karaf.bat: Ignoring predefined value for KARAF\_HOME
  
  \[exec\] Java HotSpot(TM) 64-Bit Server VM warning: ignoring option MaxPermSize=128M; support was removed in 8.0
  
  \[echo\] Server successfully shut down.
  
  INFO Command completed.
  
  BUILD SUCCESS
  --------------------------------------------------------------------------------------------------------------------------------

Tomcat Commands
---------------

Each Tomcat command is listed in the following section with parameters
and properties used, as well as example output.

### install\_tomcat

install\_tomcat command installs Tomcat from a zip file to the nominated
location.

#### Command

  ------------------------------------------------------
  ConfigNOW install\_tomcat &lt;env&gt; &lt;config&gt;
  ------------------------------------------------------

#### Parameters

  Property   Required   Description
  ---------- ---------- --------------------------------------------------------
  Env        Yes        Environment to use to pickup properties file from
  Config     Yes        Configuration file to read the installation properties

####  {#section-55 .ListParagraph}

#### Properties used

  Property             Required   Description
  -------------------- ---------- ----------------------------------
  apache.tomcat.home   Yes        Tomcat home directory
  apache.tomcat.zip    Yes        Location of Tomcat zip installer

####  {#section-56 .ListParagraph}

#### Example configuration

  -------------------------------------------------------------------------
  apache.tomcat.zip=C:/installers/apache-tomcat-9.0.0.M9.zip
  
  apache.tomcat.home=C:/test/apache-tomcat-9.0.0.M9
  
  apache.tomcat.bin.dir=\${apache.tomcat.home}/apache-tomcat-9.0.0.M9/bin
  
  apache.tomcat.lib.dir=\${apache.tomcat.home}/apache-tomcat-9.0.0.M9/lib

  -------------------------------------------------------------------------

#### Example output

  --------------------------------------------------------------------------------------------------------------------------------
  os\_prompt&gt; ConfigNOW install\_tomcat local tomcat\_example
  
  running jython
  
  INFO =========================================================================
  
  INFO ConfigNOW 4.3
  
  INFO ConfigNOW command line version is available under open source licence and hence is available free for use up to 3
  
  environments.
  
  INFO If you are intending to use ConfigNOW for more than 3 environments, please get in touch with us via product@inte
  
  graltech.com.au.
  
  INFO =========================================================================
  
  1.8.0\_111
  
  INFO Loading configuration from file: config\\environments\\local\\tomcat\_example.properties
  
  INFO WLST support: False
  
  INFO Running command custom\\commands\\ant\\tomcat\_commands.xml as ant target in build file: custom\\commands\\ant\\tomcat\_c
  
  ommands.xml
  
  install\_tomcat:
  
  \[unzip\] Expanding: C:\\installers\\apache-tomcat-9.0.0.M9.zip into C:\\test\\apache-tomcat-9.0.0.M9
  
  \[echo\] Tomcat installed successfully at C:/test/apache-tomcat-9.0.0.M9
  
  INFO Command completed.
  
  BUILD SUCCESS
  --------------------------------------------------------------------------------------------------------------------------------
  --------------------------------------------------------------------------------------------------------------------------------

### start\_tomcat

start\_tomcat command starts the given Tomcat server.

#### Command

  ----------------------------------------------------
  ConfigNOW start\_tomcat &lt;env&gt; &lt;config&gt;
  ----------------------------------------------------

#### Parameters

  Property   Required   Description
  ---------- ---------- --------------------------------------------------------
  Env        Yes        Environment to use to pickup properties file from
  Config     Yes        Configuration file to read the installation properties

####  {#section-57 .ListParagraph}

#### Properties used

  Property                       Required   Description
  ------------------------------ ---------- ------------------------------------------------------------
  apache.tomcat.home             Yes        Tomcat home directory
  apache.tomcat.admin.hostname   Yes        Hostname where Tomcat server is running
  apache.tomcat.admin.port       Yes        Port on which Tomcat is listening for management requests.

####  {#section-58 .ListParagraph}

#### Example configuration

  ---------------------------------------------------
  apache.tomcat.home=C:/test/apache-tomcat-9.0.0.M9
  
  apache.tomcat.admin.user=admin
  
  apache.tomcat.admin.password=tomcat
  
  apache.tomcat.admin.hostname=localhost
  
  apache.tomcat.admin.port=8080

  ---------------------------------------------------

#### Example output

  --------------------------------------------------------------------------------------------------------------------------------
  Os\_prompt &gt;ConfigNOW start\_tomcat local tomcat\_example
  
  running jython
  
  INFO =========================================================================
  
  INFO ConfigNOW 4.3
  
  INFO ConfigNOW command line version is available under open source licence and hence is available free for use up to 3
  
  environments.
  
  INFO If you are intending to use ConfigNOW for more than 3 environments, please get in touch with us via product@inte
  
  graltech.com.au.
  
  INFO =========================================================================
  
  1.8.0\_111
  
  INFO Loading configuration from file: config\\environments\\local\\tomcat\_example.properties
  
  INFO WLST support: False
  
  INFO Running command custom\\commands\\ant\\tomcat\_commands.xml as ant target in build file: custom\\commands\\ant\\tomcat\_c
  
  ommands.xml
  
  start\_tomcat:
  
  \[echo\] ---------------------------------------
  
  \[echo\] - starting tomcat
  
  \[echo\] ---------------------------------------
  
  \[echo\] server started successfully
  
  INFO Command completed.
  
  BUILD SUCCESS
  --------------------------------------------------------------------------------------------------------------------------------
  --------------------------------------------------------------------------------------------------------------------------------

### stop\_tomcat

stop\_tomcat command stops the given Tomcat server.

#### Command

  ---------------------------------------------------
  ConfigNOW stop\_tomcat &lt;env&gt; &lt;config&gt;
  ---------------------------------------------------

#### Parameters

  Property   Required   Description
  ---------- ---------- --------------------------------------------------------
  Env        Yes        Environment to use to pickup properties file from
  Config     Yes        Configuration file to read the installation properties

####  {#section-59 .ListParagraph}

#### Properties used

  Property                       Required   Description
  ------------------------------ ---------- ------------------------------------------------------------
  apache.tomcat.home             Yes        Tomcat home directory
  apache.tomcat.admin.hostname   Yes        Hostname where Tomcat server is running
  apache.tomcat.admin.port       Yes        Port on which Tomcat is listening for management requests.
  apache.tomcat.admin.user       Yes        Admin user to connect to Tomcat server
  apache.tomcat.admin.password   Yes        Password for Admin user to connect to Tomcat server

####  {#section-60 .ListParagraph}

#### Example configuration

  ---------------------------------------------------
  apache.tomcat.home=C:/test/apache-tomcat-9.0.0.M9
  
  apache.tomcat.admin.user=admin
  
  apache.tomcat.admin.password=tomcat
  
  apache.tomcat.admin.hostname=localhost
  
  apache.tomcat.admin.port=8080

  ---------------------------------------------------

#### Example output

  --------------------------------------------------------------------------------------------------------------------------------
  Os\_prompt &gt; ConfigNOW stop\_tomcat local tomcat\_example
  
  running jython
  
  INFO =========================================================================
  
  INFO ConfigNOW 4.3
  
  INFO ConfigNOW command line version is available under open source licence and hence is available free for use up to 3
  
  environments.
  
  INFO If you are intending to use ConfigNOW for more than 3 environments, please get in touch with us via product@inte
  
  graltech.com.au.
  
  INFO =========================================================================
  
  1.8.0\_111
  
  INFO Loading configuration from file: config\\environments\\local\\tomcat\_example.properties
  
  INFO WLST support: False
  
  INFO Running command custom\\commands\\ant\\tomcat\_commands.xml as ant target in build file: custom\\commands\\ant\\tomcat\_c
  
  ommands.xml
  
  stop\_tomcat:
  
  \[echo\] ---------------------------------------
  
  \[echo\] - stopping tomcat
  
  \[echo\] ---------------------------------------
  
  \[echo\] server stopped successfully
  
  INFO Command completed.
  
  BUILD SUCCESS
  --------------------------------------------------------------------------------------------------------------------------------

### add\_tomcat\_user

add\_tomcat\_user command adds a management user to the given Tomcat
server.

#### Command

  --------------------------------------------------------
  ConfigNOW add\_tomcat\_user &lt;env&gt; &lt;config&gt;
  --------------------------------------------------------

#### Parameters

  Property   Required   Description
  ---------- ---------- ------------------------------------------------------------
  Env        Yes        Environment to use to pickup properties file from
  Config     Yes        Configuration file to read the Tomcat installation details

####  {#section-61 .ListParagraph}

#### Properties used

  Property                       Required   Description
  ------------------------------ ---------- -----------------------------------------------------
  apache.tomcat.home             Yes        Tomcat home directory
  apache.tomcat.admin.user       Yes        Admin user to connect to Tomcat server
  apache.tomcat.admin.password   Yes        Password for Admin user to connect to Tomcat server

####  {#section-62 .ListParagraph}

#### Example configuration

  ---------------------------------------------------
  apache.tomcat.home=C:/test/apache-tomcat-9.0.0.M9
  
  apache.tomcat.admin.user=admin
  
  apache.tomcat.admin.password=tomcat
  
  apache.tomcat.admin.hostname=localhost
  
  apache.tomcat.admin.port=8080

  ---------------------------------------------------

#### Example output

  --------------------------------------------------------------------------------------------------------------------------------
  Os\_prompt &gt; ConfigNOW add\_tomcat\_user local tomcat\_example
  
  running jython
  
  INFO =========================================================================
  
  INFO ConfigNOW 4.3
  
  INFO ConfigNOW command line version is available under open source licence and hence is available free for use up to 3
  
  environments.
  
  INFO If you are intending to use ConfigNOW for more than 3 environments, please get in touch with us via product@inte
  
  graltech.com.au.
  
  INFO =========================================================================
  
  1.8.0\_111
  
  INFO Loading configuration from file: config\\environments\\local\\tomcat\_example.properties
  
  INFO WLST support: False
  
  INFO Running command custom\\commands\\ant\\tomcat\_commands.xml as ant target in build file: custom\\commands\\ant\\tomcat\_c
  
  ommands.xml
  
  add\_tomcat\_user:
  
  \[echo\] ---------------------------------------
  
  \[echo\] -Creating Admin User for Tomcat
  
  \[echo\] ---------------------------------------
  
  INFO Command completed.
  
  BUILD SUCCESS
  --------------------------------------------------------------------------------------------------------------------------------

### deploy\_tomcat\_app

deploy\_tomcat\_app command deploys the given application to the Tomcat
server.

#### Command

  ----------------------------------------------------------
  ConfigNOW deploy\_tomcat\_app &lt;env&gt; &lt;config&gt;
  ----------------------------------------------------------

#### Parameters

  Property   Required   Description
  ---------- ---------- ------------------------------------------------------------
  Env        Yes        Environment to use to pickup properties file from
  Config     Yes        Configuration file to read the Tomcat installation details

####  {#section-63 .ListParagraph}

#### Properties used

  Property                                   Required   Description
  ------------------------------------------ ---------- -----------------------------------------------------
  apache.tomcat.home                         Yes        Tomcat home directory
  apache.tomcat.admin.user                   Yes        Admin user to connect to Tomcat server
  apache.tomcat.admin.password               Yes        Password for Admin user to connect to Tomcat server
  apache.tomcat.appdeployment.path           Yes        Context path for the application to be deployed
  apache.tomcat.appdeployment.war.location   Yes        Location of the deployment war file
  apache.tomcat.admin.url                    Yes        URL for Tomcat management interface

####  {#section-64 .ListParagraph}

#### Example configuration

  ------------------------------------------------------------------------------------------------------------------------
  apache.tomcat.home=C:/test/apache-tomcat-9.0.0.M9
  
  apache.tomcat.admin.user=admin
  
  apache.tomcat.admin.password=tomcat
  
  apache.tomcat.admin.hostname=localhost
  
  apache.tomcat.admin.port=8080

  apache.tomcat.appdeployment.path=/exampleapp
  
  apache.tomcat.appdeployment.war.location=C:/work/confignow\_tomcat\_POC/ConfigNOW/custom/resources/examples/sample.war
  
  apache.tomcat.admin.url= http://\${apache.tomcat.admin.hostname}:\${apache.tomcat.admin.port}/manager/text

  ------------------------------------------------------------------------------------------------------------------------

#### Example output

  --------------------------------------------------------------------------------------------------------------------------------
  Os\_prompt &gt; ConfigNOW deploy\_tomcat\_app local tomcat\_example
  
  running jython
  
  INFO =========================================================================
  
  INFO ConfigNOW 4.3
  
  INFO ConfigNOW command line version is available under open source licence and hence is available free for use up to 3
  
  environments.
  
  INFO If you are intending to use ConfigNOW for more than 3 environments, please get in touch with us via product@inte
  
  graltech.com.au.
  
  INFO =========================================================================
  
  1.8.0\_111
  
  INFO Loading configuration from file: config\\environments\\local\\tomcat\_example.properties
  
  INFO WLST support: False
  
  INFO Running command custom\\commands\\ant\\tomcat\_commands.xml as ant target in build file: custom\\commands\\ant\\tomcat\_c
  
  ommands.xml
  
  deploy\_tomcat\_app:
  
  \[deploy\] OK - Deployed application at context path /exampleapp
  
  INFO OK - Deployed application at context path /exampleapp
  
  INFO Command completed.
  
  BUILD SUCCESS
  --------------------------------------------------------------------------------------------------------------------------------
  --------------------------------------------------------------------------------------------------------------------------------

### undeploy\_tomcat\_app

undeploy\_tomcat\_app command undeploys the given application from the
Tomcat server.

#### Command

  ------------------------------------------------------------
  ConfigNOW undeploy\_tomcat\_app &lt;env&gt; &lt;config&gt;
  ------------------------------------------------------------

#### Parameters

  Property   Required   Description
  ---------- ---------- ------------------------------------------------------------
  Env        Yes        Environment to use to pickup properties file from
  Config     Yes        Configuration file to read the Tomcat installation details

####  {#section-65 .ListParagraph}

#### Properties used

  Property                                   Required   Description
  ------------------------------------------ ---------- -----------------------------------------------------
  apache.tomcat.home                         Yes        Tomcat home directory
  apache.tomcat.admin.user                   Yes        Admin user to connect to Tomcat server
  apache.tomcat.admin.password               Yes        Password for Admin user to connect to Tomcat server
  apache.tomcat.appdeployment.path           Yes        Context path for the application to be deployed
  apache.tomcat.appdeployment.war.location   Yes        Location of the deployment war file
  apache.tomcat.admin.url                    Yes        URL for Tomcat management interface

####  {#section-66 .ListParagraph}

#### Example configuration

  ------------------------------------------------------------------------------------------------------------------------
  apache.tomcat.home=C:/test/apache-tomcat-9.0.0.M9
  
  apache.tomcat.admin.user=admin
  
  apache.tomcat.admin.password=tomcat
  
  apache.tomcat.admin.hostname=localhost
  
  apache.tomcat.admin.port=8080

  apache.tomcat.appdeployment.path=/exampleapp
  
  apache.tomcat.appdeployment.war.location=C:/work/confignow\_tomcat\_POC/ConfigNOW/custom/resources/examples/sample.war
  
  apache.tomcat.admin.url= http://\${apache.tomcat.admin.hostname}:\${apache.tomcat.admin.port}/manager/text

  ------------------------------------------------------------------------------------------------------------------------

#### Example output

  --------------------------------------------------------------------------------------------------------------------------------
  Os\_prompt &gt; ConfigNOW undeploy\_tomcat\_app local tomcat\_example
  
  running jython
  
  INFO =========================================================================
  
  INFO ConfigNOW 4.3
  
  INFO ConfigNOW command line version is available under open source licence and hence is available free for use up to 3
  
  environments.
  
  INFO If you are intending to use ConfigNOW for more than 3 environments, please get in touch with us via product@inte
  
  graltech.com.au.
  
  INFO =========================================================================
  
  1.8.0\_111
  
  INFO Loading configuration from file: config\\environments\\local\\tomcat\_example.properties
  
  INFO WLST support: False
  
  INFO Running command custom\\commands\\ant\\tomcat\_commands.xml as ant target in build file: custom\\commands\\ant\\tomcat\_c
  
  ommands.xml
  
  undeploy\_tomcat\_app:
  
  \[undeploy\] OK - Undeployed application at context path /exampleapp
  
  INFO OK - Undeployed application at context path /exampleapp
  
  INFO Command completed.
  
  BUILD SUCCESS
  --------------------------------------------------------------------------------------------------------------------------------

### reload\_tomcat\_app

reload\_tomcat\_app command redeploys the given application in the
Tomcat server.

#### Command

  ----------------------------------------------------------
  ConfigNOW reload\_tomcat\_app &lt;env&gt; &lt;config&gt;
  ----------------------------------------------------------

#### Parameters

  Property   Required   Description
  ---------- ---------- ------------------------------------------------------------
  Env        Yes        Environment to use to pickup properties file from
  Config     Yes        Configuration file to read the Tomcat installation details

#### Properties used

  Property                                   Required   Description
  ------------------------------------------ ---------- -----------------------------------------------------
  apache.tomcat.home                         Yes        Tomcat home directory
  apache.tomcat.admin.user                   Yes        Admin user to connect to Tomcat server
  apache.tomcat.admin.password               Yes        Password for Admin user to connect to Tomcat server
  apache.tomcat.appdeployment.path           Yes        Context path for the application to be deployed
  apache.tomcat.appdeployment.war.location   Yes        Location of the deployment war file
  apache.tomcat.admin.url                    Yes        URL for Tomcat management interface

####  {#section-67 .ListParagraph}

#### Example configuration

  ------------------------------------------------------------------------------------------------------------------------
  apache.tomcat.home=C:/test/apache-tomcat-9.0.0.M9
  
  apache.tomcat.admin.user=admin
  
  apache.tomcat.admin.password=tomcat
  
  apache.tomcat.admin.hostname=localhost
  
  apache.tomcat.admin.port=8080

  apache.tomcat.appdeployment.path=/exampleapp
  
  apache.tomcat.appdeployment.war.location=C:/work/confignow\_tomcat\_POC/ConfigNOW/custom/resources/examples/sample.war
  
  apache.tomcat.admin.url= http://\${apache.tomcat.admin.hostname}:\${apache.tomcat.admin.port}/manager/text

  ------------------------------------------------------------------------------------------------------------------------

#### Example output

  --------------------------------------------------------------------------------------------------------------------------------
  Os\_prompt &gt; ConfigNOW reload\_tomcat\_app local tomcat\_example
  
  running jython
  
  INFO =========================================================================
  
  INFO ConfigNOW 4.3
  
  INFO ConfigNOW command line version is available under open source licence and hence is available free for use up to 3
  
  environments.
  
  INFO If you are intending to use ConfigNOW for more than 3 environments, please get in touch with us via product@inte
  
  graltech.com.au.
  
  INFO =========================================================================
  
  1.8.0\_111
  
  INFO Loading configuration from file: config\\environments\\local\\tomcat\_example.properties
  
  INFO WLST support: False
  
  INFO Running command custom\\commands\\ant\\tomcat\_commands.xml as ant target in build file: custom\\commands\\ant\\tomcat\_c
  
  ommands.xml
  
  reload\_tomcat\_app:
  
  \[reload\] OK - Reloaded application at context path /exampleapp
  
  INFO OK - Reloaded application at context path /exampleapp
  
  INFO Command completed.
  
  BUILD SUCCESS
  --------------------------------------------------------------------------------------------------------------------------------

### reload\_tomcat\_app

reload\_tomcat\_app command redeploys the given application in the
Tomcat server.

#### Command

  ----------------------------------------------------------
  ConfigNOW reload\_tomcat\_app &lt;env&gt; &lt;config&gt;
  ----------------------------------------------------------

#### Parameters

  Property   Required   Description
  ---------- ---------- ------------------------------------------------------------
  Env        Yes        Environment to use to pickup properties file from
  Config     Yes        Configuration file to read the Tomcat installation details

#### Properties used

  Property                                   Required   Description
  ------------------------------------------ ---------- -----------------------------------------------------
  apache.tomcat.home                         Yes        Tomcat home directory
  apache.tomcat.admin.user                   Yes        Admin user to connect to Tomcat server
  apache.tomcat.admin.password               Yes        Password for Admin user to connect to Tomcat server
  apache.tomcat.appdeployment.path           Yes        Context path for the application to be deployed
  apache.tomcat.appdeployment.war.location   Yes        Location of the deployment war file
  apache.tomcat.admin.url                    Yes        URL for Tomcat management interface

####  {#section-68 .ListParagraph}

#### Example configuration

  ------------------------------------------------------------------------------------------------------------------------
  apache.tomcat.home=C:/test/apache-tomcat-9.0.0.M9
  
  apache.tomcat.admin.user=admin
  
  apache.tomcat.admin.password=tomcat
  
  apache.tomcat.admin.hostname=localhost
  
  apache.tomcat.admin.port=8080

  apache.tomcat.appdeployment.path=/exampleapp
  
  apache.tomcat.appdeployment.war.location=C:/work/confignow\_tomcat\_POC/ConfigNOW/custom/resources/examples/sample.war
  
  apache.tomcat.admin.url= http://\${apache.tomcat.admin.hostname}:\${apache.tomcat.admin.port}/manager/text

  ------------------------------------------------------------------------------------------------------------------------

#### Example output

  --------------------------------------------------------------------------------------------------------------------------------
  Os\_prompt &gt; ConfigNOW reload\_tomcat\_app local tomcat\_example
  
  running jython
  
  INFO =========================================================================
  
  INFO ConfigNOW 4.3
  
  INFO ConfigNOW command line version is available under open source licence and hence is available free for use up to 3
  
  environments.
  
  INFO If you are intending to use ConfigNOW for more than 3 environments, please get in touch with us via product@inte
  
  graltech.com.au.
  
  INFO =========================================================================
  
  1.8.0\_111
  
  INFO Loading configuration from file: config\\environments\\local\\tomcat\_example.properties
  
  INFO WLST support: False
  
  INFO Running command custom\\commands\\ant\\tomcat\_commands.xml as ant target in build file: custom\\commands\\ant\\tomcat\_c
  
  ommands.xml
  
  reload\_tomcat\_app:
  
  \[reload\] OK - Reloaded application at context path /exampleapp
  
  INFO OK - Reloaded application at context path /exampleapp
  
  INFO Command completed.
  
  BUILD SUCCESS
  --------------------------------------------------------------------------------------------------------------------------------

### list\_deployed\_apps\_tomcat

list\_deployed\_apps\_tomcat command lists all the deployed applications
in the Tomcat server.

#### Command

  -------------------------------------------------------------------
  ConfigNOW list\_deployed\_apps\_tomcat &lt;env&gt; &lt;config&gt;
  -------------------------------------------------------------------

#### Parameters

  Property   Required   Description
  ---------- ---------- ------------------------------------------------------------
  Env        Yes        Environment to use to pickup properties file from
  Config     Yes        Configuration file to read the Tomcat installation details

#### Properties used

  Property                       Required   Description
  ------------------------------ ---------- -----------------------------------------------------
  apache.tomcat.home             Yes        Tomcat home directory
  apache.tomcat.admin.user       Yes        Admin user to connect to Tomcat server
  apache.tomcat.admin.password   Yes        Password for Admin user to connect to Tomcat server
  apache.tomcat.admin.url        Yes        URL for Tomcat management interface

####  {#section-69 .ListParagraph}

#### Example configuration

  ------------------------------------------------------------------------------------------------------------
  apache.tomcat.home=C:/test/apache-tomcat-9.0.0.M9
  
  apache.tomcat.admin.user=admin
  
  apache.tomcat.admin.password=tomcat
  
  apache.tomcat.admin.hostname=localhost
  
  apache.tomcat.admin.port=8080

  apache.tomcat.admin.url= http://\${apache.tomcat.admin.hostname}:\${apache.tomcat.admin.port}/manager/text

  ------------------------------------------------------------------------------------------------------------

#### Example output

  --------------------------------------------------------------------------------------------------------------------------------
  Os\_prompt &gt; ConfigNOW list\_deployed\_apps\_tomcat local tomcat\_example
  
  running jython
  
  INFO =========================================================================
  
  INFO ConfigNOW 4.3
  
  INFO ConfigNOW command line version is available under open source licence and hence is available free for use up to 3
  
  environments.
  
  INFO If you are intending to use ConfigNOW for more than 3 environments, please get in touch with us via product@inte
  
  graltech.com.au.
  
  INFO =========================================================================
  
  1.8.0\_111
  
  INFO Loading configuration from file: config\\environments\\local\\tomcat\_example.properties
  
  INFO WLST support: False
  
  INFO Running command custom\\commands\\ant\\tomcat\_commands.xml as ant target in build file: custom\\commands\\ant\\tomcat\_c
  
  ommands.xml
  
  list\_deployed\_apps\_tomcat:
  
  \[list\] OK - Listed applications for virtual host localhost
  
  INFO OK - Listed applications for virtual host localhost
  
  \[list\] /:running:0:ROOT
  
  INFO /:running:0:ROOT
  
  \[list\] /examples:running:0:examples
  
  INFO /examples:running:0:examples
  
  \[list\] /exampleapp:running:0:exampleapp
  
  INFO /exampleapp:running:0:exampleapp
  
  \[list\] /host-manager:running:0:host-manager
  
  INFO /host-manager:running:0:host-manager
  
  \[list\] /manager:running:0:manager
  
  INFO /manager:running:0:manager
  
  \[list\] /docs:running:0:docs
  
  INFO /docs:running:0:docs
  
  INFO Command completed.
  
  BUILD SUCCESS
  --------------------------------------------------------------------------------------------------------------------------------
