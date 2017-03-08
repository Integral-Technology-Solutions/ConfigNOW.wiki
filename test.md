<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Transitional//EN" "http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd">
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
<ul>
<li><a href="#confignow-command-reference---redhat-and-apache-extensions">ConfigNOW Command Reference - RedHat and Apache Extensions</a><ul>
<li><a href="#jboss-commands">JBoss commands</a><ul>
<li><a href="#install_jboss">install_jboss</a></li>
<li><a href="#section-2"></a></li>
<li><a href="#add_user">add_user</a></li>
<li><a href="#section-5"></a></li>
<li><a href="#start_jboss">start_jboss</a></li>
<li><a href="#section-8"></a></li>
<li><a href="#stop_jboss">stop_jboss</a></li>
<li><a href="#section-11"></a></li>
<li><a href="#deploy_jboss_app">deploy_jboss_app</a></li>
<li><a href="#section-14"></a></li>
<li><a href="#undeploy_jboss_app">undeploy_jboss_app</a></li>
<li><a href="#section-17"></a></li>
<li><a href="#list_deployed_apps">list_deployed_apps</a></li>
<li><a href="#remote_deploy_app">remote_deploy_app</a></li>
<li><a href="#remote_undeploy_app">remote_undeploy_app</a></li>
<li><a href="#run_cli">run_cli</a></li>
<li><a href="#configure_datasource">configure_datasource</a></li>
<li><a href="#section-28"></a></li>
</ul></li>
<li><a href="#fuse-commands">Fuse commands</a><ul>
<li><a href="#install_fuse">install_fuse</a></li>
<li><a href="#section-31"></a></li>
<li><a href="#status_fuse">status_fuse</a></li>
<li><a href="#section-34"></a></li>
<li><a href="#stop_fuse">stop_fuse</a></li>
<li><a href="#section-37"></a></li>
<li><a href="#start_karaf_session">start_karaf_session</a></li>
<li><a href="#section-40"></a></li>
<li><a href="#deploy_fuse_app">deploy_fuse_app</a></li>
<li><a href="#section-43"></a></li>
<li><a href="#undeploy_fuse_app">undeploy_fuse_app</a></li>
<li><a href="#start_fuse">start_fuse</a></li>
<li><a href="#section-48"></a></li>
</ul></li>
<li><a href="#active-mq-commands">Active MQ commands</a><ul>
<li><a href="#install_activemq">install_activemq</a></li>
<li><a href="#start_amq">start_amq</a></li>
<li><a href="#stop_amq">stop_amq</a></li>
</ul></li>
<li><a href="#tomcat-commands">Tomcat Commands</a><ul>
<li><a href="#install_tomcat">install_tomcat</a></li>
<li><a href="#start_tomcat">start_tomcat</a></li>
<li><a href="#stop_tomcat">stop_tomcat</a></li>
<li><a href="#add_tomcat_user">add_tomcat_user</a></li>
<li><a href="#deploy_tomcat_app">deploy_tomcat_app</a></li>
<li><a href="#undeploy_tomcat_app">undeploy_tomcat_app</a></li>
<li><a href="#reload_tomcat_app">reload_tomcat_app</a></li>
<li><a href="#reload_tomcat_app-1">reload_tomcat_app</a></li>
<li><a href="#list_deployed_apps_tomcat">list_deployed_apps_tomcat</a></li>
</ul></li>
</ul></li>
</ul>
</div>
<p><img src="media/image2.jpeg" width="793" height="1122" /><img src="media/image3.png" width="793" height="328" /></p>
<p><span id="_Toc315960551" class="anchor"></span></p>
<p>TABLE OF CONTENTS</p>
<h1 id="confignow-command-reference---redhat-and-apache-extensions">ConfigNOW Command Reference - RedHat and Apache Extensions</h1>
<h2 id="jboss-commands">JBoss commands</h2>
<p>Each Jboss command is listed in the following section with parameters and properties used, as well as example output.</p>
<h3 id="install_jboss">install_jboss</h3>
<p>Install_boss command installs JBoss from a zip file to the nominated location.</p>
<h4 id="command">Command</h4>
<table>
<tbody>
<tr class="odd">
<td>ConfigNOW install_jboss &lt;env&gt; &lt;config&gt;</td>
</tr>
</tbody>
</table>
<h4 id="parameters">Parameters</h4>
<table>
<thead>
<tr class="header">
<th>Property</th>
<th>Required</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>Env</td>
<td>Yes</td>
<td>Environment to use to pickup properties file from</td>
</tr>
<tr class="even">
<td>Config</td>
<td>Yes</td>
<td>Configuration file to read the installation properties</td>
</tr>
</tbody>
</table>
<h4 id="section" class="ListParagraph"></h4>
<h4 id="properties-used">Properties used</h4>
<table>
<thead>
<tr class="header">
<th>Property</th>
<th>Required</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>redhat.jboss.home</td>
<td>Yes</td>
<td>JBoss EAP home directory</td>
</tr>
<tr class="even">
<td>redhat.jboss.zip</td>
<td>Yes</td>
<td>Location of JBoss EAP zip installer location</td>
</tr>
</tbody>
</table>
<h4 id="section-1" class="ListParagraph"></h4>
<h4 id="example-configuration">Example configuration</h4>
<table>
<tbody>
<tr class="odd">
<td></td>
</tr>
<tr class="even">
<td><p>redhat.jboss.root.dir=C:/</p>
<p>redhat.jboss.home=${redhat.jboss.root.dir}/jboss-eap-6.4</p>
<p>redhat.jboss.zip=C:/installers/jboss-eap-6.4.0.zip</p></td>
</tr>
<tr class="odd">
<td></td>
</tr>
<tr class="even">
<td></td>
</tr>
<tr class="odd">
<td></td>
</tr>
</tbody>
</table>
<h4 id="example-output">Example output</h4>
<table>
<tbody>
<tr class="odd">
<td><p>os_prompt&gt; ConfigNOW install_jboss local jboss_example</p>
<p>running jython</p>
<p>INFO =========================================================================</p>
<p>INFO ConfigNOW 4.3</p>
<p>INFO ConfigNOW command line version is available under open source licence and hence is available free for use up to 3</p>
<p>Environments.</p>
<p>INFO If you are intending to use ConfigNOW for more than 3 environments, please get in touch with us via product@inte</p>
<p>graltech.com.au.</p>
<p>INFO =========================================================================</p>
<p>1.8.0_111</p>
<p>INFO Loading configuration from file: config\environments\local\jboss_example.properties</p>
<p>INFO WLST support: False</p>
<p>INFO Running command custom\commands\ant\jboss_commands.xml as ant target in build file: custom\commands\ant\jboss_com</p>
<p>mands.xml</p>
<p>install_jboss:</p>
<p>[unzip] Expanding: C:\installers\Downloads\jboss-eap-6.4.0.zip into C:\</p>
<p>[echo] jboss installed successfully at C:/</p>
<p>INFO Command completed.</p>
<p>BUILD SUCCESS</p></td>
</tr>
</tbody>
</table>
<h3 id="section-2" class="ListParagraph"></h3>
<h3 id="add_user">add_user</h3>
<p>Add_user command creates a management user in the nominated JBoss home.</p>
<h4 id="command-1">Command</h4>
<table>
<tbody>
<tr class="odd">
<td>ConfigNOW add_user &lt;env&gt; &lt;config&gt;</td>
</tr>
</tbody>
</table>
<h4 id="parameters-1">Parameters</h4>
<table>
<thead>
<tr class="header">
<th>Property</th>
<th>Required</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>Env</td>
<td>Yes</td>
<td>Environment to use to pickup properties file from</td>
</tr>
<tr class="even">
<td>Config</td>
<td>Yes</td>
<td>Configuration file to read the management user account name and passward</td>
</tr>
</tbody>
</table>
<h4 id="section-3" class="ListParagraph"></h4>
<h4 id="properties-used-1">Properties used</h4>
<table>
<thead>
<tr class="header">
<th>Property</th>
<th>Required</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>redhat.jboss.home</td>
<td>Yes</td>
<td>JBoss EAP home directory</td>
</tr>
<tr class="even">
<td>redhat.jboss.admin.user</td>
<td>Yes</td>
<td>management user name</td>
</tr>
<tr class="odd">
<td>redhat.jboss.admin.password</td>
<td>Yes</td>
<td>Management user password</td>
</tr>
</tbody>
</table>
<h4 id="section-4" class="ListParagraph"></h4>
<h4 id="example-configuration-1">Example configuration</h4>
<table>
<tbody>
<tr class="odd">
<td></td>
</tr>
<tr class="even">
<td><p>redhat.jboss.root.dir=C:/</p>
<p>redhat.jboss.home=${redhat.jboss.root.dir}/jboss-eap-6.4</p>
<p>redhat.jboss.zip=C:/installers/jboss-eap-6.4.0.zip</p>
<p>redhat.jboss.admin.user=adminj</p>
<p>redhat.jboss.admin.password=admin123</p></td>
</tr>
<tr class="odd">
<td></td>
</tr>
<tr class="even">
<td></td>
</tr>
<tr class="odd">
<td></td>
</tr>
</tbody>
</table>
<h4 id="example-output-1">Example output</h4>
<table>
<tbody>
<tr class="odd">
<td><p>Os_prompt&gt;ConfigNOW add_user local jboss_example</p>
<p>running jython</p>
<p>INFO =========================================================================</p>
<p>INFO ConfigNOW 4.3</p>
<p>INFO ConfigNOW command line version is available under open source licence and hence is available free for use up to 3</p>
<p>environments.</p>
<p>INFO If you are intending to use ConfigNOW for more than 3 environments, please get in touch with us via product@inte</p>
<p>graltech.com.au.</p>
<p>INFO =========================================================================</p>
<p>1.8.0_111</p>
<p>INFO Loading configuration from file: config\environments\local\jboss_example.properties</p>
<p>INFO WLST support: False</p>
<p>INFO Running command custom\commands\ant\jboss_commands.xml as ant target in build file: custom\commands\ant\jboss_com</p>
<p>mands.xml</p>
<p>add_user:</p>
<p>[echo] Adding management user as specified by redhat.jboss.admin.user and redhat.jboss.admin.password properties</p>
<p>INFO Command completed.</p>
<p>BUILD SUCCESS</p></td>
</tr>
</tbody>
</table>
<h3 id="section-5" class="ListParagraph"></h3>
<h3 id="start_jboss">start_jboss</h3>
<p>start_jboss command starts the given JBoss standalone server.</p>
<h4 id="command-2">Command</h4>
<table>
<tbody>
<tr class="odd">
<td>ConfigNOW start_jboss &lt;env&gt; &lt;config&gt;</td>
</tr>
</tbody>
</table>
<h4 id="parameters-2">Parameters</h4>
<table>
<thead>
<tr class="header">
<th>Property</th>
<th>Required</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>Env</td>
<td>Yes</td>
<td>Environment name to select JBoss instance</td>
</tr>
<tr class="even">
<td>Config</td>
<td>Yes</td>
<td>Configuration file to read the JBoss connection details for the specific environment</td>
</tr>
</tbody>
</table>
<h4 id="section-6" class="ListParagraph"></h4>
<h4 id="properties-used-2">Properties used</h4>
<table>
<thead>
<tr class="header">
<th>Property</th>
<th>Required</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>redhat.jboss.home</td>
<td>Yes</td>
<td>JBoss EAP home directory</td>
</tr>
<tr class="even">
<td>redhat.jboss.admin.user</td>
<td>Yes</td>
<td>management user name to connect to JBoss server</td>
</tr>
<tr class="odd">
<td>redhat.jboss.admin.password</td>
<td>Yes</td>
<td>Management user password to connect to JBoss server</td>
</tr>
</tbody>
</table>
<h4 id="section-7" class="ListParagraph"></h4>
<h4 id="example-configuration-2">Example configuration</h4>
<table>
<tbody>
<tr class="odd">
<td></td>
</tr>
<tr class="even">
<td><p>redhat.jboss.root.dir=C:/</p>
<p>redhat.jboss.home=${redhat.jboss.root.dir}/jboss-eap-6.4</p>
<p>redhat.jboss.zip=C:/installers/jboss-eap-6.4.0.zip</p>
<p>redhat.jboss.admin.user=adminj</p>
<p>redhat.jboss.admin.password=admin123</p></td>
</tr>
<tr class="odd">
<td></td>
</tr>
<tr class="even">
<td></td>
</tr>
<tr class="odd">
<td></td>
</tr>
</tbody>
</table>
<h4 id="example-output-2">Example output</h4>
<table>
<tbody>
<tr class="odd">
<td><p>Os_prompt&gt;ConfigNOW start_jboss local jboss_example</p>
<p>running jython</p>
<p>INFO =========================================================================</p>
<p>INFO ConfigNOW 4.3</p>
<p>INFO ConfigNOW command line version is available under open source licence and hence is available free for use up to 3</p>
<p>environments.</p>
<p>INFO If you are intending to use ConfigNOW for more than 3 environments, please get in touch with us via product@inte</p>
<p>graltech.com.au.</p>
<p>INFO =========================================================================</p>
<p>1.8.0_111</p>
<p>INFO Loading configuration from file: config\environments\local\jboss_example.properties</p>
<p>INFO WLST support: False</p>
<p>INFO Running command custom\commands\ant\jboss_commands.xml as ant target in build file: custom\commands\ant\jboss_com</p>
<p>mands.xml</p>
<p>start_jboss:</p>
<p>[echo] ---------------------------------------</p>
<p>[echo] - starting jboss</p>
<p>[echo] ---------------------------------------</p>
<p>[echo] server started successfully</p>
<p>INFO Command completed.</p>
<p>BUILD SUCCESS</p></td>
</tr>
</tbody>
</table>
<h3 id="section-8" class="ListParagraph"></h3>
<h3 id="stop_jboss">stop_jboss</h3>
<p>stop_jboss command stops the given JBoss standalone server.</p>
<h4 id="command-3">Command</h4>
<table>
<tbody>
<tr class="odd">
<td>ConfigNOW stop_jboss &lt;env&gt; &lt;config&gt;</td>
</tr>
</tbody>
</table>
<h4 id="parameters-3">Parameters</h4>
<table>
<thead>
<tr class="header">
<th>Property</th>
<th>Required</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>Env</td>
<td>Yes</td>
<td>Environment name to select JBoss instance</td>
</tr>
<tr class="even">
<td>Config</td>
<td>Yes</td>
<td>Configuration file to read the JBoss connection details for the specific environment</td>
</tr>
</tbody>
</table>
<h4 id="section-9" class="ListParagraph"></h4>
<h4 id="properties-used-3">Properties used</h4>
<table>
<thead>
<tr class="header">
<th>Property</th>
<th>Required</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>redhat.jboss.home</td>
<td>Yes</td>
<td>JBoss EAP home directory</td>
</tr>
<tr class="even">
<td>redhat.jboss.admin.user</td>
<td>Yes</td>
<td>management user name to connect to Jboss server</td>
</tr>
<tr class="odd">
<td>redhat.jboss.admin.password</td>
<td>Yes</td>
<td>Management user password to connect to Jboss server</td>
</tr>
</tbody>
</table>
<h4 id="section-10" class="ListParagraph"></h4>
<h4 id="example-configuration-3">Example configuration</h4>
<table>
<tbody>
<tr class="odd">
<td></td>
</tr>
<tr class="even">
<td><p>redhat.jboss.root.dir=C:/</p>
<p>redhat.jboss.home=${redhat.jboss.root.dir}/jboss-eap-6.4</p>
<p>redhat.jboss.zip=C:/installers/jboss-eap-6.4.0.zip</p>
<p>redhat.jboss.admin.user=adminj</p>
<p>redhat.jboss.admin.password=admin123</p></td>
</tr>
<tr class="odd">
<td></td>
</tr>
<tr class="even">
<td></td>
</tr>
<tr class="odd">
<td></td>
</tr>
</tbody>
</table>
<h4 id="example-output-3">Example output</h4>
<table>
<tbody>
<tr class="odd">
<td><p>Os_prompt&gt;ConfigNOW stop_jboss local jboss_example</p>
<p>running jython</p>
<p>INFO =========================================================================</p>
<p>INFO ConfigNOW 4.3</p>
<p>INFO ConfigNOW command line version is available under open source licence and hence is available free for use up to 3</p>
<p>environments.</p>
<p>INFO If you are intending to use ConfigNOW for more than 3 environments, please get in touch with us via product@inte</p>
<p>graltech.com.au.</p>
<p>INFO =========================================================================</p>
<p>1.8.0_111</p>
<p>INFO Loading configuration from file: config\environments\local\jboss_example.properties</p>
<p>INFO WLST support: False</p>
<p>INFO Running command custom\commands\ant\jboss_commands.xml as ant target in build file: custom\commands\ant\jboss_com</p>
<p>mands.xml</p>
<p>stop_jboss:</p>
<p>[echo] ---------------------------------------</p>
<p>[echo] - stopping jboss</p>
<p>[echo] ---------------------------------------</p>
<p>[jboss-cli] INFO [org.jboss.modules] JBoss Modules version 1.5.1.Final-redhat-1</p>
<p>[jboss-cli] WARN: can't find jboss-cli.xml. Using default configuration values.</p>
<p>[jboss-cli] INFO [org.xnio] XNIO version 3.3.6.Final-redhat-1</p>
<p>[jboss-cli] INFO [org.xnio.nio] XNIO NIO Implementation Version 3.3.6.Final-redhat-1</p>
<p>[jboss-cli] INFO [org.jboss.remoting] JBoss Remoting version 4.0.18.Final-redhat-1</p>
<p>[jboss-cli] INFO [org.jboss.as.cli.CommandContext] {&quot;outcome&quot; =&gt; &quot;success&quot;}</p>
<p>[jboss-cli] {&quot;outcome&quot; =&gt; &quot;success&quot;}</p>
<p>[echo] server stopped successfully</p>
<p>INFO Command completed.</p>
<p>BUILD SUCCESS</p></td>
</tr>
</tbody>
</table>
<h3 id="section-11" class="ListParagraph"></h3>
<h3 id="deploy_jboss_app">deploy_jboss_app</h3>
<p>deploy_jboss_app command deploys an application to local JBoss instance</p>
<h4 id="command-4">Command</h4>
<table>
<tbody>
<tr class="odd">
<td>ConfigNOW deploy_boss_app &lt;env&gt; &lt;config&gt;</td>
</tr>
</tbody>
</table>
<h4 id="parameters-4">Parameters</h4>
<table>
<thead>
<tr class="header">
<th>Property</th>
<th>Required</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>Env</td>
<td>Yes</td>
<td>Environment name to select JBoss instance</td>
</tr>
<tr class="even">
<td>Config</td>
<td>Yes</td>
<td>Configuration file to read the JBoss connection and deployment details for the specific environment</td>
</tr>
</tbody>
</table>
<h4 id="section-12" class="ListParagraph"></h4>
<h4 id="properties-used-4">Properties used</h4>
<table>
<thead>
<tr class="header">
<th>Property</th>
<th>Required</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>redhat.jboss.home</td>
<td>Yes</td>
<td>JBoss EAP home directory</td>
</tr>
<tr class="even">
<td>redhat.jboss.admin.user</td>
<td>Yes</td>
<td>management user name to connect to Jboss server</td>
</tr>
<tr class="odd">
<td>redhat.jboss.admin.password</td>
<td>Yes</td>
<td>Management user password to connect to JBoss server</td>
</tr>
<tr class="even">
<td>redhat.jboss.appdeployment.dir</td>
<td>Yes</td>
<td>Deployments directory of local JBoss server</td>
</tr>
<tr class="odd">
<td>redhat.jboss.appdeployment.war.location</td>
<td>Yes</td>
<td>Location of the war file to be deployed</td>
</tr>
<tr class="even">
<td>redhat.jboss.appdeployment.filename</td>
<td>Yes</td>
<td>Filename of the deployment archive</td>
</tr>
</tbody>
</table>
<h4 id="section-13" class="ListParagraph"></h4>
<h4 id="example-configuration-4">Example configuration</h4>
<table>
<tbody>
<tr class="odd">
<td></td>
</tr>
<tr class="even">
<td><p>redhat.jboss.admin.user=adminj</p>
<p>redhat.jboss.admin.password=admin123</p>
<p>redhat.jboss.appdeployment.dir=${redhat.jboss.home}/standalone/deployments</p>
<p>redhat.jboss.appdeployment.war.location=../../resources/examples</p>
<p>redhat.jboss.appdeployment.filename=sample.war</p></td>
</tr>
<tr class="odd">
<td></td>
</tr>
<tr class="even">
<td></td>
</tr>
<tr class="odd">
<td></td>
</tr>
</tbody>
</table>
<h4 id="example-output-4">Example output</h4>
<table>
<tbody>
<tr class="odd">
<td><p>Os_prompt&gt;ConfigNOW deploy_jboss_app local jboss_example</p>
<p>running jython</p>
<p>INFO =========================================================================</p>
<p>INFO ConfigNOW 4.3</p>
<p>INFO ConfigNOW command line version is available under open source licence and hence is available free for use up to 3</p>
<p>environments.</p>
<p>INFO If you are intending to use ConfigNOW for more than 3 environments, please get in touch with us via product@inte</p>
<p>graltech.com.au.</p>
<p>INFO =========================================================================</p>
<p>1.8.0_111</p>
<p>INFO Loading configuration from file: config\environments\local\jboss_example.properties</p>
<p>INFO WLST support: False</p>
<p>INFO Running command custom\commands\ant\jboss_commands.xml as ant target in build file: custom\commands\ant\jboss_com</p>
<p>mands.xml</p>
<p>deploy_jboss_app:</p>
<p>[copy] Copying 1 file to C:\EAP-7.0.0\standalone\deployments</p>
<p>[echo] start deployment ...</p>
<p>[touch] Creating C:\EAP-7.0.0\standalone\deployments\sample.war.dodeploy</p>
<p>[echo] sample.war is deployed successfully !</p>
<p>INFO Command completed.</p>
<p>BUILD SUCCESS</p></td>
</tr>
</tbody>
</table>
<h3 id="section-14" class="ListParagraph"></h3>
<h3 id="undeploy_jboss_app">undeploy_jboss_app</h3>
<p>undeploy_jboss_app command undeploys an application from local jboss instance</p>
<h4 id="command-5">Command</h4>
<table>
<tbody>
<tr class="odd">
<td>ConfigNOW undeploy_boss_app &lt;env&gt; &lt;config&gt;</td>
</tr>
</tbody>
</table>
<h4 id="parameters-5">Parameters</h4>
<table>
<thead>
<tr class="header">
<th>Property</th>
<th>Required</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>Env</td>
<td>Yes</td>
<td>Environment name to select JBoss instance</td>
</tr>
<tr class="even">
<td>Config</td>
<td>Yes</td>
<td>Configuration file to read the JBoss connection and deployment details for the specific environment</td>
</tr>
</tbody>
</table>
<h4 id="section-15" class="ListParagraph"></h4>
<h4 id="properties-used-5">Properties used</h4>
<table>
<thead>
<tr class="header">
<th>Property</th>
<th>Required</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>redhat.jboss.home</td>
<td>Yes</td>
<td>JBoss EAP home directory</td>
</tr>
<tr class="even">
<td>redhat.jboss.admin.user</td>
<td>Yes</td>
<td>management user name to connect to Jboss server</td>
</tr>
<tr class="odd">
<td>redhat.jboss.admin.password</td>
<td>Yes</td>
<td>Management user password to connect to Jboss server</td>
</tr>
<tr class="even">
<td>redhat.jboss.appdeployment.filename</td>
<td>Yes</td>
<td>Filename of the deployment archive</td>
</tr>
</tbody>
</table>
<h4 id="section-16" class="ListParagraph"></h4>
<h4 id="example-configuration-5">Example configuration</h4>
<table>
<tbody>
<tr class="odd">
<td></td>
</tr>
<tr class="even">
<td><p>redhat.jboss.admin.user=adminj</p>
<p>redhat.jboss.admin.password=admin123</p>
<p>redhat.jboss.appdeployment.dir=${redhat.jboss.home}/standalone/deployments</p>
<p>redhat.jboss.appdeployment.war.location=../../resources/examples</p>
<p>redhat.jboss.appdeployment.filename=sample.war</p></td>
</tr>
<tr class="odd">
<td></td>
</tr>
<tr class="even">
<td></td>
</tr>
<tr class="odd">
<td></td>
</tr>
</tbody>
</table>
<h4 id="example-output-5">Example output</h4>
<table>
<tbody>
<tr class="odd">
<td><p>Os_prompt&gt;ConfigNOW undeploy_jboss_app local jboss_example</p>
<p>running jython</p>
<p>INFO =========================================================================</p>
<p>INFO ConfigNOW 4.3</p>
<p>INFO ConfigNOW command line version is available under open source licence and hence is available free for use up to 3</p>
<p>environments.</p>
<p>INFO If you are intending to use ConfigNOW for more than 3 environments, please get in touch with us via product@inte</p>
<p>graltech.com.au.</p>
<p>INFO =========================================================================</p>
<p>1.8.0_111</p>
<p>INFO Loading configuration from file: config\environments\local\jboss_example.properties</p>
<p>INFO WLST support: False</p>
<p>INFO Running command custom\commands\ant\jboss_commands.xml as ant target in build file: custom\commands\ant\jboss_com</p>
<p>mands.xml</p>
<p>undeploy_jboss_app:</p>
<p>[delete] Deleting: C:\EAP-7.0.0\standalone\deployments\sample.war.deployed</p>
<p>[echo] sample.war is undeployed successfully !</p>
<p>INFO Command completed.</p>
<p>BUILD SUCCESS</p></td>
</tr>
</tbody>
</table>
<h3 id="section-17" class="ListParagraph"></h3>
<h3 id="list_deployed_apps">list_deployed_apps</h3>
<p>list_deployed_apps command lists all the application deployments in a jboss instance</p>
<h4 id="command-6">Command</h4>
<table>
<tbody>
<tr class="odd">
<td>ConfigNOW list_deployed_apps &lt;env&gt; &lt;config&gt;</td>
</tr>
</tbody>
</table>
<h4 id="parameters-6">Parameters</h4>
<table>
<thead>
<tr class="header">
<th>Property</th>
<th>Required</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>Env</td>
<td>Yes</td>
<td>Environment name to select JBoss instance</td>
</tr>
<tr class="even">
<td>Config</td>
<td>Yes</td>
<td>Configuration file to read the JBoss connection and deployment details for the specific environment</td>
</tr>
</tbody>
</table>
<h4 id="section-18" class="ListParagraph"></h4>
<h4 id="properties-used-6">Properties used</h4>
<table>
<thead>
<tr class="header">
<th>Property</th>
<th>Required</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>redhat.jboss.home</td>
<td>Yes</td>
<td>JBoss EAP home directory</td>
</tr>
<tr class="even">
<td>redhat.jboss.admin.user</td>
<td>Yes</td>
<td>management user name to connect to Jboss server</td>
</tr>
<tr class="odd">
<td>redhat.jboss.admin.password</td>
<td>Yes</td>
<td>Management user password to connect to Jboss server</td>
</tr>
</tbody>
</table>
<h4 id="section-19" class="ListParagraph"></h4>
<h4 id="example-configuration-6">Example configuration</h4>
<table>
<tbody>
<tr class="odd">
<td></td>
</tr>
<tr class="even">
<td><p>redhat.jboss.admin.user=adminj</p>
<p>redhat.jboss.admin.password=admin123</p></td>
</tr>
<tr class="odd">
<td></td>
</tr>
<tr class="even">
<td></td>
</tr>
<tr class="odd">
<td></td>
</tr>
</tbody>
</table>
<h4 id="example-output-6">Example output</h4>
<table>
<tbody>
<tr class="odd">
<td><p>Os_prompt&gt; ConfigNOW list_deployed_apps local jboss_example</p>
<p>running jython</p>
<p>INFO =========================================================================</p>
<p>INFO ConfigNOW 4.3</p>
<p>INFO ConfigNOW command line version is available under open source licence and hence is available free for use up to 3</p>
<p>environments.</p>
<p>INFO If you are intending to use ConfigNOW for more than 3 environments, please get in touch with us via product@inte</p>
<p>graltech.com.au.</p>
<p>INFO =========================================================================</p>
<p>1.8.0_111</p>
<p>INFO Loading configuration from file: config\environments\local\jboss_example.properties</p>
<p>INFO WLST support: False</p>
<p>INFO Running command custom\commands\ant\jboss_commands.xml as ant target in build file: custom\commands\ant\jboss_com</p>
<p>mands.xml</p>
<p>list_deployed_apps:</p>
<p>[echo] Listing Deployed applications from jBoss server .....</p>
<p>[jboss-cli] INFO [org.jboss.modules] JBoss Modules version 1.5.1.Final-redhat-1</p>
<p>[jboss-cli] WARN: can't find jboss-cli.xml. Using default configuration values.</p>
<p>[jboss-cli] INFO [org.xnio] XNIO version 3.3.6.Final-redhat-1</p>
<p>[jboss-cli] INFO [org.xnio.nio] XNIO NIO Implementation Version 3.3.6.Final-redhat-1</p>
<p>[jboss-cli] INFO [org.jboss.remoting] JBoss Remoting version 4.0.18.Final-redhat-1</p>
<p>[jboss-cli] ERROR [org.jboss.as.cli.CommandContext] NAME RUNTIME-NAME ENABLED STATUS</p>
<p>[jboss-cli] oracle oracle true OK</p>
<p>[jboss-cli] sample.war sample.war true OK</p>
<p>[jboss-cli]</p>
<p>[jboss-cli] NAME RUNTIME-NAME ENABLED STATUS</p>
<p>[jboss-cli] oracle oracle true OK</p>
<p>[jboss-cli] sample.war sample.war true OK</p>
<p>[jboss-cli]</p>
<p>[jboss-cli] Java Result: 1</p>
<p>INFO Command completed.</p>
<p>BUILD SUCCESS</p></td>
</tr>
</tbody>
</table>
<h3 id="remote_deploy_app">remote_deploy_app</h3>
<p>remote_deploy_app command deploys an application to remote jboss instance via jboss-cli</p>
<h4 id="command-7">Command</h4>
<table>
<tbody>
<tr class="odd">
<td>ConfigNOW remote_deploy_app &lt;env&gt; &lt;config&gt;</td>
</tr>
</tbody>
</table>
<h4 id="parameters-7">Parameters</h4>
<table>
<thead>
<tr class="header">
<th>Property</th>
<th>Required</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>Env</td>
<td>Yes</td>
<td>Environment name to select JBoss instance</td>
</tr>
<tr class="even">
<td>Config</td>
<td>Yes</td>
<td>Configuration file to read the JBoss connection and deployment details for the specific environment</td>
</tr>
</tbody>
</table>
<h4 id="section-20" class="ListParagraph"></h4>
<h4 id="properties-used-7">Properties used</h4>
<table>
<thead>
<tr class="header">
<th>Property</th>
<th>Required</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>redhat.jboss.home</td>
<td>Yes</td>
<td>JBoss EAP home directory</td>
</tr>
<tr class="even">
<td>redhat.jboss.admin.hostname</td>
<td>Yes</td>
<td>Hostname for remote JBoss server</td>
</tr>
<tr class="odd">
<td>redhat.jboss.admin.port</td>
<td>Yes</td>
<td>Port for remote JBoss server</td>
</tr>
<tr class="even">
<td>redhat.jboss.admin.user</td>
<td>Yes</td>
<td>management user name to connect to Jboss server</td>
</tr>
<tr class="odd">
<td>redhat.jboss.admin.password</td>
<td>Yes</td>
<td>Management user password to connect to Jboss server</td>
</tr>
<tr class="even">
<td>redhat.jboss.appdeployment.filename</td>
<td>Yes</td>
<td>filename of the deployment</td>
</tr>
<tr class="odd">
<td>redhat.jboss.appdeployment.war.location</td>
<td>Yes</td>
<td>Location of the war file</td>
</tr>
</tbody>
</table>
<h4 id="section-21" class="ListParagraph"></h4>
<h4 id="example-configuration-7">Example configuration</h4>
<table>
<tbody>
<tr class="odd">
<td></td>
</tr>
<tr class="even">
<td><p>redhat.jboss.admin.user=adminj</p>
<p>redhat.jboss.admin.password=admin123</p>
<p>redhat.jboss.admin.hostname=localhost</p>
<p>redhat.jboss.admin.port=9990</p>
<p>redhat.jboss.appdeployment.war.location=../../resources/examples</p>
<p>redhat.jboss.appdeployment.filename=sample.war</p></td>
</tr>
<tr class="odd">
<td></td>
</tr>
<tr class="even">
<td></td>
</tr>
<tr class="odd">
<td></td>
</tr>
</tbody>
</table>
<h4 id="example-output-7">Example output</h4>
<table>
<tbody>
<tr class="odd">
<td><p>Os_prompt&gt;ConfigNOW remote_deploy_app local jboss_example</p>
<p>running jython</p>
<p>INFO =========================================================================</p>
<p>INFO ConfigNOW 4.3</p>
<p>INFO ConfigNOW command line version is available under open source licence and hence is available free for use up to 3</p>
<p>environments.</p>
<p>INFO If you are intending to use ConfigNOW for more than 3 environments, please get in touch with us via product@inte</p>
<p>graltech.com.au.</p>
<p>INFO =========================================================================</p>
<p>1.8.0_111</p>
<p>INFO Loading configuration from file: config\environments\local\jboss_example.properties</p>
<p>INFO WLST support: False</p>
<p>INFO Running command custom\commands\ant\jboss_commands.xml as ant target in build file: custom\commands\ant\jboss_com</p>
<p>mands.xml</p>
<p>remote_deploy_app:</p>
<p>[jboss-cli] INFO [org.jboss.modules] JBoss Modules version 1.5.1.Final-redhat-1</p>
<p>[jboss-cli] WARN: can't find jboss-cli.xml. Using default configuration values.</p>
<p>[jboss-cli] INFO [org.xnio] XNIO version 3.3.6.Final-redhat-1</p>
<p>[jboss-cli] INFO [org.xnio.nio] XNIO NIO Implementation Version 3.3.6.Final-redhat-1</p>
<p>[jboss-cli] INFO [org.jboss.remoting] JBoss Remoting version 4.0.18.Final-redhat-1</p>
<p>[echo] sample.war is deployed successfully !</p>
<p>INFO Command completed.</p>
<p>BUILD SUCCESS</p></td>
</tr>
</tbody>
</table>
<h3 id="remote_undeploy_app">remote_undeploy_app</h3>
<p>remote_undeploy_app command undeploys an application from remote jboss instance via jboss-cli</p>
<h4 id="command-8">Command</h4>
<table>
<tbody>
<tr class="odd">
<td>ConfigNOW remote_undeploy_app &lt;env&gt; &lt;config&gt;</td>
</tr>
</tbody>
</table>
<h4 id="parameters-8">Parameters</h4>
<table>
<thead>
<tr class="header">
<th>Property</th>
<th>Required</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>Env</td>
<td>Yes</td>
<td>Environment name to select JBoss instance</td>
</tr>
<tr class="even">
<td>Config</td>
<td>Yes</td>
<td>Configuration file to read the JBoss connection and deployment details for the specific environment</td>
</tr>
</tbody>
</table>
<h4 id="section-22" class="ListParagraph"></h4>
<h4 id="properties-used-8">Properties used</h4>
<table>
<thead>
<tr class="header">
<th>Property</th>
<th>Required</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>redhat.jboss.home</td>
<td>Yes</td>
<td>JBoss EAP home directory</td>
</tr>
<tr class="even">
<td>redhat.jboss.admin.hostname</td>
<td>Yes</td>
<td>Hostname for remote JBoss server</td>
</tr>
<tr class="odd">
<td>redhat.jboss.admin.port</td>
<td>Yes</td>
<td>Port for remote JBoss server</td>
</tr>
<tr class="even">
<td>redhat.jboss.admin.user</td>
<td>Yes</td>
<td>management user name to connect to Jboss server</td>
</tr>
<tr class="odd">
<td>redhat.jboss.admin.password</td>
<td>Yes</td>
<td>Management user password to connect to Jboss server</td>
</tr>
<tr class="even">
<td>redhat.jboss.appdeployment.filename</td>
<td>Yes</td>
<td>Name of the deployment file</td>
</tr>
</tbody>
</table>
<h4 id="section-23" class="ListParagraph"></h4>
<h4 id="example-configuration-8">Example configuration</h4>
<table>
<tbody>
<tr class="odd">
<td></td>
</tr>
<tr class="even">
<td><p>redhat.jboss.admin.user=adminj</p>
<p>redhat.jboss.admin.password=admin123</p>
<p>redhat.jboss.admin.hostname=localhost</p>
<p>redhat.jboss.admin.port=9990</p>
<p>redhat.jboss.appdeployment.war.location=../../resources/examples</p>
<p>redhat.jboss.appdeployment.filename=sample.war</p></td>
</tr>
<tr class="odd">
<td></td>
</tr>
<tr class="even">
<td></td>
</tr>
<tr class="odd">
<td></td>
</tr>
</tbody>
</table>
<h4 id="example-output-8">Example output</h4>
<table>
<tbody>
<tr class="odd">
<td><p>Os_prompt&gt;ConfigNOW remote_undeploy_app local jboss_example</p>
<p>running jython</p>
<p>INFO =========================================================================</p>
<p>INFO ConfigNOW 4.3</p>
<p>INFO ConfigNOW command line version is available under open source licence and hence is available free for use up to 3</p>
<p>environments.</p>
<p>INFO If you are intending to use ConfigNOW for more than 3 environments, please get in touch with us via product@inte</p>
<p>graltech.com.au.</p>
<p>INFO =========================================================================</p>
<p>1.8.0_111</p>
<p>INFO Loading configuration from file: config\environments\local\jboss_example.properties</p>
<p>INFO WLST support: False</p>
<p>INFO Running command custom\commands\ant\jboss_commands.xml as ant target in build file: custom\commands\ant\jboss_com</p>
<p>mands.xml</p>
<p>remote_undeploy_app:</p>
<p>[jboss-cli] INFO [org.jboss.modules] JBoss Modules version 1.5.1.Final-redhat-1</p>
<p>[jboss-cli] WARN: can't find jboss-cli.xml. Using default configuration values.</p>
<p>[jboss-cli] INFO [org.xnio] XNIO version 3.3.6.Final-redhat-1</p>
<p>[jboss-cli] INFO [org.xnio.nio] XNIO NIO Implementation Version 3.3.6.Final-redhat-1</p>
<p>[jboss-cli] INFO [org.jboss.remoting] JBoss Remoting version 4.0.18.Final-redhat-1</p>
<p>[echo] sample.war is undeployed successfully !</p>
<p>INFO Command completed.</p>
<p>BUILD SUCCESS</p></td>
</tr>
</tbody>
</table>
<h3 id="run_cli">run_cli</h3>
<p>Run_cli command executes a cli script against a remote jboss instance via jboss-cli –f option</p>
<h4 id="command-9">Command</h4>
<table>
<tbody>
<tr class="odd">
<td>ConfigNOW run_cli &lt;env&gt; &lt;config&gt;</td>
</tr>
</tbody>
</table>
<h4 id="parameters-9">Parameters</h4>
<table>
<thead>
<tr class="header">
<th>Property</th>
<th>Required</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>Env</td>
<td>Yes</td>
<td>Environment name to select JBoss instance</td>
</tr>
<tr class="even">
<td>Config</td>
<td>Yes</td>
<td>Configuration file to read the JBoss connection and deployment details for the specific environment</td>
</tr>
</tbody>
</table>
<h4 id="section-24" class="ListParagraph"></h4>
<h4 id="properties-used-9">Properties used</h4>
<table>
<thead>
<tr class="header">
<th>Property</th>
<th>Required</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>redhat.jboss.admin.hostname</td>
<td>Yes</td>
<td>Hostname for remote JBoss server</td>
</tr>
<tr class="even">
<td>redhat.jboss.admin.port</td>
<td>Yes</td>
<td>Port for remote JBoss server</td>
</tr>
<tr class="odd">
<td>redhat.jboss.admin.user</td>
<td>Yes</td>
<td>management user name to connect to Jboss server</td>
</tr>
<tr class="even">
<td>redhat.jboss.admin.password</td>
<td>Yes</td>
<td>Management user password to connect to Jboss server</td>
</tr>
<tr class="odd">
<td>redhat.jboss.custom.cli.script</td>
<td>Yes</td>
<td>Jboss cli script to execute</td>
</tr>
</tbody>
</table>
<h4 id="section-25" class="ListParagraph"></h4>
<h4 id="example-configuration-9">Example configuration</h4>
<table>
<tbody>
<tr class="odd">
<td></td>
</tr>
<tr class="even">
<td><p>redhat.jboss.admin.user=adminj</p>
<p>redhat.jboss.admin.password=admin123</p>
<p>redhat.jboss.admin.hostname=localhost</p>
<p>redhat.jboss.admin.port=9990</p>
<p>redhat.jboss.custom.cli.script=create_datasource.cli</p></td>
</tr>
<tr class="odd">
<td></td>
</tr>
<tr class="even">
<td></td>
</tr>
<tr class="odd">
<td></td>
</tr>
</tbody>
</table>
<h4 id="example-output-9">Example output</h4>
<table>
<tbody>
<tr class="odd">
<td><p>Os_prompt &gt;ConfigNOW run_cli local jboss_example</p>
<p>running jython</p>
<p>INFO =========================================================================</p>
<p>INFO ConfigNOW 4.3</p>
<p>INFO ConfigNOW command line version is available under open source licence and hence is available free for use up to 3</p>
<p>environments.</p>
<p>INFO If you are intending to use ConfigNOW for more than 3 environments, please get in touch with us via product@inte</p>
<p>graltech.com.au.</p>
<p>INFO =========================================================================</p>
<p>1.8.0_111</p>
<p>INFO Loading configuration from file: config\environments\local\jboss_example.properties</p>
<p>INFO WLST support: False</p>
<p>INFO Running command custom\commands\ant\jboss_commands.xml as ant target in build file: custom\commands\ant\jboss_com</p>
<p>mands.xml</p>
<p>run_cli:</p>
<p>[jboss-cli] INFO [org.jboss.modules] JBoss Modules version 1.5.1.Final-redhat-1</p>
<p>[jboss-cli] WARN: can't find jboss-cli.xml. Using default configuration values.</p>
<p>[jboss-cli] INFO [org.xnio] XNIO version 3.3.6.Final-redhat-1</p>
<p>[jboss-cli] INFO [org.xnio.nio] XNIO NIO Implementation Version 3.3.6.Final-redhat-1</p>
<p>[jboss-cli] INFO [org.jboss.remoting] JBoss Remoting version 4.0.18.Final-redhat-1</p>
<p>INFO Command completed.</p>
<p>BUILD SUCCESS</p></td>
</tr>
</tbody>
</table>
<h3 id="configure_datasource">configure_datasource</h3>
<p>Configure_datasource command configures a datasource and associated drivers in a remote jboss instance via jboss-cli</p>
<h4 id="command-10">Command</h4>
<table>
<tbody>
<tr class="odd">
<td>ConfigNOW configure_datasource &lt;env&gt; &lt;config&gt;</td>
</tr>
</tbody>
</table>
<h4 id="parameters-10">Parameters</h4>
<table>
<thead>
<tr class="header">
<th>Property</th>
<th>Required</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>Env</td>
<td>Yes</td>
<td>Environment name to select JBoss instance</td>
</tr>
<tr class="even">
<td>Config</td>
<td>Yes</td>
<td>Configuration file to read the JBoss connection and datasource details for the specific environment</td>
</tr>
</tbody>
</table>
<h4 id="section-26" class="ListParagraph"></h4>
<h4 id="properties-used-10">Properties used</h4>
<table>
<thead>
<tr class="header">
<th>Property</th>
<th>Required</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>redhat.jboss.admin.hostname</td>
<td>Yes</td>
<td>Hostname for remote JBoss server</td>
</tr>
<tr class="even">
<td>redhat.jboss.admin.port</td>
<td>Yes</td>
<td>Port for remote JBoss server</td>
</tr>
<tr class="odd">
<td>redhat.jboss.admin.user</td>
<td>Yes</td>
<td>management user name to connect to Jboss server</td>
</tr>
<tr class="even">
<td>redhat.jboss.admin.password</td>
<td>Yes</td>
<td>Management user password to connect to Jboss server</td>
</tr>
<tr class="odd">
<td>redhat.jboss.jdbc.datasources</td>
<td>Yes</td>
<td>List of all datasources</td>
</tr>
<tr class="even">
<td>redhat.jboss.jdbc.MyOracleDS.name</td>
<td>Yes</td>
<td>Datasource name</td>
</tr>
<tr class="odd">
<td>redhat.jboss.jdbc.MyOracleDS.Jndi</td>
<td>Yes</td>
<td>JNDI name for the new datasource</td>
</tr>
<tr class="even">
<td>redhat.jboss.jdbc.MyOracleDS.url</td>
<td>Yes</td>
<td>Connection URL for the database</td>
</tr>
<tr class="odd">
<td>redhat.jboss.jdbc.MyOracleDS.username</td>
<td>Yes</td>
<td>Database Username</td>
</tr>
<tr class="even">
<td>redhat.jboss.jdbc.MyOracleDS.password</td>
<td>Yes</td>
<td>Database Password</td>
</tr>
</tbody>
</table>
<h4 id="section-27" class="ListParagraph"></h4>
<h4 id="example-configuration-10">Example configuration</h4>
<table>
<tbody>
<tr class="odd">
<td></td>
</tr>
<tr class="even">
<td><p>redhat.jboss.admin.user=adminj</p>
<p>redhat.jboss.admin.password=admin123</p>
<p>redhat.jboss.admin.hostname=localhost</p>
<p>redhat.jboss.admin.port=9990</p>
<p>redhat.jboss.jdbc.datasources=MyOracleDS</p>
<p>redhat.jboss.jdbc.MyOracleDS.name=myoracleds1</p>
<p>redhat.jboss.jdbc.MyOracleDS.Jndi=myoracleds</p>
<p>redhat.jboss.jdbc.MyOracleDS.url=${oracle_ds_url}</p>
<p>redhat.jboss.jdbc.MyOracleDS.username=oracle</p>
<p>redhat.jboss.jdbc.MyOracleDS.password=oracle</p></td>
</tr>
<tr class="odd">
<td></td>
</tr>
<tr class="even">
<td></td>
</tr>
<tr class="odd">
<td></td>
</tr>
</tbody>
</table>
<h4 id="example-output-10">Example output</h4>
<table>
<tbody>
<tr class="odd">
<td><p>Os_prompt &gt;ConfigNOW configure_datasource local jboss_example</p>
<p>running jython</p>
<p>INFO =========================================================================</p>
<p>INFO ConfigNOW 4.3</p>
<p>INFO ConfigNOW command line version is available under open source licence and hence is available free for use up to 3</p>
<p>environments.</p>
<p>INFO If you are intending to use ConfigNOW for more than 3 environments, please get in touch with us via product@inte</p>
<p>graltech.com.au.</p>
<p>INFO =========================================================================</p>
<p>1.8.0_111</p>
<p>INFO Loading configuration from file: config\environments\local\jboss_example.properties</p>
<p>INFO WLST support: False</p>
<p>INFO Running command custom\commands\ant\jboss_commands.xml as ant target in build file: custom\commands\ant\jboss_com</p>
<p>mands.xml</p>
<p>configure_datasource:</p>
<p>[jboss-cli] INFO [org.jboss.modules] JBoss Modules version 1.5.1.Final-redhat-1</p>
<p>[jboss-cli] WARN: can't find jboss-cli.xml. Using default configuration values.</p>
<p>[jboss-cli] INFO [org.xnio] XNIO version 3.3.6.Final-redhat-1</p>
<p>[jboss-cli] INFO [org.xnio.nio] XNIO NIO Implementation Version 3.3.6.Final-redhat-1</p>
<p>[jboss-cli] INFO [org.jboss.remoting] JBoss Remoting version 4.0.18.Final-redhat-1</p>
<p>[jboss-cli] INFO [org.jboss.modules] JBoss Modules version 1.5.1.Final-redhat-1</p>
<p>[jboss-cli] WARN: can't find jboss-cli.xml. Using default configuration values.</p>
<p>[jboss-cli] INFO [org.xnio] XNIO version 3.3.6.Final-redhat-1</p>
<p>[jboss-cli] INFO [org.xnio.nio] XNIO NIO Implementation Version 3.3.6.Final-redhat-1</p>
<p>[jboss-cli] INFO [org.jboss.remoting] JBoss Remoting version 4.0.18.Final-redhat-1</p>
<p>[jboss-cli] ERROR [org.jboss.as.cli.CommandContext] WFLYCTL0216: Management resource '[</p>
<p>[jboss-cli] (&quot;subsystem&quot; =&gt; &quot;datasources&quot;),</p>
<p>[jboss-cli] (&quot;data-source&quot; =&gt; &quot;myoracleds2&quot;)</p>
<p>[jboss-cli] ]' not found</p>
<p>[jboss-cli] WFLYCTL0216: Management resource '[</p>
<p>[jboss-cli] (&quot;subsystem&quot; =&gt; &quot;datasources&quot;),</p>
<p>[jboss-cli] (&quot;data-source&quot; =&gt; &quot;myoracleds2&quot;)</p>
<p>[jboss-cli] ]' not found</p>
<p>[jboss-cli] Java Result: 1</p>
<p>[jboss-cli] INFO [org.jboss.modules] JBoss Modules version 1.5.1.Final-redhat-1</p>
<p>[jboss-cli] WARN: can't find jboss-cli.xml. Using default configuration values.</p>
<p>[jboss-cli] INFO [org.xnio] XNIO version 3.3.6.Final-redhat-1</p>
<p>[jboss-cli] INFO [org.xnio.nio] XNIO NIO Implementation Version 3.3.6.Final-redhat-1</p>
<p>[jboss-cli] INFO [org.jboss.remoting] JBoss Remoting version 4.0.18.Final-redhat-1</p>
<p>[echo] Datasource myoracleds2 successfully deployed</p>
<p>[echo] Enabling Datasource myoracleds2</p>
<p>[jboss-cli] INFO [org.jboss.modules] JBoss Modules version 1.5.1.Final-redhat-1</p>
<p>[jboss-cli] WARN: can't find jboss-cli.xml. Using default configuration values.</p>
<p>[jboss-cli] INFO [org.xnio] XNIO version 3.3.6.Final-redhat-1</p>
<p>[jboss-cli] INFO [org.xnio.nio] XNIO NIO Implementation Version 3.3.6.Final-redhat-1</p>
<p>[jboss-cli] INFO [org.jboss.remoting] JBoss Remoting version 4.0.18.Final-redhat-1</p>
<p>[jboss-cli] INFO [org.jboss.as.cli.CommandContext] operation-requires-reload: true</p>
<p>[jboss-cli] process-state: reload-required</p>
<p>[jboss-cli] operation-requires-reload: true</p>
<p>[jboss-cli] process-state: reload-required</p>
<p>INFO Command completed.</p>
<p>BUILD SUCCESS</p></td>
</tr>
</tbody>
</table>
<h3 id="section-28" class="ListParagraph"></h3>
<h2 id="fuse-commands">Fuse commands</h2>
<p>Each Fuse command is listed in the following section with parameters and properties used, as well as example output.</p>
<h3 id="install_fuse">install_fuse</h3>
<p>Install_fuse command installs Jboss Fuse from a zip file to the nominated location.</p>
<h4 id="command-11">Command</h4>
<table>
<tbody>
<tr class="odd">
<td>ConfigNOW install_fuse &lt;env&gt; &lt;config&gt;</td>
</tr>
</tbody>
</table>
<h4 id="parameters-11">Parameters</h4>
<table>
<thead>
<tr class="header">
<th>Property</th>
<th>Required</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>Env</td>
<td>Yes</td>
<td>Environment to use to pickup properties file from</td>
</tr>
<tr class="even">
<td>Config</td>
<td>Yes</td>
<td>Configuration file to read the installation properties</td>
</tr>
</tbody>
</table>
<h4 id="section-29" class="ListParagraph"></h4>
<h4 id="properties-used-11">Properties used</h4>
<table>
<thead>
<tr class="header">
<th>Property</th>
<th>Required</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>redhat.fuse.root.dir</td>
<td>Yes</td>
<td>JBoss Fuse home directory</td>
</tr>
<tr class="even">
<td>redhat.fuse.home</td>
<td>Yes</td>
<td>Jboss Fuse home directory</td>
</tr>
<tr class="odd">
<td>redhat.fuse.zip</td>
<td>Yes</td>
<td>Location of the Jboss fuse installer</td>
</tr>
</tbody>
</table>
<h4 id="section-30" class="ListParagraph"></h4>
<h4 id="example-configuration-11">Example configuration</h4>
<table>
<tbody>
<tr class="odd">
<td></td>
</tr>
<tr class="even">
<td><p>redhat.fuse.root.dir=C:/jboss_fuse</p>
<p>redhat.fuse.home=${redhat.fuse.root.dir}/jboss-fuse-6.2.1.redhat-084</p>
<p>redhat.fuse.zip=C:/installers/jboss-fuse-full-6.2.1.redhat-084.zip</p></td>
</tr>
<tr class="odd">
<td></td>
</tr>
<tr class="even">
<td></td>
</tr>
<tr class="odd">
<td></td>
</tr>
</tbody>
</table>
<h4 id="example-output-11">Example output</h4>
<table>
<tbody>
<tr class="odd">
<td><p>Os_prompt &gt; ConfigNOW install_fuse local fuse_example</p>
<p>running jython</p>
<p>INFO =========================================================================</p>
<p>INFO ConfigNOW 4.3</p>
<p>INFO ConfigNOW command line version is available under open source licence and hence is available free for use up to 3</p>
<p>environments.</p>
<p>INFO If you are intending to use ConfigNOW for more than 3 environments, please get in touch with us via product@inte</p>
<p>graltech.com.au.</p>
<p>INFO =========================================================================</p>
<p>1.8.0_111</p>
<p>INFO Loading configuration from file: config\environments\local\fuse_example.properties</p>
<p>INFO WLST support: False</p>
<p>INFO Running command custom\commands\ant\fuse_commands.xml as ant target in build file: custom\commands\ant\fuse_comma</p>
<p>nds.xml</p>
<p>install_fuse:</p>
<p>[unzip] Expanding: C:\installers\jboss-fuse-full-6.2.1.redhat-084.zip into C:\jboss_fuse</p>
<p>[echo] JBoss Fuse installed successfully at C:/jboss_fuse/jboss-fuse-6.2.1.redhat-084.</p>
<p>INFO Command completed.</p>
<p>BUILD SUCCESS</p></td>
</tr>
</tbody>
</table>
<h3 id="section-31" class="ListParagraph"></h3>
<h3 id="status_fuse">status_fuse</h3>
<p>status_fuse command checks the status of the Jboss Fuse.</p>
<h4 id="command-12">Command</h4>
<table>
<tbody>
<tr class="odd">
<td>ConfigNOW status_fuse &lt;env&gt; &lt;config&gt;</td>
</tr>
</tbody>
</table>
<h4 id="parameters-12">Parameters</h4>
<table>
<thead>
<tr class="header">
<th>Property</th>
<th>Required</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>Env</td>
<td>Yes</td>
<td>Environment to use to pickup properties file from</td>
</tr>
<tr class="even">
<td>Config</td>
<td>Yes</td>
<td>Configuration file to read the installation properties</td>
</tr>
</tbody>
</table>
<h4 id="section-32" class="ListParagraph"></h4>
<h4 id="properties-used-12">Properties used</h4>
<table>
<thead>
<tr class="header">
<th>Property</th>
<th>Required</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>redhat.fuse.admin.hostname</td>
<td>Yes</td>
<td>Hostname for connecting to Jboss fuse server</td>
</tr>
<tr class="even">
<td>redhat.fuse.admin.port</td>
<td>Yes</td>
<td>Port number to connect to Jboss Fuse server</td>
</tr>
<tr class="odd">
<td>redhat.fuse.admin.user</td>
<td>Yes</td>
<td>Admin user to connect to Fuse management interface</td>
</tr>
<tr class="even">
<td>redhat.fuse.admin.password</td>
<td>Yes</td>
<td>Password for admin user</td>
</tr>
</tbody>
</table>
<h4 id="section-33" class="ListParagraph"></h4>
<h4 id="example-configuration-12">Example configuration</h4>
<table>
<tbody>
<tr class="odd">
<td></td>
</tr>
<tr class="even">
<td><p>redhat.fuse.admin.password=redhat01$</p>
<p>redhat.fuse.admin.user=admin</p>
<p>redhat.fuse.admin.hostname=localhost</p>
<p>redhat.fuse.admin.port=8181</p>
<p>redhat.fuse.admin.url=http://${redhat.fuse.admin.hostname}:${redhat.fuse.admin.port}</p></td>
</tr>
<tr class="odd">
<td></td>
</tr>
<tr class="even">
<td></td>
</tr>
<tr class="odd">
<td></td>
</tr>
</tbody>
</table>
<h4 id="example-output-12">Example output</h4>
<table>
<tbody>
<tr class="odd">
<td><p>Os_prompt &gt; ConfigNOW status_fuse local fuse_example</p>
<p>running jython</p>
<p>INFO =========================================================================</p>
<p>INFO ConfigNOW 4.3</p>
<p>INFO ConfigNOW command line version is available under open source licence and hence is available free for use up to 3</p>
<p>environments.</p>
<p>INFO If you are intending to use ConfigNOW for more than 3 environments, please get in touch with us via product@inte</p>
<p>graltech.com.au.</p>
<p>INFO =========================================================================</p>
<p>1.8.0_111</p>
<p>INFO Loading configuration from file: config\environments\local\fuse_example.properties</p>
<p>INFO WLST support: False</p>
<p>INFO Running command custom\commands\ant\fuse_commands.xml as ant target in build file: custom\commands\ant\fuse_comma</p>
<p>nds.xml</p>
<p>status_fuse:</p>
<p>[echo] Checking JBoss Fuse Status</p>
<p>[echo] Server not running.</p>
<p>INFO Command completed.</p>
<p>BUILD SUCCESS</p></td>
</tr>
</tbody>
</table>
<h3 id="section-34" class="ListParagraph"></h3>
<h3 id="stop_fuse">stop_fuse</h3>
<p>stop_fuse command stops the Jboss Fuse server.</p>
<h4 id="command-13">Command</h4>
<table>
<tbody>
<tr class="odd">
<td>ConfigNOW stop_fuse &lt;env&gt; &lt;config&gt;</td>
</tr>
</tbody>
</table>
<h4 id="parameters-13">Parameters</h4>
<table>
<thead>
<tr class="header">
<th>Property</th>
<th>Required</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>Env</td>
<td>Yes</td>
<td>Environment to use to pickup properties file from</td>
</tr>
<tr class="even">
<td>Config</td>
<td>Yes</td>
<td>Configuration file to read the installation properties</td>
</tr>
</tbody>
</table>
<h4 id="section-35" class="ListParagraph"></h4>
<h4 id="properties-used-13">Properties used</h4>
<table>
<thead>
<tr class="header">
<th>Property</th>
<th>Required</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>redhat.fuse.admin.hostname</td>
<td>Yes</td>
<td>Hostname for connecting to Jboss fuse server</td>
</tr>
<tr class="even">
<td>redhat.fuse.admin.port</td>
<td>Yes</td>
<td>Port number to connect to Jboss Fuse server</td>
</tr>
<tr class="odd">
<td>redhat.fuse.admin.user</td>
<td>Yes</td>
<td>Admin user to connect to Fuse management interface</td>
</tr>
<tr class="even">
<td>redhat.fuse.admin.password</td>
<td>Yes</td>
<td>Password for admin user</td>
</tr>
</tbody>
</table>
<h4 id="section-36" class="ListParagraph"></h4>
<h4 id="example-configuration-13">Example configuration</h4>
<table>
<tbody>
<tr class="odd">
<td></td>
</tr>
<tr class="even">
<td><p>redhat.fuse.admin.password=redhat01$</p>
<p>redhat.fuse.admin.user=admin</p>
<p>redhat.fuse.admin.hostname=localhost</p>
<p>redhat.fuse.admin.port=8181</p>
<p>redhat.fuse.admin.url=http://${redhat.fuse.admin.hostname}:${redhat.fuse.admin.port}</p></td>
</tr>
<tr class="odd">
<td></td>
</tr>
<tr class="even">
<td></td>
</tr>
<tr class="odd">
<td></td>
</tr>
</tbody>
</table>
<h4 id="example-output-13">Example output</h4>
<table>
<tbody>
<tr class="odd">
<td><p>Os_prompt &gt; ConfigNOW stop_fuse local fuse_example</p>
<p>running jython</p>
<p>INFO =========================================================================</p>
<p>INFO ConfigNOW 4.3</p>
<p>INFO ConfigNOW command line version is available under open source licence and hence is available free for use up to 3</p>
<p>environments.</p>
<p>INFO If you are intending to use ConfigNOW for more than 3 environments, please get in touch with us via product@inte</p>
<p>graltech.com.au.</p>
<p>INFO =========================================================================</p>
<p>1.8.0_111</p>
<p>INFO Loading configuration from file: config\environments\local\fuse_example.properties</p>
<p>INFO WLST support: False</p>
<p>INFO Running command custom\commands\ant\fuse_commands.xml as ant target in build file: custom\commands\ant\fuse_comma</p>
<p>nds.xml</p>
<p>stop_fuse:</p>
<p>[echo] ---------------------------------------</p>
<p>[echo] =========== Stopping JBoss Fuse ===========</p>
<p>[echo] ---------------------------------------</p>
<p>[echo] Executing JBoss Fuse Stop Script...</p>
<p>[exec] karaf.bat: Ignoring predefined value for KARAF_HOME</p>
<p>[exec] Java HotSpot(TM) 64-Bit Server VM warning: ignoring option PermSize=128M; support was removed in 8.0</p>
<p>[exec] Java HotSpot(TM) 64-Bit Server VM warning: ignoring option MaxPermSize=256M; support was removed in 8.0</p>
<p>[echo] Server successfully shut down.</p>
<p>INFO Command completed.</p>
<p>BUILD SUCCESS</p></td>
</tr>
</tbody>
</table>
<h3 id="section-37" class="ListParagraph"></h3>
<h3 id="start_karaf_session">start_karaf_session</h3>
<p>start_karaf_session command starts a Karaf session for the given Jboss Fuse server.</p>
<h4 id="command-14">Command</h4>
<table>
<tbody>
<tr class="odd">
<td>ConfigNOW start_karaf_session &lt;env&gt; &lt;config&gt;</td>
</tr>
</tbody>
</table>
<h4 id="parameters-14">Parameters</h4>
<table>
<thead>
<tr class="header">
<th>Property</th>
<th>Required</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>Env</td>
<td>Yes</td>
<td>Environment to use to pickup properties file from</td>
</tr>
<tr class="even">
<td>Config</td>
<td>Yes</td>
<td>Configuration file to read the installation properties</td>
</tr>
</tbody>
</table>
<h4 id="section-38" class="ListParagraph"></h4>
<h4 id="properties-used-14">Properties used</h4>
<table>
<thead>
<tr class="header">
<th>Property</th>
<th>Required</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>redhat.fuse.admin.hostname</td>
<td>Yes</td>
<td>Hostname for connecting to Jboss fuse server</td>
</tr>
<tr class="even">
<td>redhat.fuse.admin.port</td>
<td>Yes</td>
<td>Port number to connect to Jboss Fuse server</td>
</tr>
<tr class="odd">
<td>redhat.fuse.admin.user</td>
<td>Yes</td>
<td>Admin user to connect to Fuse management interface</td>
</tr>
<tr class="even">
<td>redhat.fuse.admin.password</td>
<td>Yes</td>
<td>Password for admin user</td>
</tr>
</tbody>
</table>
<h4 id="section-39" class="ListParagraph"></h4>
<h4 id="example-configuration-14">Example configuration</h4>
<table>
<tbody>
<tr class="odd">
<td></td>
</tr>
<tr class="even">
<td><p>redhat.fuse.admin.password=redhat01$</p>
<p>redhat.fuse.admin.user=admin</p>
<p>redhat.fuse.admin.hostname=localhost</p>
<p>redhat.fuse.admin.port=8181</p>
<p>redhat.fuse.admin.url=http://${redhat.fuse.admin.hostname}:${redhat.fuse.admin.port}</p></td>
</tr>
<tr class="odd">
<td></td>
</tr>
</tbody>
</table>
<h4 id="example-output-14">Example output</h4>
<table>
<tbody>
<tr class="odd">
<td><p>Os_prompt &gt; ConfigNOW start_karaf_session local fuse_example</p>
<p>running jython</p>
<p>INFO =========================================================================</p>
<p>INFO ConfigNOW 4.3</p>
<p>INFO ConfigNOW command line version is available under open source licence and hence is available free for use up to 3</p>
<p>environments.</p>
<p>INFO If you are intending to use ConfigNOW for more than 3 environments, please get in touch with us via product@inte</p>
<p>graltech.com.au.</p>
<p>INFO =========================================================================</p>
<p>1.8.0_111</p>
<p>INFO Loading configuration from file: config\environments\local\fuse_example.properties</p>
<p>INFO WLST support: False</p>
<p>INFO Running command custom\commands\ant\fuse_commands.xml as ant target in build file: custom\commands\ant\fuse_comma</p>
<p>nds.xml</p>
<p>start_karaf_session:</p>
<p>INFO Command completed.</p>
<p>BUILD SUCCESS</p></td>
</tr>
</tbody>
</table>
<h3 id="section-40" class="ListParagraph"></h3>
<h3 id="deploy_fuse_app">deploy_fuse_app</h3>
<p>deploy_fuse_app command deploys the given application to the nominated Jboss Fuse server.</p>
<h4 id="command-15">Command</h4>
<table>
<tbody>
<tr class="odd">
<td>ConfigNOW deploy_fuse_app &lt;env&gt; &lt;config&gt;</td>
</tr>
</tbody>
</table>
<h4 id="parameters-15">Parameters</h4>
<table>
<thead>
<tr class="header">
<th>Property</th>
<th>Required</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>Env</td>
<td>Yes</td>
<td>Environment to use to pickup properties file from</td>
</tr>
<tr class="even">
<td>Config</td>
<td>Yes</td>
<td>Configuration file to read the installation properties</td>
</tr>
</tbody>
</table>
<h4 id="section-41" class="ListParagraph"></h4>
<h4 id="properties-used-15">Properties used</h4>
<table>
<thead>
<tr class="header">
<th>Property</th>
<th>Required</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>redhat.fuse.admin.hostname</td>
<td>Yes</td>
<td>Hostname for connecting to Jboss fuse server</td>
</tr>
<tr class="even">
<td>redhat.fuse.admin.port</td>
<td>Yes</td>
<td>Port number to connect to Jboss Fuse server</td>
</tr>
<tr class="odd">
<td>redhat.fuse.admin.user</td>
<td>Yes</td>
<td>Admin user to connect to Fuse management interface</td>
</tr>
<tr class="even">
<td>redhat.fuse.admin.password</td>
<td>Yes</td>
<td>Password for admin user</td>
</tr>
<tr class="odd">
<td>redhat.fuse.appdeployment.filename</td>
<td>Yes</td>
<td>Deployment filename</td>
</tr>
<tr class="even">
<td>redhat.fuse.appdeployment.war.location</td>
<td>Yes</td>
<td>Location of the deployment file</td>
</tr>
</tbody>
</table>
<h4 id="section-42" class="ListParagraph"></h4>
<h4 id="example-configuration-15">Example configuration</h4>
<table>
<tbody>
<tr class="odd">
<td></td>
</tr>
<tr class="even">
<td><p>redhat.fuse.admin.password=redhat01$</p>
<p>redhat.fuse.admin.user=admin</p>
<p>redhat.fuse.admin.hostname=localhost</p>
<p>redhat.fuse.admin.port=8181</p>
<p>redhat.fuse.admin.url=http://${redhat.fuse.admin.hostname}:${redhat.fuse.admin.port}</p>
<p>redhat.fuse.appdeployment.war.location=../../resources/examples</p>
<p>redhat.fuse.appdeployment.filename=sample.war</p>
<p>redhat.fuse.appdeployment.name=sample</p></td>
</tr>
<tr class="odd">
<td></td>
</tr>
</tbody>
</table>
<h4 id="example-output-15">Example output</h4>
<table>
<tbody>
<tr class="odd">
<td><p>Os_prompt &gt; ConfigNOW deploy_fuse_app local fuse_example</p>
<p>running jython</p>
<p>INFO =========================================================================</p>
<p>INFO ConfigNOW 4.3</p>
<p>INFO ConfigNOW command line version is available under open source licence and hence is available free for use up to 3</p>
<p>environments.</p>
<p>INFO If you are intending to use ConfigNOW for more than 3 environments, please get in touch with us via product@inte</p>
<p>graltech.com.au.</p>
<p>INFO =========================================================================</p>
<p>1.8.0_111</p>
<p>INFO Loading configuration from file: config\environments\local\fuse_example.properties</p>
<p>INFO WLST support: False</p>
<p>INFO Running command custom\commands\ant\fuse_commands.xml as ant target in build file: custom\commands\ant\fuse_comma</p>
<p>nds.xml</p>
<p>deploy_fuse_app:</p>
<p>[echo] Deploying sample.war: C:/jboss_fuse/jboss-fuse-6.2.1.redhat-084/standalone/deployments</p>
<p>[copy] Copying 1 file to C:\jboss_fuse\jboss-fuse-6.2.1.redhat-084\deploy</p>
<p>[copy] Copying C:\work\ConfigNOW-4.3_new\custom\resources\examples\sample.war to C:\jboss_fuse\jboss</p>
<p>-fuse-6.2.1.redhat-084\deploy\sample.war</p>
<p>[echo] sample deployed.</p>
<p>INFO Command completed.</p>
<p>BUILD SUCCESS</p></td>
</tr>
</tbody>
</table>
<h3 id="section-43" class="ListParagraph"></h3>
<h3 id="undeploy_fuse_app">undeploy_fuse_app</h3>
<p>undeploy_fuse_app command undeploys the given application from the nominated Jboss Fuse server.</p>
<h4 id="command-16">Command</h4>
<table>
<tbody>
<tr class="odd">
<td>ConfigNOW undeploy_fuse_app &lt;env&gt; &lt;config&gt;</td>
</tr>
</tbody>
</table>
<h4 id="parameters-16">Parameters</h4>
<table>
<thead>
<tr class="header">
<th>Property</th>
<th>Required</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>Env</td>
<td>Yes</td>
<td>Environment to use to pickup properties file from</td>
</tr>
<tr class="even">
<td>Config</td>
<td>Yes</td>
<td>Configuration file to read the installation properties</td>
</tr>
</tbody>
</table>
<h4 id="section-44" class="ListParagraph"></h4>
<h4 id="properties-used-16">Properties used</h4>
<table>
<thead>
<tr class="header">
<th>Property</th>
<th>Required</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>redhat.fuse.admin.hostname</td>
<td>Yes</td>
<td>Hostname for connecting to Jboss fuse server</td>
</tr>
<tr class="even">
<td>redhat.fuse.admin.port</td>
<td>Yes</td>
<td>Port number to connect to Jboss Fuse server</td>
</tr>
<tr class="odd">
<td>redhat.fuse.admin.user</td>
<td>Yes</td>
<td>Admin user to connect to Fuse management interface</td>
</tr>
<tr class="even">
<td>redhat.fuse.admin.password</td>
<td>Yes</td>
<td>Password for admin user</td>
</tr>
<tr class="odd">
<td>redhat.fuse.appdeployment.name</td>
<td>Yes</td>
<td>Deployment name that need to be undeployed</td>
</tr>
</tbody>
</table>
<h4 id="section-45" class="ListParagraph"></h4>
<h4 id="example-configuration-16">Example configuration</h4>
<table>
<tbody>
<tr class="odd">
<td></td>
</tr>
<tr class="even">
<td><p>redhat.fuse.admin.password=redhat01$</p>
<p>redhat.fuse.admin.user=admin</p>
<p>redhat.fuse.admin.hostname=localhost</p>
<p>redhat.fuse.admin.port=8181</p>
<p>redhat.fuse.admin.url=http://${redhat.fuse.admin.hostname}:${redhat.fuse.admin.port}</p>
<p>redhat.fuse.appdeployment.war.location=../../resources/examples</p>
<p>redhat.fuse.appdeployment.filename=sample.war</p>
<p>redhat.fuse.appdeployment.name=sample</p></td>
</tr>
<tr class="odd">
<td></td>
</tr>
</tbody>
</table>
<h4 id="example-output-16">Example output</h4>
<table>
<tbody>
<tr class="odd">
<td><p>Os_prompt &gt; ConfigNOW undeploy_fuse_app local fuse_example</p>
<p>running jython</p>
<p>INFO =========================================================================</p>
<p>INFO ConfigNOW 4.3</p>
<p>INFO ConfigNOW command line version is available under open source licence and hence is available free for use up to 3</p>
<p>environments.</p>
<p>INFO If you are intending to use ConfigNOW for more than 3 environments, please get in touch with us via product@inte</p>
<p>graltech.com.au.</p>
<p>INFO =========================================================================</p>
<p>1.8.0_111</p>
<p>INFO Loading configuration from file: config\environments\local\fuse_example.properties</p>
<p>INFO WLST support: False</p>
<p>INFO Running command custom\commands\ant\fuse_commands.xml as ant target in build file: custom\commands\ant\fuse_comma</p>
<p>nds.xml</p>
<p>undeploy_fuse_app:</p>
<p>[delete] Deleting: C:\jboss_fuse\jboss-fuse-6.2.1.redhat-084\deploy\sample.war</p>
<p>[echo] sample removed.</p>
<p>INFO Command completed.</p>
<p>BUILD SUCCESS</p></td>
</tr>
</tbody>
</table>
<h3 id="start_fuse">start_fuse</h3>
<p>start_fuse command starts the Jboss Fuse server.</p>
<h4 id="command-17">Command</h4>
<table>
<tbody>
<tr class="odd">
<td>ConfigNOW start_fuse &lt;env&gt; &lt;config&gt;</td>
</tr>
</tbody>
</table>
<h4 id="parameters-17">Parameters</h4>
<table>
<thead>
<tr class="header">
<th>Property</th>
<th>Required</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>Env</td>
<td>Yes</td>
<td>Environment to use to pickup properties file from</td>
</tr>
<tr class="even">
<td>Config</td>
<td>Yes</td>
<td>Configuration file to read the installation properties</td>
</tr>
</tbody>
</table>
<h4 id="section-46" class="ListParagraph"></h4>
<h4 id="properties-used-17">Properties used</h4>
<table>
<thead>
<tr class="header">
<th>Property</th>
<th>Required</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>redhat.fuse.admin.hostname</td>
<td>Yes</td>
<td>Hostname for connecting to Jboss fuse server</td>
</tr>
<tr class="even">
<td>redhat.fuse.admin.port</td>
<td>Yes</td>
<td>Port number to connect to Jboss Fuse server</td>
</tr>
<tr class="odd">
<td>redhat.fuse.admin.user</td>
<td>Yes</td>
<td>Admin user to connect to Fuse management interface</td>
</tr>
<tr class="even">
<td>redhat.fuse.admin.password</td>
<td>Yes</td>
<td>Password for admin user</td>
</tr>
</tbody>
</table>
<h4 id="section-47" class="ListParagraph"></h4>
<h4 id="example-configuration-17">Example configuration</h4>
<table>
<tbody>
<tr class="odd">
<td></td>
</tr>
<tr class="even">
<td><p>redhat.fuse.admin.password=redhat01$</p>
<p>redhat.fuse.admin.user=admin</p>
<p>redhat.fuse.admin.hostname=localhost</p>
<p>redhat.fuse.admin.port=8181</p>
<p>redhat.fuse.admin.url=http://${redhat.fuse.admin.hostname}:${redhat.fuse.admin.port}</p></td>
</tr>
<tr class="odd">
<td></td>
</tr>
<tr class="even">
<td></td>
</tr>
<tr class="odd">
<td></td>
</tr>
</tbody>
</table>
<h4 id="example-output-17">Example output</h4>
<table>
<tbody>
<tr class="odd">
<td><p>Os_prompt &gt; ConfigNOW start_fuse local fuse_example</p>
<p>running jython</p>
<p>INFO =========================================================================</p>
<p>INFO ConfigNOW 4.3</p>
<p>INFO ConfigNOW command line version is available under open source licence and hence is available free for use up to 3</p>
<p>environments.</p>
<p>INFO If you are intending to use ConfigNOW for more than 3 environments, please get in touch with us via product@inte</p>
<p>graltech.com.au.</p>
<p>INFO =========================================================================</p>
<p>1.8.0_111</p>
<p>INFO Loading configuration from file: config\environments\local\fuse_example.properties</p>
<p>INFO WLST support: False</p>
<p>INFO Running command custom\commands\ant\fuse_commands.xml as ant target in build file: custom\commands\ant\fuse_comma</p>
<p>nds.xml</p>
<p>start_fuse:</p>
<p>[echo] ---------------------------------------</p>
<p>[echo] =========== Starting JBoss Fuse ===========</p>
<p>[echo] ---------------------------------------</p>
<p>[echo] Executing JBoss Fuse Start Script...</p>
<p>[echo] Server started successfully</p>
<p>INFO Command completed.</p>
<p>BUILD SUCCESS</p></td>
</tr>
</tbody>
</table>
<h3 id="section-48" class="ListParagraph"></h3>
<h2 id="active-mq-commands">Active MQ commands</h2>
<p>Each Active MQ command is listed in the following section with parameters and properties used, as well as example output.</p>
<h3 id="install_activemq">install_activemq</h3>
<p>install_activemq command installs Active MQ from a zip file to the nominated location.</p>
<h4 id="command-18">Command</h4>
<table>
<tbody>
<tr class="odd">
<td>ConfigNOW install_activemq &lt;env&gt; &lt;config&gt;</td>
</tr>
</tbody>
</table>
<h4 id="parameters-18">Parameters</h4>
<table>
<thead>
<tr class="header">
<th>Property</th>
<th>Required</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>Env</td>
<td>Yes</td>
<td>Environment to use to pickup properties file from</td>
</tr>
<tr class="even">
<td>Config</td>
<td>Yes</td>
<td>Configuration file to read the installation properties</td>
</tr>
</tbody>
</table>
<h4 id="section-49" class="ListParagraph"></h4>
<h4 id="properties-used-18">Properties used</h4>
<table>
<thead>
<tr class="header">
<th>Property</th>
<th>Required</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>redhat.amq.root.dir</td>
<td>Yes</td>
<td>Active MQ root directory</td>
</tr>
<tr class="even">
<td>redhat.amq.home</td>
<td>Yes</td>
<td>Active MQ home directory</td>
</tr>
<tr class="odd">
<td>redhat.amq.zip</td>
<td>Yes</td>
<td>Active MQ zip installer</td>
</tr>
</tbody>
</table>
<h4 id="section-50" class="ListParagraph"></h4>
<h4 id="example-configuration-18">Example configuration</h4>
<table>
<tbody>
<tr class="odd">
<td><p>redhat.amq.root.dir=C:/TEST/AMQ</p>
<p>redhat.amq.home=${redhat.amq.root.dir}/jboss-a-mq-6.2.0.redhat-133</p>
<p>redhat.amq.zip=C:/installers/jboss-a-mq-6.2.0.redhat-133.zip</p></td>
</tr>
<tr class="even">
<td></td>
</tr>
<tr class="odd">
<td></td>
</tr>
</tbody>
</table>
<h4 id="example-output-18">Example output</h4>
<table>
<tbody>
<tr class="odd">
<td><p>os_prompt&gt; ConfigNOW install_activemq local amq_example</p>
<p>running jython</p>
<p>INFO =====================================================================</p>
<p>INFO ConfigNOW 4.3</p>
<p>INFO ConfigNOW command line version is available under open source licence and hence is available free for use up to 3</p>
<p>environments.</p>
<p>INFO If you are intending to use ConfigNOW for more than 3 environments, please get in touch with us via product@inte</p>
<p>graltech.com.au.</p>
<p>INFO =========================================================================</p>
<p>1.8.0_111</p>
<p>INFO Loading configuration from file: config\environments\local\amq_example.properties</p>
<p>INFO WLST support: False</p>
<p>INFO Running command custom\commands\ant\amq_commands.xml as ant target in build file: custom\commands\ant\amq_command</p>
<p>s.xml</p>
<p>install_activemq:</p>
<p>[unzip] Expanding: C:\installers\jboss-a-mq-6.2.0.redhat-133.zip into C:\TEST\AMQ</p>
<p>[echo] ActiveMQ installed successfully at C:/TEST/AMQ</p>
<p>INFO Command completed.</p>
<p>BUILD SUCCESS</p></td>
</tr>
</tbody>
</table>
<h3 id="start_amq">start_amq</h3>
<p>start_amq command starts a given Active MQ instance.</p>
<h4 id="command-19">Command</h4>
<table>
<tbody>
<tr class="odd">
<td>ConfigNOW start_amq &lt;env&gt; &lt;config&gt;</td>
</tr>
</tbody>
</table>
<h4 id="parameters-19">Parameters</h4>
<table>
<thead>
<tr class="header">
<th>Property</th>
<th>Required</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>Env</td>
<td>Yes</td>
<td>Environment to use to pickup properties file from</td>
</tr>
<tr class="even">
<td>Config</td>
<td>Yes</td>
<td>Configuration file to read the installation properties</td>
</tr>
</tbody>
</table>
<h4 id="section-51" class="ListParagraph"></h4>
<h4 id="properties-used-19">Properties used</h4>
<table>
<thead>
<tr class="header">
<th>Property</th>
<th>Required</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>redhat.amq.root.dir</td>
<td>Yes</td>
<td>Active MQ root directory</td>
</tr>
<tr class="even">
<td>redhat.amq.home</td>
<td>Yes</td>
<td>Active MQ home directory</td>
</tr>
<tr class="odd">
<td>redhat.amq.admin.hostname</td>
<td>Yes</td>
<td>Hostname where Active MQ lives</td>
</tr>
<tr class="even">
<td>redhat.amq.admin.port</td>
<td>Yes</td>
<td>Port number on which Active MQ listens</td>
</tr>
<tr class="odd">
<td>redhat.amq.admin.user</td>
<td>Yes</td>
<td>Admin user to connect to Active MQ server</td>
</tr>
<tr class="even">
<td>redhat.amq.admin.password</td>
<td>Yes</td>
<td>Password for Active MQ admin user</td>
</tr>
</tbody>
</table>
<h4 id="section-52" class="ListParagraph"></h4>
<h4 id="example-configuration-19">Example configuration</h4>
<table>
<tbody>
<tr class="odd">
<td><p>redhat.amq.root.dir=C:/TEST/AMQ</p>
<p>redhat.amq.home=${redhat.amq.root.dir}/jboss-a-mq-6.2.0.redhat-133</p>
<p>redhat.amq.admin.user=admin</p>
<p>redhat.amq.admin.password=@dmin123</p>
<p>redhat.amq.admin.hostname=localhost</p>
<p>redhat.amq.admin.port=8181</p></td>
</tr>
<tr class="even">
<td></td>
</tr>
<tr class="odd">
<td></td>
</tr>
</tbody>
</table>
<h4 id="example-output-19">Example output</h4>
<table>
<tbody>
<tr class="odd">
<td><p>Os_prompt &gt; ConfigNOW start_amq local amq_example</p>
<p>running jython</p>
<p>INFO =========================================================================</p>
<p>INFO ConfigNOW 4.3</p>
<p>INFO ConfigNOW command line version is available under open source licence and hence is available free for use up to 3</p>
<p>environments.</p>
<p>INFO If you are intending to use ConfigNOW for more than 3 environments, please get in touch with us via product@inte</p>
<p>graltech.com.au.</p>
<p>INFO =========================================================================</p>
<p>1.8.0_111</p>
<p>INFO Loading configuration from file: config\environments\local\amq_example.properties</p>
<p>INFO WLST support: False</p>
<p>INFO Running command custom\commands\ant\amq_commands.xml as ant target in build file: custom\commands\ant\amq_command</p>
<p>s.xml</p>
<p>start_amq:</p>
<p>[echo] ---------------------------------------</p>
<p>[echo] - starting Active MQ</p>
<p>[echo] ---------------------------------------</p>
<p>[echo] ActiveMQ server started successfully</p>
<p>INFO Command completed.</p>
<p>BUILD SUCCESS</p></td>
</tr>
</tbody>
</table>
<h3 id="stop_amq">stop_amq</h3>
<p>stop_amq command stops a given Active MQ instance.</p>
<h4 id="command-20">Command</h4>
<table>
<tbody>
<tr class="odd">
<td>ConfigNOW stop_amq &lt;env&gt; &lt;config&gt;</td>
</tr>
</tbody>
</table>
<h4 id="parameters-20">Parameters</h4>
<table>
<thead>
<tr class="header">
<th>Property</th>
<th>Required</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>Env</td>
<td>Yes</td>
<td>Environment to use to pickup properties file from</td>
</tr>
<tr class="even">
<td>Config</td>
<td>Yes</td>
<td>Configuration file to read the installation properties</td>
</tr>
</tbody>
</table>
<h4 id="section-53" class="ListParagraph"></h4>
<h4 id="properties-used-20">Properties used</h4>
<table>
<thead>
<tr class="header">
<th>Property</th>
<th>Required</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>redhat.amq.root.dir</td>
<td>Yes</td>
<td>Active MQ root directory</td>
</tr>
<tr class="even">
<td>redhat.amq.home</td>
<td>Yes</td>
<td>Active MQ home directory</td>
</tr>
<tr class="odd">
<td>redhat.amq.admin.hostname</td>
<td>Yes</td>
<td>Hostname where Active MQ lives</td>
</tr>
<tr class="even">
<td>redhat.amq.admin.port</td>
<td>Yes</td>
<td>Port number on which Active MQ listens</td>
</tr>
<tr class="odd">
<td>redhat.amq.admin.user</td>
<td>Yes</td>
<td>Admin user to connect to Active MQ server</td>
</tr>
<tr class="even">
<td>redhat.amq.admin.password</td>
<td>Yes</td>
<td>Password for Active MQ admin user</td>
</tr>
</tbody>
</table>
<h4 id="section-54" class="ListParagraph"></h4>
<h4 id="example-configuration-20">Example configuration</h4>
<table>
<tbody>
<tr class="odd">
<td><p>redhat.amq.root.dir=C:/TEST/AMQ</p>
<p>redhat.amq.home=${redhat.amq.root.dir}/jboss-a-mq-6.2.0.redhat-133</p>
<p>redhat.amq.admin.user=admin</p>
<p>redhat.amq.admin.password=@dmin123</p>
<p>redhat.amq.admin.hostname=localhost</p>
<p>redhat.amq.admin.port=8181</p></td>
</tr>
<tr class="even">
<td></td>
</tr>
<tr class="odd">
<td></td>
</tr>
</tbody>
</table>
<h4 id="example-output-20">Example output</h4>
<table>
<tbody>
<tr class="odd">
<td><p>Os_prompt &gt; ConfigNOW stop_amq local amq_example</p>
<p>running jython</p>
<p>INFO =========================================================================</p>
<p>INFO ConfigNOW 4.3</p>
<p>INFO ConfigNOW command line version is available under open source licence and hence is available free for use up to 3</p>
<p>environments.</p>
<p>INFO If you are intending to use ConfigNOW for more than 3 environments, please get in touch with us via product@inte</p>
<p>graltech.com.au.</p>
<p>INFO =========================================================================</p>
<p>1.8.0_111</p>
<p>INFO Loading configuration from file: config\environments\local\amq_example.properties</p>
<p>INFO WLST support: False</p>
<p>INFO Running command custom\commands\ant\amq_commands.xml as ant target in build file: custom\commands\ant\amq_command</p>
<p>s.xml</p>
<p>stop_amq:</p>
<p>[echo] ---------------------------------------</p>
<p>[echo] =========== Stopping Active MQ ===========</p>
<p>[echo] ---------------------------------------</p>
<p>[exec] karaf.bat: Ignoring predefined value for KARAF_HOME</p>
<p>[exec] Java HotSpot(TM) 64-Bit Server VM warning: ignoring option MaxPermSize=128M; support was removed in 8.0</p>
<p>[echo] Server successfully shut down.</p>
<p>INFO Command completed.</p>
<p>BUILD SUCCESS</p></td>
</tr>
</tbody>
</table>
<h2 id="tomcat-commands">Tomcat Commands</h2>
<p>Each Tomcat command is listed in the following section with parameters and properties used, as well as example output.</p>
<h3 id="install_tomcat">install_tomcat</h3>
<p>install_tomcat command installs Tomcat from a zip file to the nominated location.</p>
<h4 id="command-21">Command</h4>
<table>
<tbody>
<tr class="odd">
<td>ConfigNOW install_tomcat &lt;env&gt; &lt;config&gt;</td>
</tr>
</tbody>
</table>
<h4 id="parameters-21">Parameters</h4>
<table>
<thead>
<tr class="header">
<th>Property</th>
<th>Required</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>Env</td>
<td>Yes</td>
<td>Environment to use to pickup properties file from</td>
</tr>
<tr class="even">
<td>Config</td>
<td>Yes</td>
<td>Configuration file to read the installation properties</td>
</tr>
</tbody>
</table>
<h4 id="section-55" class="ListParagraph"></h4>
<h4 id="properties-used-21">Properties used</h4>
<table>
<thead>
<tr class="header">
<th>Property</th>
<th>Required</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>apache.tomcat.home</td>
<td>Yes</td>
<td>Tomcat home directory</td>
</tr>
<tr class="even">
<td>apache.tomcat.zip</td>
<td>Yes</td>
<td>Location of Tomcat zip installer</td>
</tr>
</tbody>
</table>
<h4 id="section-56" class="ListParagraph"></h4>
<h4 id="example-configuration-21">Example configuration</h4>
<table>
<tbody>
<tr class="odd">
<td><p>apache.tomcat.zip=C:/installers/apache-tomcat-9.0.0.M9.zip</p>
<p>apache.tomcat.home=C:/test/apache-tomcat-9.0.0.M9</p>
<p>apache.tomcat.bin.dir=${apache.tomcat.home}/apache-tomcat-9.0.0.M9/bin</p>
<p>apache.tomcat.lib.dir=${apache.tomcat.home}/apache-tomcat-9.0.0.M9/lib</p></td>
</tr>
<tr class="even">
<td></td>
</tr>
<tr class="odd">
<td></td>
</tr>
</tbody>
</table>
<h4 id="example-output-21">Example output</h4>
<table>
<thead>
<tr class="header">
<th><p>os_prompt&gt; ConfigNOW install_tomcat local tomcat_example</p>
<p>running jython</p>
<p>INFO =========================================================================</p>
<p>INFO ConfigNOW 4.3</p>
<p>INFO ConfigNOW command line version is available under open source licence and hence is available free for use up to 3</p>
<p>environments.</p>
<p>INFO If you are intending to use ConfigNOW for more than 3 environments, please get in touch with us via product@inte</p>
<p>graltech.com.au.</p>
<p>INFO =========================================================================</p>
<p>1.8.0_111</p>
<p>INFO Loading configuration from file: config\environments\local\tomcat_example.properties</p>
<p>INFO WLST support: False</p>
<p>INFO Running command custom\commands\ant\tomcat_commands.xml as ant target in build file: custom\commands\ant\tomcat_c</p>
<p>ommands.xml</p>
<p>install_tomcat:</p>
<p>[unzip] Expanding: C:\installers\apache-tomcat-9.0.0.M9.zip into C:\test\apache-tomcat-9.0.0.M9</p>
<p>[echo] Tomcat installed successfully at C:/test/apache-tomcat-9.0.0.M9</p>
<p>INFO Command completed.</p>
<p>BUILD SUCCESS</p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td></td>
</tr>
</tbody>
</table>
<h3 id="start_tomcat">start_tomcat</h3>
<p>start_tomcat command starts the given Tomcat server.</p>
<h4 id="command-22">Command</h4>
<table>
<tbody>
<tr class="odd">
<td>ConfigNOW start_tomcat &lt;env&gt; &lt;config&gt;</td>
</tr>
</tbody>
</table>
<h4 id="parameters-22">Parameters</h4>
<table>
<thead>
<tr class="header">
<th>Property</th>
<th>Required</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>Env</td>
<td>Yes</td>
<td>Environment to use to pickup properties file from</td>
</tr>
<tr class="even">
<td>Config</td>
<td>Yes</td>
<td>Configuration file to read the installation properties</td>
</tr>
</tbody>
</table>
<h4 id="section-57" class="ListParagraph"></h4>
<h4 id="properties-used-22">Properties used</h4>
<table>
<thead>
<tr class="header">
<th>Property</th>
<th>Required</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>apache.tomcat.home</td>
<td>Yes</td>
<td>Tomcat home directory</td>
</tr>
<tr class="even">
<td>apache.tomcat.admin.hostname</td>
<td>Yes</td>
<td>Hostname where Tomcat server is running</td>
</tr>
<tr class="odd">
<td>apache.tomcat.admin.port</td>
<td>Yes</td>
<td>Port on which Tomcat is listening for management requests.</td>
</tr>
</tbody>
</table>
<h4 id="section-58" class="ListParagraph"></h4>
<h4 id="example-configuration-22">Example configuration</h4>
<table>
<tbody>
<tr class="odd">
<td><p>apache.tomcat.home=C:/test/apache-tomcat-9.0.0.M9</p>
<p>apache.tomcat.admin.user=admin</p>
<p>apache.tomcat.admin.password=tomcat</p>
<p>apache.tomcat.admin.hostname=localhost</p>
<p>apache.tomcat.admin.port=8080</p></td>
</tr>
<tr class="even">
<td></td>
</tr>
<tr class="odd">
<td></td>
</tr>
</tbody>
</table>
<h4 id="example-output-22">Example output</h4>
<table>
<thead>
<tr class="header">
<th><p>Os_prompt &gt;ConfigNOW start_tomcat local tomcat_example</p>
<p>running jython</p>
<p>INFO =========================================================================</p>
<p>INFO ConfigNOW 4.3</p>
<p>INFO ConfigNOW command line version is available under open source licence and hence is available free for use up to 3</p>
<p>environments.</p>
<p>INFO If you are intending to use ConfigNOW for more than 3 environments, please get in touch with us via product@inte</p>
<p>graltech.com.au.</p>
<p>INFO =========================================================================</p>
<p>1.8.0_111</p>
<p>INFO Loading configuration from file: config\environments\local\tomcat_example.properties</p>
<p>INFO WLST support: False</p>
<p>INFO Running command custom\commands\ant\tomcat_commands.xml as ant target in build file: custom\commands\ant\tomcat_c</p>
<p>ommands.xml</p>
<p>start_tomcat:</p>
<p>[echo] ---------------------------------------</p>
<p>[echo] - starting tomcat</p>
<p>[echo] ---------------------------------------</p>
<p>[echo] server started successfully</p>
<p>INFO Command completed.</p>
<p>BUILD SUCCESS</p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td></td>
</tr>
</tbody>
</table>
<h3 id="stop_tomcat">stop_tomcat</h3>
<p>stop_tomcat command stops the given Tomcat server.</p>
<h4 id="command-23">Command</h4>
<table>
<tbody>
<tr class="odd">
<td>ConfigNOW stop_tomcat &lt;env&gt; &lt;config&gt;</td>
</tr>
</tbody>
</table>
<h4 id="parameters-23">Parameters</h4>
<table>
<thead>
<tr class="header">
<th>Property</th>
<th>Required</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>Env</td>
<td>Yes</td>
<td>Environment to use to pickup properties file from</td>
</tr>
<tr class="even">
<td>Config</td>
<td>Yes</td>
<td>Configuration file to read the installation properties</td>
</tr>
</tbody>
</table>
<h4 id="section-59" class="ListParagraph"></h4>
<h4 id="properties-used-23">Properties used</h4>
<table>
<thead>
<tr class="header">
<th>Property</th>
<th>Required</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>apache.tomcat.home</td>
<td>Yes</td>
<td>Tomcat home directory</td>
</tr>
<tr class="even">
<td>apache.tomcat.admin.hostname</td>
<td>Yes</td>
<td>Hostname where Tomcat server is running</td>
</tr>
<tr class="odd">
<td>apache.tomcat.admin.port</td>
<td>Yes</td>
<td>Port on which Tomcat is listening for management requests.</td>
</tr>
<tr class="even">
<td>apache.tomcat.admin.user</td>
<td>Yes</td>
<td>Admin user to connect to Tomcat server</td>
</tr>
<tr class="odd">
<td>apache.tomcat.admin.password</td>
<td>Yes</td>
<td>Password for Admin user to connect to Tomcat server</td>
</tr>
</tbody>
</table>
<h4 id="section-60" class="ListParagraph"></h4>
<h4 id="example-configuration-23">Example configuration</h4>
<table>
<tbody>
<tr class="odd">
<td><p>apache.tomcat.home=C:/test/apache-tomcat-9.0.0.M9</p>
<p>apache.tomcat.admin.user=admin</p>
<p>apache.tomcat.admin.password=tomcat</p>
<p>apache.tomcat.admin.hostname=localhost</p>
<p>apache.tomcat.admin.port=8080</p></td>
</tr>
<tr class="even">
<td></td>
</tr>
<tr class="odd">
<td></td>
</tr>
</tbody>
</table>
<h4 id="example-output-23">Example output</h4>
<table>
<tbody>
<tr class="odd">
<td><p>Os_prompt &gt; ConfigNOW stop_tomcat local tomcat_example</p>
<p>running jython</p>
<p>INFO =========================================================================</p>
<p>INFO ConfigNOW 4.3</p>
<p>INFO ConfigNOW command line version is available under open source licence and hence is available free for use up to 3</p>
<p>environments.</p>
<p>INFO If you are intending to use ConfigNOW for more than 3 environments, please get in touch with us via product@inte</p>
<p>graltech.com.au.</p>
<p>INFO =========================================================================</p>
<p>1.8.0_111</p>
<p>INFO Loading configuration from file: config\environments\local\tomcat_example.properties</p>
<p>INFO WLST support: False</p>
<p>INFO Running command custom\commands\ant\tomcat_commands.xml as ant target in build file: custom\commands\ant\tomcat_c</p>
<p>ommands.xml</p>
<p>stop_tomcat:</p>
<p>[echo] ---------------------------------------</p>
<p>[echo] - stopping tomcat</p>
<p>[echo] ---------------------------------------</p>
<p>[echo] server stopped successfully</p>
<p>INFO Command completed.</p>
<p>BUILD SUCCESS</p></td>
</tr>
</tbody>
</table>
<h3 id="add_tomcat_user">add_tomcat_user</h3>
<p>add_tomcat_user command adds a management user to the given Tomcat server.</p>
<h4 id="command-24">Command</h4>
<table>
<tbody>
<tr class="odd">
<td>ConfigNOW add_tomcat_user &lt;env&gt; &lt;config&gt;</td>
</tr>
</tbody>
</table>
<h4 id="parameters-24">Parameters</h4>
<table>
<thead>
<tr class="header">
<th>Property</th>
<th>Required</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>Env</td>
<td>Yes</td>
<td>Environment to use to pickup properties file from</td>
</tr>
<tr class="even">
<td>Config</td>
<td>Yes</td>
<td>Configuration file to read the Tomcat installation details</td>
</tr>
</tbody>
</table>
<h4 id="section-61" class="ListParagraph"></h4>
<h4 id="properties-used-24">Properties used</h4>
<table>
<thead>
<tr class="header">
<th>Property</th>
<th>Required</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>apache.tomcat.home</td>
<td>Yes</td>
<td>Tomcat home directory</td>
</tr>
<tr class="even">
<td>apache.tomcat.admin.user</td>
<td>Yes</td>
<td>Admin user to connect to Tomcat server</td>
</tr>
<tr class="odd">
<td>apache.tomcat.admin.password</td>
<td>Yes</td>
<td>Password for Admin user to connect to Tomcat server</td>
</tr>
</tbody>
</table>
<h4 id="section-62" class="ListParagraph"></h4>
<h4 id="example-configuration-24">Example configuration</h4>
<table>
<tbody>
<tr class="odd">
<td><p>apache.tomcat.home=C:/test/apache-tomcat-9.0.0.M9</p>
<p>apache.tomcat.admin.user=admin</p>
<p>apache.tomcat.admin.password=tomcat</p>
<p>apache.tomcat.admin.hostname=localhost</p>
<p>apache.tomcat.admin.port=8080</p></td>
</tr>
<tr class="even">
<td></td>
</tr>
<tr class="odd">
<td></td>
</tr>
</tbody>
</table>
<h4 id="example-output-24">Example output</h4>
<table>
<tbody>
<tr class="odd">
<td><p>Os_prompt &gt; ConfigNOW add_tomcat_user local tomcat_example</p>
<p>running jython</p>
<p>INFO =========================================================================</p>
<p>INFO ConfigNOW 4.3</p>
<p>INFO ConfigNOW command line version is available under open source licence and hence is available free for use up to 3</p>
<p>environments.</p>
<p>INFO If you are intending to use ConfigNOW for more than 3 environments, please get in touch with us via product@inte</p>
<p>graltech.com.au.</p>
<p>INFO =========================================================================</p>
<p>1.8.0_111</p>
<p>INFO Loading configuration from file: config\environments\local\tomcat_example.properties</p>
<p>INFO WLST support: False</p>
<p>INFO Running command custom\commands\ant\tomcat_commands.xml as ant target in build file: custom\commands\ant\tomcat_c</p>
<p>ommands.xml</p>
<p>add_tomcat_user:</p>
<p>[echo] ---------------------------------------</p>
<p>[echo] -Creating Admin User for Tomcat</p>
<p>[echo] ---------------------------------------</p>
<p>INFO Command completed.</p>
<p>BUILD SUCCESS</p></td>
</tr>
</tbody>
</table>
<h3 id="deploy_tomcat_app">deploy_tomcat_app</h3>
<p>deploy_tomcat_app command deploys the given application to the Tomcat server.</p>
<h4 id="command-25">Command</h4>
<table>
<tbody>
<tr class="odd">
<td>ConfigNOW deploy_tomcat_app &lt;env&gt; &lt;config&gt;</td>
</tr>
</tbody>
</table>
<h4 id="parameters-25">Parameters</h4>
<table>
<thead>
<tr class="header">
<th>Property</th>
<th>Required</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>Env</td>
<td>Yes</td>
<td>Environment to use to pickup properties file from</td>
</tr>
<tr class="even">
<td>Config</td>
<td>Yes</td>
<td>Configuration file to read the Tomcat installation details</td>
</tr>
</tbody>
</table>
<h4 id="section-63" class="ListParagraph"></h4>
<h4 id="properties-used-25">Properties used</h4>
<table>
<thead>
<tr class="header">
<th>Property</th>
<th>Required</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>apache.tomcat.home</td>
<td>Yes</td>
<td>Tomcat home directory</td>
</tr>
<tr class="even">
<td>apache.tomcat.admin.user</td>
<td>Yes</td>
<td>Admin user to connect to Tomcat server</td>
</tr>
<tr class="odd">
<td>apache.tomcat.admin.password</td>
<td>Yes</td>
<td>Password for Admin user to connect to Tomcat server</td>
</tr>
<tr class="even">
<td>apache.tomcat.appdeployment.path</td>
<td>Yes</td>
<td>Context path for the application to be deployed</td>
</tr>
<tr class="odd">
<td>apache.tomcat.appdeployment.war.location</td>
<td>Yes</td>
<td>Location of the deployment war file</td>
</tr>
<tr class="even">
<td>apache.tomcat.admin.url</td>
<td>Yes</td>
<td>URL for Tomcat management interface</td>
</tr>
</tbody>
</table>
<h4 id="section-64" class="ListParagraph"></h4>
<h4 id="example-configuration-25">Example configuration</h4>
<table>
<tbody>
<tr class="odd">
<td><p>apache.tomcat.home=C:/test/apache-tomcat-9.0.0.M9</p>
<p>apache.tomcat.admin.user=admin</p>
<p>apache.tomcat.admin.password=tomcat</p>
<p>apache.tomcat.admin.hostname=localhost</p>
<p>apache.tomcat.admin.port=8080</p></td>
</tr>
<tr class="even">
<td><p>apache.tomcat.appdeployment.path=/exampleapp</p>
<p>apache.tomcat.appdeployment.war.location=C:/work/confignow_tomcat_POC/ConfigNOW/custom/resources/examples/sample.war</p>
<p>apache.tomcat.admin.url= http://${apache.tomcat.admin.hostname}:${apache.tomcat.admin.port}/manager/text</p></td>
</tr>
<tr class="odd">
<td></td>
</tr>
</tbody>
</table>
<h4 id="example-output-25">Example output</h4>
<table>
<thead>
<tr class="header">
<th><p>Os_prompt &gt; ConfigNOW deploy_tomcat_app local tomcat_example</p>
<p>running jython</p>
<p>INFO =========================================================================</p>
<p>INFO ConfigNOW 4.3</p>
<p>INFO ConfigNOW command line version is available under open source licence and hence is available free for use up to 3</p>
<p>environments.</p>
<p>INFO If you are intending to use ConfigNOW for more than 3 environments, please get in touch with us via product@inte</p>
<p>graltech.com.au.</p>
<p>INFO =========================================================================</p>
<p>1.8.0_111</p>
<p>INFO Loading configuration from file: config\environments\local\tomcat_example.properties</p>
<p>INFO WLST support: False</p>
<p>INFO Running command custom\commands\ant\tomcat_commands.xml as ant target in build file: custom\commands\ant\tomcat_c</p>
<p>ommands.xml</p>
<p>deploy_tomcat_app:</p>
<p>[deploy] OK - Deployed application at context path /exampleapp</p>
<p>INFO OK - Deployed application at context path /exampleapp</p>
<p>INFO Command completed.</p>
<p>BUILD SUCCESS</p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td></td>
</tr>
</tbody>
</table>
<h3 id="undeploy_tomcat_app">undeploy_tomcat_app</h3>
<p>undeploy_tomcat_app command undeploys the given application from the Tomcat server.</p>
<h4 id="command-26">Command</h4>
<table>
<tbody>
<tr class="odd">
<td>ConfigNOW undeploy_tomcat_app &lt;env&gt; &lt;config&gt;</td>
</tr>
</tbody>
</table>
<h4 id="parameters-26">Parameters</h4>
<table>
<thead>
<tr class="header">
<th>Property</th>
<th>Required</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>Env</td>
<td>Yes</td>
<td>Environment to use to pickup properties file from</td>
</tr>
<tr class="even">
<td>Config</td>
<td>Yes</td>
<td>Configuration file to read the Tomcat installation details</td>
</tr>
</tbody>
</table>
<h4 id="section-65" class="ListParagraph"></h4>
<h4 id="properties-used-26">Properties used</h4>
<table>
<thead>
<tr class="header">
<th>Property</th>
<th>Required</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>apache.tomcat.home</td>
<td>Yes</td>
<td>Tomcat home directory</td>
</tr>
<tr class="even">
<td>apache.tomcat.admin.user</td>
<td>Yes</td>
<td>Admin user to connect to Tomcat server</td>
</tr>
<tr class="odd">
<td>apache.tomcat.admin.password</td>
<td>Yes</td>
<td>Password for Admin user to connect to Tomcat server</td>
</tr>
<tr class="even">
<td>apache.tomcat.appdeployment.path</td>
<td>Yes</td>
<td>Context path for the application to be deployed</td>
</tr>
<tr class="odd">
<td>apache.tomcat.appdeployment.war.location</td>
<td>Yes</td>
<td>Location of the deployment war file</td>
</tr>
<tr class="even">
<td>apache.tomcat.admin.url</td>
<td>Yes</td>
<td>URL for Tomcat management interface</td>
</tr>
</tbody>
</table>
<h4 id="section-66" class="ListParagraph"></h4>
<h4 id="example-configuration-26">Example configuration</h4>
<table>
<tbody>
<tr class="odd">
<td><p>apache.tomcat.home=C:/test/apache-tomcat-9.0.0.M9</p>
<p>apache.tomcat.admin.user=admin</p>
<p>apache.tomcat.admin.password=tomcat</p>
<p>apache.tomcat.admin.hostname=localhost</p>
<p>apache.tomcat.admin.port=8080</p></td>
</tr>
<tr class="even">
<td><p>apache.tomcat.appdeployment.path=/exampleapp</p>
<p>apache.tomcat.appdeployment.war.location=C:/work/confignow_tomcat_POC/ConfigNOW/custom/resources/examples/sample.war</p>
<p>apache.tomcat.admin.url= http://${apache.tomcat.admin.hostname}:${apache.tomcat.admin.port}/manager/text</p></td>
</tr>
<tr class="odd">
<td></td>
</tr>
</tbody>
</table>
<h4 id="example-output-26">Example output</h4>
<table>
<tbody>
<tr class="odd">
<td><p>Os_prompt &gt; ConfigNOW undeploy_tomcat_app local tomcat_example</p>
<p>running jython</p>
<p>INFO =========================================================================</p>
<p>INFO ConfigNOW 4.3</p>
<p>INFO ConfigNOW command line version is available under open source licence and hence is available free for use up to 3</p>
<p>environments.</p>
<p>INFO If you are intending to use ConfigNOW for more than 3 environments, please get in touch with us via product@inte</p>
<p>graltech.com.au.</p>
<p>INFO =========================================================================</p>
<p>1.8.0_111</p>
<p>INFO Loading configuration from file: config\environments\local\tomcat_example.properties</p>
<p>INFO WLST support: False</p>
<p>INFO Running command custom\commands\ant\tomcat_commands.xml as ant target in build file: custom\commands\ant\tomcat_c</p>
<p>ommands.xml</p>
<p>undeploy_tomcat_app:</p>
<p>[undeploy] OK - Undeployed application at context path /exampleapp</p>
<p>INFO OK - Undeployed application at context path /exampleapp</p>
<p>INFO Command completed.</p>
<p>BUILD SUCCESS</p></td>
</tr>
</tbody>
</table>
<h3 id="reload_tomcat_app">reload_tomcat_app</h3>
<p>reload_tomcat_app command redeploys the given application in the Tomcat server.</p>
<h4 id="command-27">Command</h4>
<table>
<tbody>
<tr class="odd">
<td>ConfigNOW reload_tomcat_app &lt;env&gt; &lt;config&gt;</td>
</tr>
</tbody>
</table>
<h4 id="parameters-27">Parameters</h4>
<table>
<thead>
<tr class="header">
<th>Property</th>
<th>Required</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>Env</td>
<td>Yes</td>
<td>Environment to use to pickup properties file from</td>
</tr>
<tr class="even">
<td>Config</td>
<td>Yes</td>
<td>Configuration file to read the Tomcat installation details</td>
</tr>
</tbody>
</table>
<h4 id="properties-used-27">Properties used</h4>
<table>
<thead>
<tr class="header">
<th>Property</th>
<th>Required</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>apache.tomcat.home</td>
<td>Yes</td>
<td>Tomcat home directory</td>
</tr>
<tr class="even">
<td>apache.tomcat.admin.user</td>
<td>Yes</td>
<td>Admin user to connect to Tomcat server</td>
</tr>
<tr class="odd">
<td>apache.tomcat.admin.password</td>
<td>Yes</td>
<td>Password for Admin user to connect to Tomcat server</td>
</tr>
<tr class="even">
<td>apache.tomcat.appdeployment.path</td>
<td>Yes</td>
<td>Context path for the application to be deployed</td>
</tr>
<tr class="odd">
<td>apache.tomcat.appdeployment.war.location</td>
<td>Yes</td>
<td>Location of the deployment war file</td>
</tr>
<tr class="even">
<td>apache.tomcat.admin.url</td>
<td>Yes</td>
<td>URL for Tomcat management interface</td>
</tr>
</tbody>
</table>
<h4 id="section-67" class="ListParagraph"></h4>
<h4 id="example-configuration-27">Example configuration</h4>
<table>
<tbody>
<tr class="odd">
<td><p>apache.tomcat.home=C:/test/apache-tomcat-9.0.0.M9</p>
<p>apache.tomcat.admin.user=admin</p>
<p>apache.tomcat.admin.password=tomcat</p>
<p>apache.tomcat.admin.hostname=localhost</p>
<p>apache.tomcat.admin.port=8080</p></td>
</tr>
<tr class="even">
<td><p>apache.tomcat.appdeployment.path=/exampleapp</p>
<p>apache.tomcat.appdeployment.war.location=C:/work/confignow_tomcat_POC/ConfigNOW/custom/resources/examples/sample.war</p>
<p>apache.tomcat.admin.url= http://${apache.tomcat.admin.hostname}:${apache.tomcat.admin.port}/manager/text</p></td>
</tr>
<tr class="odd">
<td></td>
</tr>
</tbody>
</table>
<h4 id="example-output-27">Example output</h4>
<table>
<tbody>
<tr class="odd">
<td><p>Os_prompt &gt; ConfigNOW reload_tomcat_app local tomcat_example</p>
<p>running jython</p>
<p>INFO =========================================================================</p>
<p>INFO ConfigNOW 4.3</p>
<p>INFO ConfigNOW command line version is available under open source licence and hence is available free for use up to 3</p>
<p>environments.</p>
<p>INFO If you are intending to use ConfigNOW for more than 3 environments, please get in touch with us via product@inte</p>
<p>graltech.com.au.</p>
<p>INFO =========================================================================</p>
<p>1.8.0_111</p>
<p>INFO Loading configuration from file: config\environments\local\tomcat_example.properties</p>
<p>INFO WLST support: False</p>
<p>INFO Running command custom\commands\ant\tomcat_commands.xml as ant target in build file: custom\commands\ant\tomcat_c</p>
<p>ommands.xml</p>
<p>reload_tomcat_app:</p>
<p>[reload] OK - Reloaded application at context path /exampleapp</p>
<p>INFO OK - Reloaded application at context path /exampleapp</p>
<p>INFO Command completed.</p>
<p>BUILD SUCCESS</p></td>
</tr>
</tbody>
</table>
<h3 id="reload_tomcat_app-1">reload_tomcat_app</h3>
<p>reload_tomcat_app command redeploys the given application in the Tomcat server.</p>
<h4 id="command-28">Command</h4>
<table>
<tbody>
<tr class="odd">
<td>ConfigNOW reload_tomcat_app &lt;env&gt; &lt;config&gt;</td>
</tr>
</tbody>
</table>
<h4 id="parameters-28">Parameters</h4>
<table>
<thead>
<tr class="header">
<th>Property</th>
<th>Required</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>Env</td>
<td>Yes</td>
<td>Environment to use to pickup properties file from</td>
</tr>
<tr class="even">
<td>Config</td>
<td>Yes</td>
<td>Configuration file to read the Tomcat installation details</td>
</tr>
</tbody>
</table>
<h4 id="properties-used-28">Properties used</h4>
<table>
<thead>
<tr class="header">
<th>Property</th>
<th>Required</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>apache.tomcat.home</td>
<td>Yes</td>
<td>Tomcat home directory</td>
</tr>
<tr class="even">
<td>apache.tomcat.admin.user</td>
<td>Yes</td>
<td>Admin user to connect to Tomcat server</td>
</tr>
<tr class="odd">
<td>apache.tomcat.admin.password</td>
<td>Yes</td>
<td>Password for Admin user to connect to Tomcat server</td>
</tr>
<tr class="even">
<td>apache.tomcat.appdeployment.path</td>
<td>Yes</td>
<td>Context path for the application to be deployed</td>
</tr>
<tr class="odd">
<td>apache.tomcat.appdeployment.war.location</td>
<td>Yes</td>
<td>Location of the deployment war file</td>
</tr>
<tr class="even">
<td>apache.tomcat.admin.url</td>
<td>Yes</td>
<td>URL for Tomcat management interface</td>
</tr>
</tbody>
</table>
<h4 id="section-68" class="ListParagraph"></h4>
<h4 id="example-configuration-28">Example configuration</h4>
<table>
<tbody>
<tr class="odd">
<td><p>apache.tomcat.home=C:/test/apache-tomcat-9.0.0.M9</p>
<p>apache.tomcat.admin.user=admin</p>
<p>apache.tomcat.admin.password=tomcat</p>
<p>apache.tomcat.admin.hostname=localhost</p>
<p>apache.tomcat.admin.port=8080</p></td>
</tr>
<tr class="even">
<td><p>apache.tomcat.appdeployment.path=/exampleapp</p>
<p>apache.tomcat.appdeployment.war.location=C:/work/confignow_tomcat_POC/ConfigNOW/custom/resources/examples/sample.war</p>
<p>apache.tomcat.admin.url= http://${apache.tomcat.admin.hostname}:${apache.tomcat.admin.port}/manager/text</p></td>
</tr>
<tr class="odd">
<td></td>
</tr>
</tbody>
</table>
<h4 id="example-output-28">Example output</h4>
<table>
<tbody>
<tr class="odd">
<td><p>Os_prompt &gt; ConfigNOW reload_tomcat_app local tomcat_example</p>
<p>running jython</p>
<p>INFO =========================================================================</p>
<p>INFO ConfigNOW 4.3</p>
<p>INFO ConfigNOW command line version is available under open source licence and hence is available free for use up to 3</p>
<p>environments.</p>
<p>INFO If you are intending to use ConfigNOW for more than 3 environments, please get in touch with us via product@inte</p>
<p>graltech.com.au.</p>
<p>INFO =========================================================================</p>
<p>1.8.0_111</p>
<p>INFO Loading configuration from file: config\environments\local\tomcat_example.properties</p>
<p>INFO WLST support: False</p>
<p>INFO Running command custom\commands\ant\tomcat_commands.xml as ant target in build file: custom\commands\ant\tomcat_c</p>
<p>ommands.xml</p>
<p>reload_tomcat_app:</p>
<p>[reload] OK - Reloaded application at context path /exampleapp</p>
<p>INFO OK - Reloaded application at context path /exampleapp</p>
<p>INFO Command completed.</p>
<p>BUILD SUCCESS</p></td>
</tr>
</tbody>
</table>
<h3 id="list_deployed_apps_tomcat">list_deployed_apps_tomcat</h3>
<p>list_deployed_apps_tomcat command lists all the deployed applications in the Tomcat server.</p>
<h4 id="command-29">Command</h4>
<table>
<tbody>
<tr class="odd">
<td>ConfigNOW list_deployed_apps_tomcat &lt;env&gt; &lt;config&gt;</td>
</tr>
</tbody>
</table>
<h4 id="parameters-29">Parameters</h4>
<table>
<thead>
<tr class="header">
<th>Property</th>
<th>Required</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>Env</td>
<td>Yes</td>
<td>Environment to use to pickup properties file from</td>
</tr>
<tr class="even">
<td>Config</td>
<td>Yes</td>
<td>Configuration file to read the Tomcat installation details</td>
</tr>
</tbody>
</table>
<h4 id="properties-used-29">Properties used</h4>
<table>
<thead>
<tr class="header">
<th>Property</th>
<th>Required</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>apache.tomcat.home</td>
<td>Yes</td>
<td>Tomcat home directory</td>
</tr>
<tr class="even">
<td>apache.tomcat.admin.user</td>
<td>Yes</td>
<td>Admin user to connect to Tomcat server</td>
</tr>
<tr class="odd">
<td>apache.tomcat.admin.password</td>
<td>Yes</td>
<td>Password for Admin user to connect to Tomcat server</td>
</tr>
<tr class="even">
<td>apache.tomcat.admin.url</td>
<td>Yes</td>
<td>URL for Tomcat management interface</td>
</tr>
</tbody>
</table>
<h4 id="section-69" class="ListParagraph"></h4>
<h4 id="example-configuration-29">Example configuration</h4>
<table>
<tbody>
<tr class="odd">
<td><p>apache.tomcat.home=C:/test/apache-tomcat-9.0.0.M9</p>
<p>apache.tomcat.admin.user=admin</p>
<p>apache.tomcat.admin.password=tomcat</p>
<p>apache.tomcat.admin.hostname=localhost</p>
<p>apache.tomcat.admin.port=8080</p></td>
</tr>
<tr class="even">
<td>apache.tomcat.admin.url= http://${apache.tomcat.admin.hostname}:${apache.tomcat.admin.port}/manager/text</td>
</tr>
<tr class="odd">
<td></td>
</tr>
</tbody>
</table>
<h4 id="example-output-29">Example output</h4>
<table>
<tbody>
<tr class="odd">
<td><p>Os_prompt &gt; ConfigNOW list_deployed_apps_tomcat local tomcat_example</p>
<p>running jython</p>
<p>INFO =========================================================================</p>
<p>INFO ConfigNOW 4.3</p>
<p>INFO ConfigNOW command line version is available under open source licence and hence is available free for use up to 3</p>
<p>environments.</p>
<p>INFO If you are intending to use ConfigNOW for more than 3 environments, please get in touch with us via product@inte</p>
<p>graltech.com.au.</p>
<p>INFO =========================================================================</p>
<p>1.8.0_111</p>
<p>INFO Loading configuration from file: config\environments\local\tomcat_example.properties</p>
<p>INFO WLST support: False</p>
<p>INFO Running command custom\commands\ant\tomcat_commands.xml as ant target in build file: custom\commands\ant\tomcat_c</p>
<p>ommands.xml</p>
<p>list_deployed_apps_tomcat:</p>
<p>[list] OK - Listed applications for virtual host localhost</p>
<p>INFO OK - Listed applications for virtual host localhost</p>
<p>[list] /:running:0:ROOT</p>
<p>INFO /:running:0:ROOT</p>
<p>[list] /examples:running:0:examples</p>
<p>INFO /examples:running:0:examples</p>
<p>[list] /exampleapp:running:0:exampleapp</p>
<p>INFO /exampleapp:running:0:exampleapp</p>
<p>[list] /host-manager:running:0:host-manager</p>
<p>INFO /host-manager:running:0:host-manager</p>
<p>[list] /manager:running:0:manager</p>
<p>INFO /manager:running:0:manager</p>
<p>[list] /docs:running:0:docs</p>
<p>INFO /docs:running:0:docs</p>
<p>INFO Command completed.</p>
<p>BUILD SUCCESS</p></td>
</tr>
</tbody>
</table>
</body>
</html>
