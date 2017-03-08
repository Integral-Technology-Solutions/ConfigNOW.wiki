<html xmlns="http://www.w3.org/1999/xhtml">
<head>
  <meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
  <meta http-equiv="Content-Style-Type" content="text/css" />
  <meta name="generator" content="pandoc" />
  <title></title>
  <style type="text/css">code{white-space: pre;}</style>
</head>
<body>
<div id="TOC">

<p>TABLE OF CONTENTS</p>

<ul>
<li><a href="#welcome-to-confignow">Welcome to ConfigNOW</a></li>
<li><a href="#confignow-notes">ConfigNOW Notes</a></li>
<li><a href="#key-confignow-concepts">Key ConfigNOW Concepts</a><ul>
<li><a href="#property-files-defining-configurations">Property Files Defining Configurations</a><ul>
<li><a href="#built-in-properties-and-reserved-properties">Built in Properties and Reserved Properties</a></li>
<li><a href="#property-inheritance-saving-your-time">Property Inheritance: Saving Your Time</a></li>
<li><a href="#iterators">Iterators</a></li>
</ul></li>
<li><a href="#validation-getting-it-right-first-time">Validation: Getting It Right First Time</a></li>
<li><a href="#managing-passwords">Managing Passwords</a><ul>
<li><a href="#password-prompting">Password Prompting</a></li>
<li><a href="#password-encryption">Password Encryption</a></li>
</ul></li>
<li><a href="#where-to-get-more-information">Where To Get More Information</a></li>
</ul></li>
<li><a href="#getting-started">Getting Started</a><ul>
<li><a href="#confignow-quick-start-guide-windows">ConfigNOW Quick Start Guide – Windows</a><ul>
<li><a href="#prerequisites">Prerequisites</a></li>
<li><a href="#downloading-confignow">Downloading ConfigNOW</a></li>
<li><a href="#running-confignow">Running ConfigNOW</a></li>
<li><a href="#creating-a-simple-weblogic-domain">Creating a Simple WebLogic Domain</a></li>
</ul></li>
</ul></li>
<li><a href="#extending-confignow">Extending ConfigNOW</a><ul>
<li><a href="#validators">Validators</a></li>
<li><a href="#extensions">Extensions</a><ul>
<li><a href="#ant-or-jython">Ant or Jython</a></li>
</ul></li>
<li><a href="#plug-ins">Plug-ins</a></li>
</ul></li>
</ul>
</div>
<p><span id="_Toc315960551" class="anchor"></span></p>

<p><span id="_Toc317611888" class="anchor"><span id="_Toc317833042" class="anchor"><span id="_Toc317833096" class="anchor"><span id="_Toc317835020" class="anchor"><span id="_Toc317835274" class="anchor"><span id="_Toc317836048" class="anchor"><span id="_Toc318896172" class="anchor"></span></span></span></span></span></span></span></p>
<h1 id="welcome-to-confignow">Welcome to ConfigNOW</h1>
<p>ConfigNOW is all about providing a way to automate important tasks that pop up as part of managing your Oracle Fusion Middleware Environment.</p>
<p>Got a new developer coming on to your team? You need a way for them to get their own WebLogic Server environment up to deploy applications to.</p>
<p>Adding a new JMS queue to your WebLogic Server domain? You’ll need some way of adding it to the eight environments your code is migrated through before it hits production.</p>
<p>Something gone horribly wrong with your UAT domain and you need it fixed <em>now</em> to get testers back on track? It would be great to be able to blow away the domain, start from scratch and have something working in minutes.</p>
<p>These are the sorts of jobs that ConfigNOW does for you. If there’s a whole crop of repeatable tasks that need to be done that are not interesting or challenging, but can cost days of developer time if something goes wrong, then ConfigNOW can assist.</p>
<p>ConfigNOW takes the basic building blocks that the Fusion Middleware stack provides and gives you a set of flexible, configurable tools to take care of the configuration management, so you can focus on developing and deploying your applications.</p>
<p>ConfigNOW uses WLST (WebLogic Scripting Tool) in order to create and configure domains. WLST is Oracle’s recommended tool for configuration management and is a series of APIs written in Jython. To follow the stack all the way down to the bottom, Jython is a Java implementation of the Python scripting language, which is used for everything from computer games to audio processing to making your life easier with Fusion Middleware.</p>
<p>The Fusion Middleware stack, WebLogic Server particularly, represents most of the moving parts of your runtime environment as MBeans (or managed beans) using JMX – Java Management Extensions. This means that no matter what underlying issue you’re dealing with – a JMS queue, a JDBC connection pool or an OSB proxy service, you interact with that object using the same fundamental principles – a set of properties and methods.</p>
<p>WLST can deal with the underlying MBeans, which makes the scripted configuration of objects in your environment straightforward. On top of this, WLST also provides Jython methods to make the process of connecting to existing domains online, or reading the contents of the entire domain while it’s down, relatively painless.</p>
<p>Because ConfigNOW is developed as a library of scripts, this makes it easy to extend if there’s particular functionality not currently available.</p>
<p>There’s more information on extending ConfigNOW available in the “Extending ” section of this document.</p>
<h1 id="confignow-notes">ConfigNOW Notes</h1>
<p>Please note that this release of ConfigNOW has the following caveats:</p>
<ul>
<li><p>Clustering and high availability, while supported, have had limited testing</p></li>
<li><p>The only platforms tested on are Windows and Linux</p></li>
<li><p>WLST commands are not supported by plug-ins or validators</p></li>
</ul>
<p>The following new features have been included as part of the final 4.1 release:</p>
<ul>
<li><p>Support for Oracle Service Bus 10g and 11g installation</p></li>
<li><p>Support for SOA Suite 11g patch set installation</p></li>
<li><p>Support for 64bit WebLogic installation</p></li>
<li><p>Support for encrypting passwords in the property files</p></li>
<li><p>Support for global properties, which are properties that are available to all commands.</p></li>
</ul>
<p>If you were previously a RECT user, or are just starting out with ConfigNOW at the moment, we’d love to hear from you about your experiences. If there’s something that’s been particularly helpful, we’re always up for praise!</p>
<p>And if a particular feature been a problem for you, or there’s something missing, please let us know.</p>
<p>The perfect forum for your feedback is http://www.integraltech.com.au/forum</p>
<p>Alternatively, you can provide feedback and support requests regarding ConfigNOW to <a href="mailto:supportnow@integraltech.com.au">supportnow@integraltech.com.au</a></p>
<h1 id="key-confignow-concepts">Key ConfigNOW Concepts</h1>
<p>ConfigNOW is built up of three main concepts:</p>
<ul>
<li><p>Property files - which define entire WebLogic based environments</p></li>
<li><p>Validator - which validates the property files as they are used to ensure that they are correct</p></li>
<li><p>Command - there are inbuilt commands, plus you can dynamically and easily add your own commands to ConfigNOW to build specific components of your environment</p></li>
</ul>
<h2 id="property-files-defining-configurations">Property Files Defining Configurations</h2>
<p>ConfigNOW uses the concept of defining an entire environment as a property file, or potentially a set of property files though inheritance. Each environment is defined as a separate property file, and you can then execute commands against that defined configuration using the ConfigNOW tool. We will look at the concept of commands later - firstly let’s consider the properties files.</p>
<p>The basic concept of the properties file is actually very simple. It consists of a file with named properties and values in it. Here is a segment of the:</p>
<p>[CFGNOW_HOME]/config/templates/soa11g_template.properties</p>
<p>file as an example.</p>
<table>
<tbody>
<tr class="odd">
<td><blockquote>
<p>######################################################################</p>
<p>### The properties below are interpreted by the ConfigNOW engine</p>
<p>######################################################################</p>
<p>######################################</p>
<p># WebLogic</p>
<p>######################################</p>
<p>wls.bea.home=${wls.oracle.home}</p>
<p>wls.name=wlserver_10.3</p>
<p>soa.name=soa</p>
</blockquote></td>
</tr>
</tbody>
</table>
<p>Note how some properties such as soa.name are set absolutely; others such as wls.bea.home use the ${xyz.abc} format to set their values using other properties.</p>
<p>While you can define your own properties, ConfigNOW uses many out of the box. The full list of properties can be found in the <em>ConfigNOW Properties Reference.</em></p>
<h3 id="built-in-properties-and-reserved-properties">Built in Properties and Reserved Properties</h3>
<p>ConfigNOW automatically creates a number of built in properties that start with the name ConfigNOW. The ConfigNOW name is considered a reserved name and as such you should not create any of your own properties that start with the word ConfigNOW.</p>
<p>The properties created automatically by ConfigNOW are:</p>
<table>
<thead>
<tr class="header">
<th><strong>Property name </strong></th>
<th><strong>What it's used for </strong></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>ConfigNOW.config_file_location</td>
<td><p>Provides the full file name of the configuration file that is being run, i.e.</p>
<blockquote>
<p>config\environments\local\simple_inherit</p>
</blockquote></td>
</tr>
<tr class="even">
<td>ConfigNOW.configuration</td>
<td><p>The configuration file as passed in on the command line as an argument, i.e.</p>
<blockquote>
<p>Simple_inherit</p>
</blockquote></td>
</tr>
<tr class="odd">
<td>ConfigNOW.environment</td>
<td><p>The environment as passed in on the command line as an argument, i.e.</p>
<blockquote>
<p>local</p>
</blockquote></td>
</tr>
<tr class="even">
<td>ConfigNOW.home</td>
<td><p>The location of the ConfigNOW instance being run, i.e.</p>
<blockquote>
<p>D:\Work\ConfigNOW\trunk\ConfigNOW</p>
</blockquote></td>
</tr>
</tbody>
</table>
<h3 id="property-inheritance-saving-your-time">Property Inheritance: Saving Your Time</h3>
<p>The key to getting consistent and repeatable installations of your WebLogic based environments is to be able to accurately account for the differences between each environment.</p>
<p>For example, the key differences between your development and production environments may only be the matter of a couple of different configuration options such as ports, domain names, database connections, etc.</p>
<p>ConfigNOW solves this problem through the process of property inheritance, where one property file can inherit and then override the properties from another file. The advantage of this approach is simply that a new environment can be established in only a few lines of configuration.</p>
<p>For example, consider the simple domain template located in:</p>
<p>[CFGNOW_HOME]/config/environments/local/simple.properties</p>
<table>
<tbody>
<tr class="odd">
<td><blockquote>
<p>base=config/templates/wl_as_template.properties</p>
<p>wls.oracle.home=c:/oracle/middleware</p>
<p>wls.name=wlserver_10.3</p>
<p>wls.domain.javahome=${wls.oracle.home}/jrockit_160_05</p>
<p>wls.domain.dir=${wls.oracle.home}/domains</p>
<p>wls.domain.name=my_domain</p>
</blockquote></td>
</tr>
</tbody>
</table>
<p>The simple.properties template defines the property base (relative to [CFGNOW_HOME]) meaning that all the properties defined in the wl_as_template.properties file will also be included. It then overrides that file with a number of local settings such as wls.oracle.home while at the same time referencing many of the properties through the use of the curly brackets, for example ${wls.oracle.home}.</p>
<p>There are two key advantages in using this approach:</p>
<ol style="list-style-type: decimal">
<li><p>New environments can be created very quickly. For example as you can see above, creating a new WebLogic environment can be reduced to six lines of configuration.</p></li>
<li><p>Inheritance allows you to quickly and easily see the differences between environments. So for example when you get an issue in production that is not occurring in acceptance, you can examine the files to see what the differences are between the two environments, simply and quickly.</p></li>
</ol>
<p>If you are developing a properties file that is going to be overridden at a later stage (for example, a template file) then you can use the question mark to indicate that a property needs to be defined before the configuration will be valid. For example, setting a property of wls.oracle.home=? indicates that any properties file based off the template must explicitly define the wls.oracle.home property.</p>
<table>
<thead>
<tr class="header">
<th><strong>Template File:</strong></th>
<th><strong>Properties file based off Template:</strong></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><p>config/templates/wl_as_template.properties</p>
<p>wls.oracle.home=?</p></td>
<td><p>config/environments/local/simple.properties</p>
<p>base=config/templates/wls_as_template.properties</p>
<p>wls.oracle.home=c:/oracle/middleware</p></td>
</tr>
</tbody>
</table>
<p>ConfigNOW 4.1 has a second form of inheritance that allows you to not only inherit an entire property file as described above, but also inherit groups of properties</p>
<p>Consider the scenario of servers in a WebLogic environment. Most environments define multiple machines and in most environments the core base properties of those machines are probably very similar. ConfigNOW allows you to define these common properties as a set of base properties, for example in</p>
<p>[CFGNOW_HOME]/config/templates/wl_as_template_stripped.properties</p>
<p>base.wls.domain.machine.machine.name=machine1</p>
<p>base.wls.domain.machine.machine.type=UnixMachine</p>
<p>base.wls.domain.machine.machine.postBindGID=nobody</p>
<p>base.wls.domain.machine.machine.postBindGIDEnabled=false</p>
<p>base.wls.domain.machine.machine.postBindUID=nobody</p>
<p>base.wls.domain.machine.machine.postBindUIDEnabled=false</p>
<p>base.wls.domain.machine.machine.nodemanager.type=Plain</p>
<p>base.wls.domain.machine.machine.nodemanager.address=${wl.host}</p>
<p>base.wls.domain.machine.machine.nodemanager.port=5002</p>
<p>Notice how the properties start with the word ‘base’. This indicates that they are not a normal property, only one that can be inherited from. As the last stage of the process of building the property files for a configuration, ConfigNOW will remove any properties that start with the word base, so these properties can only be inherited from; they should not form the basis of any properties that you intend to use in commands directly.</p>
<p>As an example, to create a new machine from this base configuration, simply use the base attribute at the end of your property to instruct ConfigNOW to inherit from it</p>
<p>[CFGNOW_HOME]/config/environments/dev/simple_inherit.properties</p>
<p>wls.domain.machine1.base=base.wls.domain.machine.machine</p>
<p>Notice how this file has first inherited all the properties from</p>
<p>[CFGNOW_HOME]/config/templates/wl_as_template_stripped.properties</p>
<p>ConfigNOW uses a matching process to produce the new properties for you. It matches everything that starts with base.wls.domain.machine.machine and adds the properties that have been defined to wls.domain.machine1 .</p>
<p>Property level inheritance can be used in conjunction with Iterators (defined below) to further simplify your configuration.</p>
<h3 id="iterators">Iterators</h3>
<p>Iterators allow you to simply create multiple copies of a set of properties. For example, rather than defining one machine for your environment you may wish to define multiple machines based on a common base set of properties; to do this you would use the iterate attribute. The iterate attribute takes an iterator set (defined using Jython syntax) and then iterates a set of attributes, replacing the iteration variable % with the value of the iterator. For example:</p>
<p>[CFGNOW_HOME]/config/environments/dev/simple_inherit.properties</p>
<p># Inherit and iterate</p>
<p>wls.domain.machine.machine%.base=base.wls.domain.machine</p>
<p>wls.domain.machine.machine%.iterate=range(1,8)</p>
<p>wls.domain.machine.machine%.name=machine%</p>
<p>In this scenario the iterator will iterate from 1 to 7 creating machine1, machine2, machine3, etc.</p>
<p>There are a number of variations of Iterators you can use, as any Jython list or command that produces a Jtyhon list can be used in this way. Some examples are defined in the simple_inherit properties file:</p>
<p>[CFGNOW_HOME]/config/environments/dev/simple_inherit.properties</p>
<p># Iteration examples</p>
<p># Iterates from 0 to 2</p>
<p># wls.server.server%.iterate=range(3)</p>
<p># wls.server.server%.listener.port=5432%</p>
<p># Iterates from 1 to 2</p>
<p># wls.server.server%.iterate=range(1,3)</p>
<p># wls.server.server%.listener.port=5432%</p>
<p># Iterates the set 01, 02, 03, 04</p>
<p># wls.server.server%.iterate=['01','02','03','04']</p>
<p># wls.server.server%.listener.port=654%</p>
<h2 id="validation-getting-it-right-first-time">Validation: Getting It Right First Time</h2>
<p>Because the properties files can contain a large number of values, ConfigNOW supports the concept of property validation. Before any property file is able to be used it must first pass through a series of validators which ensure that the properties are valid and defined as required.</p>
<p>If property files fail to pass the validation test, then errors are reported and the process stops.</p>
<h2 id="managing-passwords">Managing Passwords</h2>
<p>The properties files you use to provide complete configuration information for environments often contain passwords for sensitive databases, or for the WebLogic domain itself. ConfigNOW provides two main options around managing passwords.</p>
<h3 id="password-prompting">Password Prompting</h3>
<p>Passwords can be left with an empty value and provided that the password.prompt property is set, ConfigNOW will prompt for the values of these passwords. eg: wls.admin.password=</p>
<p>ConfigNOW will then prompt for the value of each password configured in this way at runtime, rather than storing the value in the properties file.</p>
<h3 id="password-encryption">Password Encryption</h3>
<p>ConfigNOW can also encrypt all passwords stored in the properties files for particular environments using the same powerful AES encryption used by WebLogic Server in order to protect sensitive passwords. Once the password_encryptor command has been used to encrypt passwords for a given properties file, they will appear similar to the following:</p>
<p>wls.admin.password={AES}pDLu56MzfKbo9uyp15A5DQ==OY2M0r8HZIQDU6n1YS7r2w==</p>
<h2 id="where-to-get-more-information">Where To Get More Information</h2>
<p>Integral provides support for the ConfigNOW product through its SupportNOW service. To request support or information from Integral, please send an email to:</p>
<p><a href="mailto:supportnow@integraltech.com.au">supportnow@integraltech.com.au</a></p>
<p>Include in the email the nature of the issue that you are having and any information that you feel may be useful in supporting your call. A SupportNOW engineer will respond promptly to help you deal with your issue.</p>
<p>If you would prefer to speak to someone about your issue or question, you can contact us via phone on one of the following numbers:</p>
<blockquote>
<p>On call support engineer: +61 (0)425 412 474</p>
<p>Brisbane office: +61 (0) 7 3839 1477</p>
</blockquote>
<p>Please note that unless you have a 24x7 support arrangement with Integral, support is only available 9am to 5pm Monday to Friday, Australian Eastern Standard Time (+10 GMT).</p>
<h1 id="getting-started">Getting Started</h1>
<p>The following Quick Start Guide should help you get started quickly and easily on a Windows platform. This guide provides the steps for creating a simple WebLogic domain consisting of a single administration server.</p>
<h2 id="confignow-quick-start-guide-windows">ConfigNOW Quick Start Guide – Windows</h2>
<h3 id="prerequisites">Prerequisites</h3>
<p>You need to have the following software installed on your system before using the rest of this guide:</p>
<ul>
<li><p>A Java runtime - see <a href="http://www.java.com">www.java.com</a> for details on how to install Java. To remain consistent with the Fusion Middleware products supported by ConfigNOW, it currently supports any Java JDK in the range of Java SE 5 and Java SE 6. If you’re using ConfigNOW with Fusion Middleware, the bundled Java JDK will do fine.</p></li>
<li><p>WebLogic Server - see <a href="http://www.oracle.com/technetwork/middleware/fusion-middleware/downloads/index.html">www.oracle.com/technetwork/middleware/fusion-middleware/downloads/index.html</a> for details on how to install WebLogic Server.</p></li>
</ul>
<h3 id="downloading-confignow">Downloading ConfigNOW</h3>
<p><em>This step is only required if you have not been provided a copy of ConfigNOW on CD or some other media.</em></p>
<ol style="list-style-type: decimal">
<li><p>Go to the Integral Web Site at <a href="http://www.integraltech.com.au" class="uri">http://www.integraltech.com.au</a></p></li>
<li><p>Create a new account by clicking on the login button on the top right hand side of the page</p></li>
<li><p>Once you have created an account, proceed to the download section under the ConfigNOW menu and download the latest release (or most appropriate release) of the product</p></li>
</ol>
<p><span id="_Toc274739771" class="anchor"></span></p>
<h3 id="running-confignow">Running ConfigNOW</h3>
<ol style="list-style-type: decimal">
<li><p>Start a Windows command prompt and change to your ConfigNOW Home directory, eg –</p></li>
</ol>
<p>c:\work\confignow</p>
<ol style="list-style-type: decimal">
<li><p>Type confignow and press enter</p></li>
<li><p>The first time ConfigNOW runs, it builds a cache of jar files. You will see a number of messages starting with *sys-package-mgr*. This is normal behaviour and only happens the first time the product is run.</p></li>
<li><p>Finally, you should see a usage message from ConfigNOW similar to:</p></li>
</ol>
<p>[ConfigNOW] INFO: usage: confignow &lt;command&gt; [&lt;environment&gt; &lt;config_file&gt;]</p>
<ol style="list-style-type: decimal">
<li><p>Type confignow help and press enter. This will show a list of available commands.</p></li>
</ol>
<h3 id="creating-a-simple-weblogic-domain">Creating a Simple WebLogic Domain</h3>
<p>ConfigNOW uses a configuration file to describe the properties of a domain for a given environment, such as a local or production environment. The basic ConfigNOW distribution contains an environment called local containing a configuration file called simple.properties. Environments are represented as directories under the &lt;cfgnow_home&gt;/config directory.</p>
<ol style="list-style-type: decimal">
<li><p>Open the configuration file &lt;cnfgnow_home&gt;/config/local/simple.properties in a text editor and modify the properties as follows:</p></li>
</ol>
<table>
<thead>
<tr class="header">
<th><strong>Property Name</strong></th>
<th><strong>Purpose</strong></th>
<th><strong>Example Setting</strong></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>wls.oracle.home</td>
<td>Set to your Oracle FMW home directory</td>
<td>c:/oracle/middleware</td>
</tr>
<tr class="even">
<td>wls.name</td>
<td>Set to the WebLogic directory, contained within wls.oracle.home</td>
<td>wlserver_10.3</td>
</tr>
<tr class="odd">
<td>wls.domain.javahome</td>
<td>Set to your Weblogic Java home</td>
<td>${wls.oracle.home}/jrockit_160_05</td>
</tr>
<tr class="even">
<td>wls.domain.dir</td>
<td>Set to the directory where domains should be created</td>
<td>${wls.oracle.home}/domains</td>
</tr>
<tr class="odd">
<td>wls.domain.name</td>
<td>Set to the name of the Weblogic domain you wish to create</td>
<td>my_domain</td>
</tr>
</tbody>
</table>
<p>Notice the first line of the configuration file:</p>
<p>base=config/templates/wl_as_template.properties</p>
<p>This tells ConfigNOW to inherit properties from a base configuration file. You can override any of the properties from the base file by giving the property a value in simple.properties. For example, you could change the port the admin server will listen on, from the default of 7001 specified in the base template to 8001 by adding wls.admin.listener.port=8001 to simple.properties.</p>
<ol style="list-style-type: decimal">
<li><p>Save and close the simple.properties configuration file.</p></li>
<li><p>To start the ConfigNOW tool enter:</p></li>
</ol>
<p>confignow create_domain local simple</p>
<ul>
<li><p>create_domain is the name of the ConfigNOW command to run</p></li>
<li><p>local is the name of the environment being configured</p></li>
<li><p>simple is the name of the configuration file (simple.properties) describing the environment</p></li>
</ul>
<p><strong>Note:</strong> To avoid any CLASSPATH conflicts please make sure that you run this from a clean environment.</p>
<ol style="list-style-type: decimal">
<li><p>The domain will be created in an offline state. The admin server can be started by running the following Windows command:</p></li>
</ol>
<p>&lt;wls.domain.dir&gt;\&lt;wls.domain.home&gt;\startWeblogic.cmd</p>
<p>The admin server for the domain can also be started via the start_wls_admin command – for more information on this, refer to the <em>ConfigNOW Command Reference</em>.</p>
<ol style="list-style-type: decimal">
<li><p>The admin server is listening on the default port 7001. You can access the console from <a href="http://localhost:7001/console" class="uri">http://localhost:7001/console</a>. The WebLogic user name and password have been set from properties in base template</p>
<p>config/templates/wl_as_template.properties.</p></li>
</ol>
<h4 id="validating-creating-a-domain">Validating Creating a Domain</h4>
<p>When creating a new domain, there are a number of checks that the create_domain command will perform that may cause domain creation to fail, due to a configuration issue. The most likely configuration problems that can occur are:</p>
<p><strong>Domain already exists –</strong> if the combination of wls.domain.dir and wls.domain.name point to a domain that already exists, then create_domain will fail with an error indicating that the domain already exists. In this case, confirm the configuration of the existing domain – it may be that the create_domain command has been run successfully previously.</p>
<p>If not, shut down all running servers for the domain, delete the existing domain directory, then run the command again.</p>
<p><strong>Could not find Fusion Middleware installation</strong> – the wls.oracle.home and wls.bea.home properties in particular are used to locate the Fusion Middleware installation that ConfigNOW is using to create a new domain. These properties help ConfigNOW find the domain templates used to create a new domain. If these properties are not set, or their values don’t point to a valid Fusion Middleware installation, then ConfigNOW will fail to create the new domain.</p>
<p><span id="_Ref275798977" class="anchor"></span></p>
<h1 id="extending-confignow">Extending ConfigNOW</h1>
<p>While the ConfigNOW tool provides functionality straight out of the box, it has also been designed from the ground up so that it is easy to extend and customize.</p>
<p>Due to the highly customised nature of most client configurations, we would expect that almost all users of ConfigNOW will need to extend the solution at some stage, so it is worthwhile understanding how you go about doing that.</p>
<p>The first thing to be aware of is that you <strong>should not</strong> make changes to the ConfigNOW core which is located in the [CFGNOW_HOME]/core directory if you are trying to extend ConfigNOW. The core contains the main code that allows ConfigNOW to operate and it should not need to be modified unless you are creating a patch to fix an issue in the core functionality.</p>
<p>Customisations are achieved by simply adding new scripts or ant build files into the [CFGNOW_HOME]/custom directory, which can be completely customized based on your environment.</p>
<p>To achieve this, we use three basic concepts:</p>
<ul>
<li><p>Validators – Which validate configuration files</p></li>
<li><p>Extensions – Allow you to add new commands to ConfigNOW</p></li>
<li><p>Plugins – Allow you to insert logic at key points in the inbuilt commands</p></li>
</ul>
<p>ConfigNOW ships with a series of examples for extensions and plugins which can be located in the [CFGNOW_HOME]/custom directory.</p>
<h2 id="validators">Validators</h2>
<p>The purpose of a validator is to validate the contents of the properties files that you are passing to ConfigNOW to be executed.</p>
<p>The property file inheritance model used by ConfigNOW ensures that property files are merged before the validation process commences. So the validator is always dealing with a single set of properties that it needs to validate.</p>
<p>The process of validation is actually fairly straightforward. However, validators can become complex when there are complex relationships between the various properties and the way that they interrelate.</p>
<p><strong>IMPORTANT:</strong> Validators are executed against all commands and as such should never be written to be specific to a certain command. Generally, validators should validate for correct formatting of properties (for example, to check that a comma-separated list) or dependencies (for example, if a managed server references a cluster, then that cluster must also be defined). Validators should not check for conditions that relate only to a specific command (for example, to check if a domain home exists). Command-specific validation should simply be performed by the command.</p>
<p>The following is a simple validator that shows some of the key steps required.</p>
<table>
<tbody>
<tr class="odd">
<td><blockquote>
<p><strong>/core/validators/templates.py </strong></p>
<p>from java.io import File</p>
<p>import validation_helper as helper</p>
<p>def run(domainProperties):</p>
<p>return helper.validateList(domainProperties, 'wls.templates')</p>
</blockquote></td>
</tr>
</tbody>
</table>
<p>All validators implement a run method and are passed a set of properties when they execute. Properties can be extracted from the set using the getProperty command:</p>
<blockquote>
<p>machines = domainProperties.getProperty('wls.domain.machines')</p>
</blockquote>
<p>The role of the validator is simply to validate these properties and return an error code if a validation error is found. It is also important that you log the fact that the validation process has failed, so that the user of ConfigNOW can get some visibility on what has occurred. Logging of any validation errors should occur via the use of the core ConfigNOW logger. For example, this snippet of code taken from one of the core modules shows the logger in use.</p>
<table>
<tbody>
<tr class="odd">
<td><blockquote>
<p><strong>/core/engine/validation_helper.py</strong></p>
<p>from org.apache.log4j import Logger, PropertyConfigurator</p>
<p>log=Logger.getLogger('validation')</p>
<p>def malformed_list_error_msg(propertyName):</p>
<p>log.error('&gt;&gt;&gt; ' + propertyName + ' is malformed.')</p>
</blockquote></td>
</tr>
</tbody>
</table>
<p>If validation is successful, the run method should return a status code of 0. If for some reason a validation error has occurred, a status code of 1 should be returned from the run method.</p>
<p>The validator shown above includes the validator_helper module which contains a number of commands to help validate lists of properties and the existence of individual properties within that list.</p>
<p>There are a number of validators that ship with ConfigNOW that you can use as examples and these can all be located in the [CFGNOW_HOME]/core/validators. However, remember when you develop your validators they need to be placed in the [CFGNOW_HOME]/custom/validators directory as code in the [CFGNOW_HOME]/core directory should never be modified.</p>
<p>Validators that are located in the core/validators or custom/validators directory are automatically located and executed as part of the ConfigNOW validation process when a command is run.</p>
<h2 id="extensions">Extensions</h2>
<p>Extensions are mechanisms that allow you to add new commands into the ConfigNOW menu that can be executed as part of a build process. Extensions are the primary mechanism that you use to add site specific functionality into a ConfigNOW configuration.</p>
<p>The ConfigNOW Extensions are a recognised part of the ConfigNOW capability and as such, are supported by properties files models and validators.</p>
<p><strong>IMPORTANT:</strong> ConfigNOW 4.1 currently has a limitation that means your command name cannot include a full stop in the name. Use the _ character instead.</p>
<h3 id="ant-or-jython">Ant or Jython</h3>
<p>When developing extensions for ConfigNOW it is possible to do so using either Ant or Jython as your core development tool.</p>
<p>To develop a Jython based command you simply need to create a new Jython file (a file that has an extension of .py) and save that file into the [CFGNOW_HOME]/custom/commands directory. The Jython file must contain a function called ‘run’ that takes a single parameter (the configuration). When a command is executed, ConfigNOW will call the function and pass in the configuration information for the environment as the parameter. Consider the example.py file below.</p>
<table>
<tbody>
<tr class="odd">
<td><blockquote>
<p><strong>/custom/commands/example.py</strong></p>
<p>def run(config):</p>
<p>&quot;&quot;&quot;This is an example custom command&quot;&quot;&quot;</p>
<p>log.debug('-- in example.py')</p>
<p># access properties like this -&gt; config.getProperty('my.property')</p>
</blockquote></td>
</tr>
</tbody>
</table>
<p>Note how once inside the extension the configuration information can be accessed via the use of the config.getProperty method.</p>
<p>By placing the example.py file in to the commands directory, a new command called ‘example’ (i.e. the name of the file) will be available to ConfigNOW.</p>
<p>A description for a command can be added by defining it according to python doc-string syntax. In the example above, the description is “This is an example custom command”. The command and description will be displayed in the ConfigNOW help menu which can be executed by typing ‘confignow help’. A Jython file without a description will not be displayed in the help menu but will still be available as a hidden command.</p>
<p>The steps to define an Ant extension using ConfigNOW are also very simple. To develop an Ant based command, create an Ant build file and place it in the [CFGNOW_HOME]/custom/commands/ant directory. ConfigNOW will automatically discover Ant build files and look for targets defined in them. All targets in an Ant file are available as ConfigNOW commands. If a command contains a description it will also be available from the ConfigNOW help menu. If you don’t want particular Ant operations to be visible from the help command, then simply don’t set the description.</p>
<table>
<tbody>
<tr class="odd">
<td><blockquote>
<p><strong>/custom/commands/ant/example_using_ant.xml</strong></p>
<p>&lt;project name=&quot;example&quot; basedir=&quot;.&quot;&gt;</p>
<p>&lt;target name=&quot;example_using_ant&quot; description=&quot;This is an example custom command, using ANT&quot;&gt;</p>
<p>&lt;echo message=&quot;hello from ant&quot; /&gt;</p>
<p>&lt;echo message=&quot;wls.oracle.home=${wls.oracle.home}&quot; /&gt;</p>
<p>&lt;/target&gt;</p>
<p>&lt;target name=&quot;example_using_ant_stay_hidden&quot;&gt;</p>
<p>&lt;echo message=&quot;will not show up in the help menu&quot; /&gt;</p>
<p>&lt;/target&gt;</p>
<p>&lt;/project&gt;</p>
</blockquote></td>
</tr>
</tbody>
</table>
<p>As with Jython extensions, the full set of environmental properties are passed to the extension as part of the process of execution. Within Ant, these properties can be referenced as ant-style property references.</p>
<h2 id="plug-ins">Plug-ins</h2>
<p>Plug-ins provide a mechanism to allow you to easily extend built in commands or custom commands for particular environments or purposes.</p>
<p>Because we don’t encourage the modification of core capabilities in the ConfigNOW solution, the plug-in approach allows you to perform certain operations either pre or post any defined command or extension in ConfigNOW. Some commands also contain other plug-in points in addition to the default pre and post plug-in points.</p>
<p>Plug-ins can be defined by convention or by configuration.</p>
<p>When defining plug-ins by convention, the naming of the Jython script is the key. The file should be placed in the [CFGNOW_HOME]/custom/plugins directory with a file name that is the same as the command to be executed, followed by _pre to execute the plug-in before the command or _post to execute it after the command. The following example shows a Jython script that will be executed before the command example_using_ant.</p>
<table>
<tbody>
<tr class="odd">
<td><blockquote>
<p><strong>/custom/plugins/example_using_ant_pre.py</strong></p>
<p>def run():</p>
<p>log.info('-- in example_using_ant_pre.py - doing some global custom stuff pre ant task...')</p>
</blockquote></td>
</tr>
</tbody>
</table>
<p>The second example shows a Jython script that will be executed after the execution of the example command.</p>
<table>
<tbody>
<tr class="odd">
<td><blockquote>
<p><strong>/custom/plugins/example_post.py</strong></p>
<p>def run(config):</p>
<p>log.debug('in example_post.py - doing some global custom stuff post command...')</p>
<p>home=config.getProperty('wls.oracle.home')</p>
<p>if home:</p>
<p>log.info('wls.oracle.home = ' + home)</p>
</blockquote></td>
</tr>
</tbody>
</table>
<p>Both these examples are plug-ins for commands that have been developed as extensions, but will also work for any of the core commands in ConfigNOW.</p>
<p>Plug-ins can also be defined in configuration (the environment properties file) by a plug-in point property definition as below:</p>
<p>plugins.&lt;command name&gt;.&lt;plug-in point&gt;=&lt;plug-in name&gt;</p>
<p>where &lt;command_name&gt; is the name of the command,&lt;plug-in point&gt; is the plug-in point (typically pre or post)and &lt;plug-in name&gt; is the name of the plug-in to execute (or a comma-separated list of plug-ins).</p>
<p>Defining plug-ins by configuration instead of convention allows for more than one plug-in to be executed at a certain plug-in point. The plug-ins are executed in the order in which they are defined in the comma-separated list for a plug-in point property definition.</p>
<p>For example, the plug-in point definition below would result in the configure_db plug-in being executed followed by the configure_nodemanager plug-in after the create_domain command has completed.</p>
<p>plugins.create_domain.post=configure_db,configure_nodemanager</p>
</body>
</html>
