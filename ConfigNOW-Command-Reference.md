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
<li><a href="#confignow-command-reference">ConfigNOW Command Reference</a><ul>
<li><a href="#detailed-command-information">Detailed Command Information</a><ul>
<li><a href="#activate_composite">activate_composite</a></li>
<li><a href="#config_diff">Config_diff</a></li>
<li><a href="#configure_domain">configure_domain </a></li>
<li><a href="#configure_nodemanager">configure_nodemanager</a></li>
<li><a href="#configure_obpm">configure_obpm</a></li>
<li><a href="#create_domain">create_domain</a></li>
<li><a href="#db_switchover">db_switchover</a></li>
<li><a href="#deploy_apps">deploy_apps</a></li>
<li><a href="#deploy_composite">deploy_composite</a></li>
<li><a href="#deploy_composite_with_cp">deploy_composite_with_cp</a></li>
<li><a href="#deploy_osb_config">deploy_osb_config</a></li>
<li><a href="#example">example</a></li>
<li><a href="#example_using_ant"> example_using_ant</a></li>
<li><a href="#help">help</a></li>
<li><a href="#install_obpm">install_obpm</a></li>
<li><a href="#install_osb">install_osb</a></li>
<li><a href="#install_osb10g">install_osb10g</a></li>
<li><a href="#install_soa_suite">install_soa_suite</a></li>
<li><a href="#install_weblogic">install_weblogic</a></li>
<li><a href="#list_composites">list_composites</a></li>
<li><a href="#opatch_xxx">opatch_XXX</a></li>
<li><a href="#validate_config">Validate_config</a></li>
<li><a href="#password_encrypter">password_encrypter</a></li>
<li><a href="#run_rcu">run_rcu</a></li>
<li><a href="#set_default_composite">set_default_composite</a></li>
<li><a href="#setup_oer_reports">setup_oer_reports</a></li>
<li><a href="#show_config">show_config</a></li>
<li><a href="#show_config_lineage">show_config_lineage</a></li>
<li><a href="#shutdown_all_servers">shutdown_all_servers</a></li>
<li><a href="#start_composite">start_composite</a></li>
<li><a href="#start_wls_admin">start_wls_admin</a></li>
<li><a href="#start_composite-1">start_composite</a></li>
<li><a href="#stop_wls_admin">stop_wls_admin</a></li>
<li><a href="#undeploy_composite">undeploy_composite</a></li>
</ul></li>
</ul></li>
</ul>
</div>
<p>TABLE OF CONTENTS</p>
<h1 id="confignow-command-reference">ConfigNOW Command Reference</h1>
<h2 id="detailed-command-information">Detailed Command Information</h2>
<p>Each command is listed in the following section with parameters and properties used, as well as example output.</p>
<h3 id="activate_composite">activate_composite</h3>
<p>activate_composite activates a previously retired SCA composite application, allowing it to resume processing requests.</p>
<h4 id="command">Command</h4>
<table>
<tbody>
<tr class="odd">
<td>ConfigNOW activate_composite &lt;env&gt; &lt;config&gt;</td>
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
<td>env</td>
<td>Yes</td>
<td>Environment to use to locate SOA Suite domain</td>
</tr>
<tr class="even">
<td>config</td>
<td>Yes</td>
<td>Configuration file to use to locate SOA Suite domain</td>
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
<td>soa.host</td>
<td>Yes</td>
<td>Hostname used to locate SOA Suite server</td>
</tr>
<tr class="even">
<td>wls.server.soa_server1.listener.port</td>
<td>Yes</td>
<td>Port SOA Suite server (named ‘soa_server1’ by default) is listening on</td>
</tr>
<tr class="odd">
<td>wls.admin.username</td>
<td>Yes</td>
<td>Administration user used to connect to domain</td>
</tr>
<tr class="even">
<td>wls.admin.password</td>
<td>Yes</td>
<td>Password for administration user</td>
</tr>
<tr class="odd">
<td>composite.name</td>
<td>Yes</td>
<td>Name of composite to activate</td>
</tr>
<tr class="even">
<td>composite.revision</td>
<td>Yes</td>
<td>Specific revision of composite to activate</td>
</tr>
</tbody>
</table>
<h4 id="section-1" class="ListParagraph"></h4>
<h4 id="example-configuration">Example configuration</h4>
<table>
<thead>
<tr class="header">
<th>soa.host=localhost</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>wls.server.soa_server1.listener.port=8001</td>
</tr>
<tr class="even">
<td>wls.admin.username=weblogic</td>
</tr>
<tr class="odd">
<td>wls.admin.password={AES}AHphcSZJOITrczv/9889iw==dw25kxa86GAb9gRukVf2eg==</td>
</tr>
<tr class="even">
<td>composite.name=HelloWorld</td>
</tr>
<tr class="odd">
<td>composite.revision=1.0</td>
</tr>
</tbody>
</table>
<h4 id="example-output">Example output</h4>
<table>
<tbody>
<tr class="odd">
<td><p>os_prompt&gt; ./ConfigNOW.sh activate_composite local soa11g -Dcomposite.name=HelloWorld -Dcomposite.revision=1.0</p>
<p>found setenv.sh</p>
<p>Initializing WebLogic Scripting Tool (WLST) ...</p>
<p>Welcome to WebLogic Server Administration Scripting Shell</p>
<p>Type help() for help on available commands</p>
<p>INFO Loading configuration from file: config/environments/local/soa11g.properties</p>
<p>INFO decrypting passwords in base file first: config/templates/simple/soa11g_template.properties</p>
<p>INFO decrypting passwords in base file first: config/templates/soa11g_template.properties</p>
<p>INFO decrypting passwords in base file first: config/templates/soa11g_template.properties</p>
<p>INFO setenv file verified.</p>
<p>INFO WLST support: True</p>
<p>INFO Running command activate_composite as ant target in build file: core/commands/ant/composite-mgmt.xml</p>
<p>activate_composite:</p>
<p>[echo] oracle.home = /opt/wls1035_native/soa/bin/..</p>
<p>activateComposite:</p>
<p>[input] skipping input as property host has already been set.</p>
<p>[input] skipping input as property port has already been set.</p>
<p>[input] skipping input as property user has already been set.</p>
<p>[secure-input] skipping secure-input as property password has already been set.</p>
<p>INFO skipping secure-input as property password has already been set.</p>
<p>[input] skipping input as property compositeName has already been set.</p>
<p>[input] skipping input as property revision has already been set.</p>
<p>[echo] oracle.home = /opt/wls1035_native/soa/bin/..</p>
<p>compositeMgrTask:</p>
<p>[java] Connecting to: service:jmx:t3://localhost:8001/jndi/weblogic.management.mbeanservers.runtime</p>
<p>[java] connection initiated</p>
<p>[java] Composite (default/HelloWorld!1.0) is successfully activated.</p>
<p>INFO Command completed.</p>
<p>BUILD SUCCESS</p></td>
</tr>
</tbody>
</table>
<h3 id="section-2" class="ListParagraph"></h3>
<h3 id="section-3" class="ListParagraph"></h3>
<h3 id="config_diff">Config_diff</h3>
<p>Config_diff command is used to dump the configuration to a file and used to compare against a baseline or previous configuration. The output generated is both a HTML or plain .txt file</p>
<h4 id="command-1"> Command</h4>
<p>ConfigNOW config_diff &lt;env&gt; &lt;config&gt;</p>
<h4 id="parameters-1"> Parameters</h4>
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
<td>Environment to dump the configuration for</td>
</tr>
<tr class="even">
<td>Config</td>
<td>Yes</td>
<td>Configuration file to recognise the environment to read the domain configuration</td>
</tr>
</tbody>
</table>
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
<td>config.date_previous</td>
<td>Yes</td>
<td>Previous date to compare the configuration</td>
</tr>
<tr class="even">
<td>config.date_diff</td>
<td>Yes</td>
<td>Can be a date or a string constant such as previous</td>
</tr>
</tbody>
</table>
<h4 id="section-4" class="ListParagraph"></h4>
<h4 id="example-output-1"> Example output</h4>
<table>
<tbody>
<tr class="odd">
<td><img src="media/image4.png" width="565" height="260" /></td>
</tr>
</tbody>
</table>
<h3 id="configure_domain">configure_domain </h3>
<p>configure_domain creates any resources defined in the environment and configuration file referenced as part of invocation. The command requires the administration server for the domain.</p>
<h4 id="command-2">Command</h4>
<table>
<tbody>
<tr class="odd">
<td>ConfigNOW configure_domain &lt;env&gt; &lt;config&gt;</td>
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
<td>env</td>
<td>Yes</td>
<td>Environment to configure domain for</td>
</tr>
<tr class="even">
<td>config</td>
<td>Yes</td>
<td>Configuration file containing domain resources to be configured</td>
</tr>
</tbody>
</table>
<h4 id="section-5" class="ListParagraph"></h4>
<h4 id="properties-used-2">Properties used</h4>
<p>All</p>
<h4 id="example-output-2">Example output</h4>
<table>
<tbody>
<tr class="odd">
<td><p>os_prompt&gt; ./ConfigNOW.sh configure_domain local jms_example</p>
<p>found setenv.sh</p>
<p>Initializing WebLogic Scripting Tool (WLST) ...</p>
<p>Welcome to WebLogic Server Administration Scripting Shell</p>
<p>Type help() for help on available commands</p>
<p>INFO Loading configuration from file: config/environments/local/jms_example.properties</p>
<p>INFO setenv file verified.</p>
<p>INFO WLST support: True</p>
<p>INFO Running command from jython file: core/commands/configure_domain.py</p>
<p>INFO Establishing connection to Admin Server at URL [t3://localhost:7001], attempt #1</p>
<p>Connecting to t3://localhost:7001 with userid weblogic ...</p>
<p>Successfully connected to Admin Server 'as' that belongs to domain 'jms_example'.</p>
<p>Warning: An insecure protocol was used to connect to the</p>
<p>server. To ensure on-the-wire security, the SSL port or</p>
<p>Admin port should be used instead.</p>
<p>Location changed to edit tree. This is a writable tree with</p>
<p>DomainMBean as the root. To make changes you will need to start</p>
<p>an edit session via startEdit().</p>
<p>For more help, use help(edit)</p>
<p>Starting an edit session ...</p>
<p>Started edit session, please be sure to save and activate your</p>
<p>changes once you are done.</p>
<p>No stack trace available.</p>
<p>INFO Unable to find filestore [AuditMessageStoreFile], trying to create new one.</p>
<p>MBean type FileStore with name AuditMessageStoreFile has been created successfully.</p>
<p>INFO File store directory [/opt/wls1034/domains/jms_example/AuditMessageStoreFile] has been created successfully.</p>
<p>INFO JDBC DataSource is not specified, skipping</p>
<p>No stack trace available.</p>
<p>INFO Creating JMS Server [AuditJMSServer]</p>
<p>MBean type JMSServer with name AuditJMSServer has been created successfully.</p>
<p>INFO Setting target [ as ].</p>
<p>No stack trace available.</p>
<p>INFO Unable to lookup JMS resource [AuditJMSModule], trying to create new one.</p>
<p>INFO Creating JMS module [AuditJMSModule]</p>
<p>MBean type JMSSystemResource with name AuditJMSModule has been created successfully.</p>
<p>INFO Creating SubDeployment [AuditJMS]</p>
<p>INFO Configuring resources in SubDeployment [AuditJMS].</p>
<p>INFO No connection factories specified in SubDeployment [AuditJMS], skipping.</p>
<p>INFO Creating queue [AuditRecordQueue].</p>
<p>INFO Queue [AuditRecordQueue] has been created successfully.</p>
<p>INFO Setting JNDI [com.integral.supportnow.AuditRecordQueue].</p>
<p>INFO Setting SubDeployment name [AuditJMS].</p>
<p>INFO No topics specified in SubDeplyment [AuditJMS], skipping.</p>
<p>INFO No distributed queues specified in SubDeplyment [AuditJMS], skipping.</p>
<p>INFO No distributed topics specified in SubDeplyment [AuditJMS], skipping.</p>
<p>INFO No security providers specified, skipping.</p>
<p>INFO Setting node manager username [ weblogic ] and password [ xxxxxxxxx ]</p>
<p>INFO No applications to deploy</p>
<p>Saving all your changes ...</p>
<p>Saved all your changes successfully.</p>
<p>Activating all your changes, this may take a while ...</p>
<p>The edit lock associated with this edit session is released</p>
<p>once the activation is completed.</p>
<p>Activation completed</p>
<p>INFO Command completed.</p>
<p>BUILD SUCCESS</p></td>
</tr>
</tbody>
</table>
<h3 id="section-6" class="ListParagraph"></h3>
<h3 id="section-7" class="ListParagraph"></h3>
<h3 id="configure_nodemanager">configure_nodemanager</h3>
<p>configure_nodemanager configures the node manager home for a WebLogic Server installation, creating all necessary configuration and security files.</p>
<h4 id="command-3">Command</h4>
<table>
<tbody>
<tr class="odd">
<td>ConfigNOW configure_nodemanager &lt;env&gt; &lt;config&gt;</td>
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
<td>Environment to configure node manager for</td>
</tr>
<tr class="even">
<td>Config</td>
<td>Yes</td>
<td>Configuration file to use to configure node manager</td>
</tr>
</tbody>
</table>
<h4 id="section-8" class="ListParagraph"></h4>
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
<td>wls.oracle.home</td>
<td>Yes</td>
<td>The full path of the existing Fusion Middleware (WebLogic) install home</td>
</tr>
<tr class="even">
<td>wls.domain.javahome</td>
<td>Yes</td>
<td>The Java instance used by the installation</td>
</tr>
<tr class="odd">
<td>wls.name</td>
<td>Yes</td>
<td>The name of the existing WebLogic home directory. For all 10.3.x versions of WebLogic this is typically ‘wlserver_10.3’</td>
</tr>
<tr class="even">
<td>wls.admin.name</td>
<td>Yes</td>
<td>Name of the admin server for the relevant domain</td>
</tr>
<tr class="odd">
<td>wls.domain.dir</td>
<td>Yes</td>
<td>Root directory of the relevant domain</td>
</tr>
<tr class="even">
<td>wls.domain.name</td>
<td>Yes</td>
<td>Name of the relevant domain</td>
</tr>
<tr class="odd">
<td>wls.admin.listener.address</td>
<td>Yes</td>
<td>Network address of the admin server for the relevant domain</td>
</tr>
<tr class="even">
<td>wls.admin.listener.port</td>
<td>Yes</td>
<td>Port bound to by the admin server for the relevant domain</td>
</tr>
<tr class="odd">
<td>nodemanager.startscriptenabled</td>
<td>No</td>
<td>Whether node manager will use a start script to boot WebLogic Server instances</td>
</tr>
<tr class="even">
<td>nodemanager.crashrecovery</td>
<td>No</td>
<td>Whether Node Manager will restart servers that were running at point of server failure after recovery</td>
</tr>
<tr class="odd">
<td>nodemanager.domain.dir.sharing</td>
<td>No</td>
<td>Whether the domain directory monitored by node manager is shared on network storage</td>
</tr>
<tr class="even">
<td>nodemanager.loglimit</td>
<td>No</td>
<td>Number of log files retained by Node Manager</td>
</tr>
<tr class="odd">
<td>nodemanager.listener.port</td>
<td>No</td>
<td>Port Node Manager will bind to at runtime (defaults to 5556)</td>
</tr>
<tr class="even">
<td>nodemanager.listener.address</td>
<td>No</td>
<td>Network address Node Manager will bind to at runtime</td>
</tr>
<tr class="odd">
<td>nodemanager.secure.listener</td>
<td>No</td>
<td>Whether node manager will use SSL at runtime</td>
</tr>
<tr class="even">
<td>nodemanager.arguments</td>
<td>No</td>
<td>Additional arguments passed to the JVM as part of the process of starting node manager</td>
</tr>
</tbody>
</table>
<h4 id="example-output-3">Example output</h4>
<table>
<tbody>
<tr class="odd">
<td><p>os_prompt&gt; ./ConfigNOW.sh configure_nodemanager local wls1035</p>
<p>found setenv.sh</p>
<p>Initializing WebLogic Scripting Tool (WLST) ...</p>
<p>Welcome to WebLogic Server Administration Scripting Shell</p>
<p>Type help() for help on available commands</p>
<p>INFO Loading configuration from file: config/environments/local/wls1035.properties</p>
<p>INFO setenv file verified.</p>
<p>INFO WLST support: True</p>
<p>INFO Running command configure_nodemanager as ant target in build file: core/commands/ant/weblogic-common.xml</p>
<p>validate.install.config:</p>
<p>[echo] Fusion Middleware Home: /opt/wls1035</p>
<p>[echo] Java Home: /opt/jdk1.6.0_25</p>
<p>[echo] WebLogic Name: wlserver_10.3</p>
<p>validate.admin.config:</p>
<p>[echo] WebLogic Domain Name: simple_domain</p>
<p>[echo] WebLogic Domain Directory: /opt/wls1035/domains</p>
<p>[echo] WebLogic Admin Server Name: as</p>
<p>[echo] WebLogic Admin Listener Address: localhost</p>
<p>[echo] WebLogic Admin Listener Port: 7001</p>
<p>configure_nodemanager:</p>
<p>[copy] Copying 1 file to /opt/wls1035/wlserver_10.3/common/nodemanager</p>
<p>[copy] Copying 1 file to /opt/wls1035/wlserver_10.3/common/nodemanager</p>
<p>[copy] Copying 1 file to /opt/wls1035/wlserver_10.3/common/nodemanager</p>
<p>[copy] Copying 1 file to /opt/wls1035/wlserver_10.3/server/bin</p>
<p>[echo] Setting up nodemanager home /opt/wls1035/wlserver_10.3/common/nodemanager</p>
<p>[propertyfile] Updating property file: /opt/wls1035/wlserver_10.3/common/nodemanager/nodemanager.domains</p>
<p>INFO Command completed.</p>
<p>BUILD SUCCESS</p></td>
</tr>
</tbody>
</table>
<h3 id="section-9" class="ListParagraph"></h3>
<h3 id="section-10" class="ListParagraph"></h3>
<h3 id="configure_obpm">configure_obpm</h3>
<p>configure_obpm configures the deployable applications and database schema for OBPM 10g prior to deployment to a WebLogic Server environment.</p>
<h4 id="command-4">Command</h4>
<table>
<tbody>
<tr class="odd">
<td>ConfigNOW configure_obpm &lt;env&gt; &lt;config&gt;</td>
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
<td>env</td>
<td>Yes</td>
<td>Environment to configure OBPM for</td>
</tr>
<tr class="even">
<td>config</td>
<td>Yes</td>
<td>Configuration file to use to configure OBPM</td>
</tr>
</tbody>
</table>
<h4 id="section-11" class="ListParagraph"></h4>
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
<td>obpm.home</td>
<td>Yes</td>
<td>Location of OBPM installation</td>
</tr>
<tr class="even">
<td>obpm.admin.user</td>
<td>Yes</td>
<td>Username to create for OBPM administration user</td>
</tr>
<tr class="odd">
<td>obpm.admin.password</td>
<td>Yes</td>
<td>Password to create for OBPM administration user</td>
</tr>
<tr class="even">
<td>obpm.db.dir.host</td>
<td>Yes</td>
<td>Database host for the OBPM Directory schema</td>
</tr>
<tr class="odd">
<td>obpm.db.engine.host</td>
<td>Yes</td>
<td>Database host for the OBPM Engine schema</td>
</tr>
<tr class="even">
<td>obpm.db.dir.username</td>
<td>Yes</td>
<td>Username for OBPM Directory database schema</td>
</tr>
<tr class="odd">
<td>obpm.db.dir.port</td>
<td>Yes</td>
<td>Database port for OBPM Directory database schema</td>
</tr>
<tr class="even">
<td>obpm.db.engine.port</td>
<td>Yes</td>
<td>Database port for OBPM Engine database schema</td>
</tr>
<tr class="odd">
<td>obpm.db.dir.sid</td>
<td>Yes</td>
<td>Database SID for OBPM Directory database schema</td>
</tr>
<tr class="even">
<td>obpm.db.engine.sid</td>
<td>Yes</td>
<td>Database SID for OBPM Engine database schema</td>
</tr>
<tr class="odd">
<td>obpm.db.dir.password</td>
<td>Yes</td>
<td>Database password for OBPM Directory database schema</td>
</tr>
<tr class="even">
<td>obpm.organisation.id</td>
<td>Yes</td>
<td>Name of the organization</td>
</tr>
<tr class="odd">
<td>obpm.sys.password</td>
<td>Yes</td>
<td>Password for system administrator</td>
</tr>
<tr class="even">
<td>obpm.db.engine.username</td>
<td>Yes</td>
<td>Username for OBPM Engine schema</td>
</tr>
<tr class="odd">
<td>obpm.db.engine.password</td>
<td>Yes</td>
<td>Password for OBPM Engine schema</td>
</tr>
<tr class="even">
<td>obpm.engines.dir</td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td>obpm.ears.dir</td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td>obpm.engine.id</td>
<td></td>
<td>Identifier to use for OBPM engine</td>
</tr>
</tbody>
</table>
<h3 id="section-12" class="ListParagraph"></h3>
<h3 id="create_domain">create_domain</h3>
<p>create_domain creates a new WebLogic Server domain. The combination of environment and configuration file will determine the domain template and extension templates used to create the new domain.</p>
<h4 id="command-5">Command</h4>
<p>ConfigNOW create_domain &lt;env&gt; &lt;config&gt;</p>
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
<td>env</td>
<td>Yes</td>
<td>Environment to create domain for</td>
</tr>
<tr class="even">
<td>config</td>
<td>Yes</td>
<td>Configuration file to use to create domain</td>
</tr>
</tbody>
</table>
<h4 id="section-13" class="ListParagraph"></h4>
<h4 id="properties-used-5">Properties used</h4>
<p>All</p>
<h4 id="example-output-4">Example output</h4>
<table>
<tbody>
<tr class="odd">
<td><p>os_prompt&gt; ./ConfigNOW.sh create_domain local jms_example</p>
<p>found setenv.sh</p>
<p>Initializing WebLogic Scripting Tool (WLST) ...</p>
<p>Welcome to WebLogic Server Administration Scripting Shell</p>
<p>Type help() for help on available commands</p>
<p>INFO Loading configuration from file: config/environments/local/jms_example.properties</p>
<p>INFO setenv file verified.</p>
<p>INFO WLST support: True</p>
<p>INFO Running command from jython file: core/commands/create_domain.py</p>
<p>INFO Creating domain: /opt/wls1034/domains/jms_example</p>
<p>INFO Reading template</p>
<p>INFO Writing domain</p>
<p>INFO Unable to lookup machine [machine1]. The machine will be created.</p>
<p>INFO Node manager does not exist, creating new one.</p>
<p>INFO Setting node manager type [Plain].</p>
<p>INFO Setting node manager address [localhost].</p>
<p>INFO Setting node manager port [5002].</p>
<p>INFO Setting node manager debug [None].</p>
<p>INFO Debug Enable is not specified, skipping.</p>
<p>INFO Lookup server [as]</p>
<p>INFO Assigning machine [machine1] to admin server [as].</p>
<p>INFO Server [as] already exists, checking REPLACE flag.</p>
<p>INFO Setting Auto Restart [None].</p>
<p>INFO WorkManager(s) is not specified, skipping.</p>
<p>INFO Command completed.</p>
<p>BUILD SUCCESS</p></td>
</tr>
</tbody>
</table>
<h3 id="section-14" class="ListParagraph"></h3>
<h3 id="section-15" class="ListParagraph"></h3>
<h3 id="db_switchover">db_switchover</h3>
<p>db_switchover performs a failover of a RAC database configuration between RAC sites. The current value of the rac.site configuration property in configuration files for the environment determines the RAC site that will be failed over to.</p>
<h4 id="command-6">Command</h4>
<p>ConfigNOW db_switchover &lt;env&gt; &lt;config&gt;</p>
<h4 id="section-16" class="ListParagraph"></h4>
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
<td>env</td>
<td>Yes</td>
<td>Environment to perform database switchover for</td>
</tr>
<tr class="even">
<td>config</td>
<td>Yes</td>
<td>Configuration file to use to for database switchover</td>
</tr>
</tbody>
</table>
<h4 id="section-17" class="ListParagraph"></h4>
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
<td>rac.site</td>
<td>Yes</td>
<td>RAC site to fail over to</td>
</tr>
<tr class="even">
<td>jdbc.multidatasources</td>
<td>Yes</td>
<td>List of JDBC multidatasources to fail over configuration for</td>
</tr>
</tbody>
</table>
<h4 id="example-configuration-1">Example configuration</h4>
<p>rac.site=rac2</p>
<p>rac1.datasources=AuditDB-rac1</p>
<p>rac2.datasources=AuditDB-rac2</p>
<p>jdbc.datasources=${rac1.datasources},${rac2.datasources}</p>
<p>jdbc.multidatasources=AuditDB</p>
<p>db.host=localhost</p>
<p>db.port=1521</p>
<p>db.service=XE</p>
<p>db.driver=oracle.jdbc.OracleDriver</p>
<p>ds.url=jdbc:oracle:thin:@${db.host}:${db.port}/${db.service}</p>
<p>jdbc.multidatasource.AuditDB.JNDI=jdbc/multi/Audit</p>
<p>jdbc.multidatasource.AuditDB.Name=AuditDBMultiDS</p>
<p>jdbc.multidatasource.AuditDB.AlgorithmType=Failover</p>
<p>jdbc.multidatasource.AuditDB.DataSources=AuditDB-rac1,AuditDB-rac2</p>
<p>jdbc.multidatasource.AuditDB.Targets=svrCluster</p>
<p>jdbc.multidatasource.AuditDB.svrCluster.TargetType=Cluster</p>
<p>jdbc.multidatasource.AuditDB.rac.site.rac1.DataSources=AuditDB-rac1</p>
<p>jdbc.multidatasource.AuditDB.rac.site.rac2.DataSources=AuditDB-rac2</p>
<h4 id="section-18" class="ListParagraph"></h4>
<h4 id="example-output-5">Example output</h4>
<table>
<tbody>
<tr class="odd">
<td><p>os_prompt&gt; ./ConfigNOW.sh db_switchover local rac_example</p>
<p>found setenv.sh</p>
<p>Initializing WebLogic Scripting Tool (WLST) ...</p>
<p>Welcome to WebLogic Server Administration Scripting Shell</p>
<p>Type help() for help on available commands</p>
<p>INFO Loading configuration from file: config/environments/local/rac_example.properties</p>
<p>INFO setenv file verified.</p>
<p>INFO WLST support: True</p>
<p>INFO Running command from jython file: core/commands/db_switchover.py</p>
<p>INFO Establishing connection to Admin Server at URL [t3://localhost:7001], attempt #1</p>
<p>Connecting to t3://localhost:7001 with userid weblogic ...</p>
<p>Successfully connected to Admin Server 'AdminServer' that belongs to domain 'rac_example_domain'.</p>
<p>Warning: An insecure protocol was used to connect to the</p>
<p>server. To ensure on-the-wire security, the SSL port or</p>
<p>Admin port should be used instead.</p>
<p>Location changed to edit tree. This is a writable tree with</p>
<p>DomainMBean as the root. To make changes you will need to start</p>
<p>an edit session via startEdit().</p>
<p>For more help, use help(edit)</p>
<p>Starting an edit session ...</p>
<p>Started edit session, please be sure to save and activate your</p>
<p>changes once you are done.</p>
<p>INFO Switched [AuditDBMultiDS] from [AuditDB-rac1] to [AuditDB-rac2]</p>
<p>Saving all your changes ...</p>
<p>Saved all your changes successfully.</p>
<p>Activating all your changes, this may take a while ...</p>
<p>The edit lock associated with this edit session is released</p>
<p>once the activation is completed.</p>
<p>Activation completed</p>
<p>Already in Edit Tree</p>
<p>Starting an edit session ...</p>
<p>Started edit session, please be sure to save and activate your</p>
<p>changes once you are done.</p>
<p>Saving all your changes ...</p>
<p>Saved all your changes successfully.</p>
<p>Activating all your changes, this may take a while ...</p>
<p>The edit lock associated with this edit session is released</p>
<p>once the activation is completed.</p>
<p>Activation completed</p>
<p>Disconnected from weblogic server: AdminServer</p>
<p>INFO Command completed.</p>
<p>BUILD SUCCESS</p></td>
</tr>
</tbody>
</table>
<h3 id="section-19" class="ListParagraph"></h3>
<h3 id="deploy_apps">deploy_apps</h3>
<p>deploy_apps deploys applications to configured targets for a WebLogic domain.</p>
<h4 id="command-7">Command</h4>
<p>ConfigNOW deploy_apps &lt;env&gt; &lt;config&gt;</p>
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
<td>env</td>
<td>Yes</td>
<td>Environment to deploy applications for</td>
</tr>
<tr class="even">
<td>config</td>
<td>Yes</td>
<td>Configuration file to use to for deploying applications</td>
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
<td>applications</td>
<td>Yes</td>
<td>Comma-separated list of applications to deploy</td>
</tr>
<tr class="even">
<td>applications.default.deploy.path</td>
<td>No</td>
<td>Default path to locate application files</td>
</tr>
<tr class="odd">
<td>application.&lt;app&gt;.name</td>
<td>Yes</td>
<td>Logical identifier for individual application</td>
</tr>
<tr class="even">
<td>application.&lt;app&gt;.path</td>
<td>Yes</td>
<td>Directory files for application are located in</td>
</tr>
<tr class="odd">
<td>application.&lt;app&gt;.targets</td>
<td>Yes</td>
<td>Comma-separated list of targets to deploy application to</td>
</tr>
</tbody>
</table>
<h4 id="section-21" class="ListParagraph"></h4>
<h4 id="example-configuration-2">Example configuration</h4>
<p>applications=helloWorld</p>
<p>application.helloWorld.name=HelloWorldWeb</p>
<p>application.helloWorld.path=custom/resources/examples</p>
<p>application.helloWorld.file=HelloWorldWeb.war</p>
<p>application.helloWorld.targets=as</p>
<p>application.helloWorld.target.as.TargetType=Server</p>
<h4 id="example-output-6">Example output</h4>
<table>
<tbody>
<tr class="odd">
<td><p>os_prompt&gt; ./ConfigNOW.sh deploy_apps local deploy_example</p>
<p>found setenv.sh</p>
<p>Initializing WebLogic Scripting Tool (WLST) ...</p>
<p>Welcome to WebLogic Server Administration Scripting Shell</p>
<p>Type help() for help on available commands</p>
<p>INFO Loading configuration from file: config/environments/local/deploy_example.properties</p>
<p>INFO setenv file verified.</p>
<p>INFO WLST support: True</p>
<p>INFO Running command from jython file: core/commands/deploy_apps.py</p>
<p>INFO Establishing connection to Admin Server at URL [t3://localhost:7001], attempt #1</p>
<p>Connecting to t3://localhost:7001 with userid weblogic ...</p>
<p>Successfully connected to Admin Server 'as' that belongs to domain 'simple_domain'.</p>
<p>Warning: An insecure protocol was used to connect to the</p>
<p>server. To ensure on-the-wire security, the SSL port or</p>
<p>Admin port should be used instead.</p>
<p>Location changed to edit tree. This is a writable tree with</p>
<p>DomainMBean as the root. To make changes you will need to start</p>
<p>an edit session via startEdit().</p>
<p>For more help, use help(edit)</p>
<p>Starting an edit session ...</p>
<p>Started edit session, please be sure to save and activate your</p>
<p>changes once you are done.</p>
<p>INFO Deploying application: HelloWorldWeb</p>
<p>Deploying application from /home/kevinpowe/programming/work/RECTBETA2/custom/resources/examples/HelloWorldWeb.war to targets as (upload=false) ...</p>
<p>&lt;01/07/2011 11:34:47 AM EST&gt; &lt;Info&gt; &lt;J2EE Deployment SPI&gt; &lt;BEA-260121&gt; &lt;Initiating deploy operation for application, HelloWorldWeb [archive: /home/kevinpowe/programming/work/RECTBETA2/custom/resources/examples/HelloWorldWeb.war], to as .&gt;</p>
<p>You have an edit session in progress, hence WLST will not</p>
<p>block for your deployment to complete.</p>
<p>Started the Deployment of Application. Please refer to the returned WLSTProgress object or variable LAST to track the status.</p>
<p>Current Status of your Deployment:</p>
<p>Deployment command type: deploy</p>
<p>Deployment State : running</p>
<p>Deployment Message : [Deployer:149140]The task cannot be processed further until the current edit session is activated. When this occurs, task processing will continue. The user can exit the deployer tool without affecting the task.</p>
<p>Saving all your changes ...</p>
<p>Saved all your changes successfully.</p>
<p>Activating all your changes, this may take a while ...</p>
<p>The edit lock associated with this edit session is released</p>
<p>once the activation is completed.</p>
<p>Activation completed</p>
<p>INFO Command completed.</p>
<p>BUILD SUCCESS</p></td>
</tr>
</tbody>
</table>
<h3 id="section-22" class="ListParagraph"></h3>
<h3 id="section-23" class="ListParagraph"></h3>
<h3 id="deploy_composite">deploy_composite</h3>
<p>deploy_composite deploys an SCA composite application to a SOA Suite domain.</p>
<h4 id="command-8">Command</h4>
<p>ConfigNOW deploy_composite &lt;env&gt; &lt;config&gt;</p>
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
<td>env</td>
<td>Yes</td>
<td>Environment to use to locate SOA Suite domain</td>
</tr>
<tr class="even">
<td>config</td>
<td>Yes</td>
<td>Configuration file to use to locate SOA Suite domain</td>
</tr>
</tbody>
</table>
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
<td>soa.host</td>
<td>Yes</td>
<td>Hostname used to locate SOA Suite server</td>
</tr>
<tr class="even">
<td>wls.server.soa_server1.listener.port</td>
<td>Yes</td>
<td>Port SOA Suite server (named ‘soa_server1’ by default) is listening on</td>
</tr>
<tr class="odd">
<td>wls.admin.username</td>
<td>Yes</td>
<td>Administration user used to connect to domain</td>
</tr>
<tr class="even">
<td>wls.admin.password</td>
<td>Yes</td>
<td>Password for administration user</td>
</tr>
<tr class="odd">
<td>composite.location</td>
<td>Yes</td>
<td>Relative or absolute path to SAR file for composite to be deployed</td>
</tr>
<tr class="even">
<td>composite.overwrite</td>
<td>No</td>
<td>Whether to overwrite any existing composite matching the deployed composite’s details</td>
</tr>
<tr class="odd">
<td>composite.default</td>
<td>No</td>
<td>Whether the composite being deployed is the default version</td>
</tr>
</tbody>
</table>
<h4 id="section-24" class="ListParagraph"></h4>
<h4 id="example-configuration-3">Example configuration</h4>
<p>soa.host=localhost</p>
<p>wls.server.soa_server1.listener.port=8001</p>
<p>wls.admin.username=weblogic</p>
<p>wls.admin.password={AES}AHphcSZJOITrczv/9889iw==dw25kxa86GAb9gRukVf2eg==</p>
<p>composite.location=custom/resources/examples/sca_HelloWorld_rev1.0.jar</p>
<h4 id="example-output-7">Example output</h4>
<table>
<tbody>
<tr class="odd">
<td><p>os_prompt&gt; ./ConfigNOW.sh deploy_composite local composites_example</p>
<p>found setenv.sh</p>
<p>Initializing WebLogic Scripting Tool (WLST) ...</p>
<p>Welcome to WebLogic Server Administration Scripting Shell</p>
<p>Type help() for help on available commands</p>
<p>INFO Loading configuration from file: config/environments/local/composites_example.properties</p>
<p>INFO decrypting passwords in base file first: config/environments/local/soa11g.properties</p>
<p>INFO decrypting passwords in base file first: config/templates/simple/soa11g_template.properties</p>
<p>INFO decrypting passwords in base file first: config/templates/soa11g_template.properties</p>
<p>INFO decrypting passwords in base file first: config/templates/soa11g_template.properties</p>
<p>INFO decrypting passwords in base file first: config/templates/simple/soa11g_template.properties</p>
<p>INFO decrypting passwords in base file first: config/templates/soa11g_template.properties</p>
<p>INFO decrypting passwords in base file first: config/templates/soa11g_template.properties</p>
<p>INFO setenv file verified.</p>
<p>INFO WLST support: True</p>
<p>INFO Running command deploy_composite as ant target in build file: core/commands/ant/composite-mgmt.xml</p>
<p>deploy_composite:</p>
<p>[echo] oracle.home = /opt/wls1035_native/soa/bin/..</p>
<p>deploy:</p>
<p>[input] skipping input as property serverURL has already been set.</p>
<p>[input] skipping input as property sarLocation has already been set.</p>
<p>setting user/password..., user=weblogic</p>
<p>Processing sar=custom/resources/examples/sca_HelloWorld_rev1.0.jar</p>
<p>Adding sar file - /home/kevinpowe/programming/work/ConfigNOW/custom/resources/examples/sca_HelloWorld_rev1.0.jar</p>
<p>INFO: Creating HTTP connection to host:localhost, port:8001</p>
<p>INFO: Received HTTP response from the server, response code=200</p>
<p>----&gt;Deploying composite success.</p>
<p>INFO Command completed.</p>
<p>BUILD SUCCESS</p></td>
</tr>
</tbody>
</table>
<h3 id="section-25" class="ListParagraph"></h3>
<h3 id="section-26" class="ListParagraph"></h3>
<h3 id="deploy_composite_with_cp">deploy_composite_with_cp</h3>
<p>deploy_composite_with_cp deploys an SCA composite application to a SOA Suite domain, using the specified configuration plan.</p>
<h4 id="command-9">Command</h4>
<p>ConfigNOW deploy_composite_with_cp &lt;env&gt; &lt;config&gt;</p>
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
<td>env</td>
<td>Yes</td>
<td>Environment to deploy composite to</td>
</tr>
<tr class="even">
<td>config</td>
<td>Yes</td>
<td>Configuration file to use to locate SOA Suite domain to deploy composite to</td>
</tr>
</tbody>
</table>
<h4 id="section-27" class="ListParagraph"></h4>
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
<td>soa.host</td>
<td>Yes</td>
<td>Hostname used to locate SOA Suite server</td>
</tr>
<tr class="even">
<td>wls.server.soa_server1.listener.port</td>
<td>Yes</td>
<td>Port SOA Suite server (named ‘soa_server1’ by default) is listening on</td>
</tr>
<tr class="odd">
<td>wls.admin.username</td>
<td>Yes</td>
<td>Administration user used to connect to domain</td>
</tr>
<tr class="even">
<td>wls.admin.password</td>
<td>Yes</td>
<td>Password for administration user</td>
</tr>
<tr class="odd">
<td>composite.location</td>
<td>Yes</td>
<td>Relative or absolute path to SAR file for composite to be deployed</td>
</tr>
<tr class="even">
<td>composite.cp</td>
<td>Yes</td>
<td>Relative or absolute path to configuration plan to use</td>
</tr>
<tr class="odd">
<td>composite.overwrite</td>
<td>No</td>
<td>Whether to overwrite any existing composite matching the deployed composite’s details</td>
</tr>
<tr class="even">
<td>composite.default</td>
<td>No</td>
<td>Whether the composite being deployed is the default version</td>
</tr>
</tbody>
</table>
<h4 id="section-28" class="ListParagraph"></h4>
<h4 id="example-configuration-4">Example configuration</h4>
<p>soa.host=localhost</p>
<p>wls.server.soa_server1.listener.port=8001</p>
<p>wls.admin.username=weblogic</p>
<p>wls.admin.password={AES}AHphcSZJOITrczv/9889iw==dw25kxa86GAb9gRukVf2eg==</p>
<p>composite.location=custom/resources/examples/sca_HelloWorld_rev1.0.jar</p>
<p>composite.cp=custom/resources/examples/HelloWorld_cfgplan.xml</p>
<h4 id="example-output-8">Example output</h4>
<table>
<tbody>
<tr class="odd">
<td><p>os_prompt&gt; ./ConfigNOW.sh deploy_composite_with_cp local soa11g -Dcomposite.cp=custom/resources/examples/HelloWorld_cfgplan.xml</p>
<p>found setenv.sh</p>
<p>Initializing WebLogic Scripting Tool (WLST) ...</p>
<p>Welcome to WebLogic Server Administration Scripting Shell</p>
<p>Type help() for help on available commands</p>
<p>INFO Loading configuration from file: config/environments/local/soa11g.properties</p>
<p>INFO decrypting passwords in base file first: config/templates/simple/soa11g_template.properties</p>
<p>INFO decrypting passwords in base file first: config/templates/soa11g_template.properties</p>
<p>INFO decrypting passwords in base file first: config/templates/soa11g_template.properties</p>
<p>INFO setenv file verified.</p>
<p>INFO WLST support: True</p>
<p>INFO Running command deploy_composite_with_cp as ant target in build file: core/commands/ant/composite-mgmt.xml</p>
<p>deploy_composite_with_cp:</p>
<p>[echo] oracle.home = /opt/wls1035_native/soa/bin/..</p>
<p>deploy:</p>
<p>[input] skipping input as property serverURL has already been set.</p>
<p>[input] skipping input as property sarLocation has already been set.</p>
<p>setting user/password..., user=weblogic</p>
<p>Processing sar=custom/resources/examples/sca_HelloWorld_rev1.0.jar</p>
<p>Adding sar file - /home/kevinpowe/programming/work/ConfigNOW/custom/resources/examples/sca_HelloWorld_rev1.0.jar</p>
<p>INFO: Creating HTTP connection to host:localhost, port:8001</p>
<p>INFO: Received HTTP response from the server, response code=200</p>
<p>----&gt;Deploying composite success.</p>
<p>INFO Command completed.</p>
<p>BUILD SUCCESS</p></td>
</tr>
</tbody>
</table>
<h3 id="section-29" class="ListParagraph"></h3>
<h3 id="deploy_osb_config">deploy_osb_config</h3>
<p>deploy_osb_config deploys a JAR file containing OSB configuration to a running domain</p>
<h4 id="command-10"> Command</h4>
<p>ConfigNOW deploy_osb_config &lt;env&gt; &lt;config&gt;</p>
<h4 id="parameters-10"> Parameters</h4>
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
<td>env</td>
<td>Yes</td>
<td>Environment to use to locate OSB domain</td>
</tr>
<tr class="even">
<td>config</td>
<td>Yes</td>
<td>Configuration file to use to locate OSB domain to deploy to</td>
</tr>
</tbody>
</table>
<h4 id="section-30" class="ListParagraph"></h4>
<h4 id="properties-used-10"> Properties used</h4>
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
<td>osb.configs</td>
<td>Yes</td>
<td>Comma-separated list of OSB configuration JARs to deploy</td>
</tr>
<tr class="even">
<td>osb.config.&lt;conf&gt;.file</td>
<td>Yes</td>
<td>Full or relative path to OSB configuration file to deploy</td>
</tr>
<tr class="odd">
<td>osb.config.&lt;conf&gt;.file.custom</td>
<td>No</td>
<td>Optional customization file to use when deploying OSB configuration</td>
</tr>
</tbody>
</table>
<h4 id="section-31" class="ListParagraph"></h4>
<h4 id="example-configuration-5"> Example configuration</h4>
<p>osb.configs=appserver</p>
<p>osb.config.appserver.file=C:/Work/ConfigNOW/sbconfig_appserver.jar</p>
<p>osb.config.appserver.file.custom=C:/Work/ConfigNOW/customization.xml</p>
<h4 id="example-output-9"> Example output</h4>
<table>
<tbody>
<tr class="odd">
<td><p>os_prompt&gt;ConfigNOW.cmd deploy_osb_config local osb11g</p>
<p>Initializing WebLogic Scripting Tool (WLST) ...</p>
<p>Welcome to WebLogic Server Administration Scripting Shell</p>
<p>Type help() for help on available commands</p>
<p>INFO =========================================================================</p>
<p>INFO This version of ConfigNOW 4.1 is a Release Candidate and as such will</p>
<p>INFO expire on the 3rd of August 2012. At this time a subsequent Release</p>
<p>INFO Candidate or the final release will be available on our website at:</p>
<p>INFO http://www.integraltech.com.au</p>
<p>INFO =========================================================================</p>
<p>INFO Loading configuration from file: config\environments\local\osb11g.properties</p>
<p>INFO WLST support: True</p>
<p>INFO Running command from jython file: core\commands\deploy_osb_config.py</p>
<p>INFO Establishing connection to Admin Server at URL [t3://localhost:7001], attempt #1</p>
<p>Connecting to t3://localhost:7001 with userid weblogic ...</p>
<p>Successfully connected to Admin Server 'AdminServer' that belongs to domain 'osb11115manualdomain'.</p>
<p>Warning: An insecure protocol was used to connect to the</p>
<p>server. To ensure on-the-wire security, the SSL port or</p>
<p>Admin port should be used instead.</p>
<p>INFO Deploying OSB configuration from file 'C:/Work/ConfigNOW/sbconfig_appserver.jar'</p>
<p>Location changed to domainRuntime tree. This is a read-only tree with DomainMBean as the root.</p>
<p>For more help, use help(domainRuntime)</p>
<p>&lt;trimmed output&gt;</p>
<p>INFO Command completed.</p>
<p>BUILD SUCCESS</p></td>
</tr>
</tbody>
</table>
<h3 id="example">example</h3>
<p>example is an example command implemented using a Jython script. It is provided as part of ConfigNOW as a template for creating custom scripted commands. The Jython implementation can be found in a ConfigNOW distributation at custom\commands\example.py</p>
<h4 id="command-11"> Command</h4>
<p>ConfigNOW example &lt;env&gt; &lt;config&gt;</p>
<h4 id="parameters-11"> Parameters</h4>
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
<td>env</td>
<td>Yes</td>
<td>Environment to pass to command</td>
</tr>
<tr class="even">
<td>config</td>
<td>Yes</td>
<td>Configuration file to pass to command</td>
</tr>
</tbody>
</table>
<h4 id="section-32" class="ListParagraph"></h4>
<h4 id="properties-used-11"> Properties used</h4>
<p>None</p>
<h4 id="example-output-10"> Example output</h4>
<table>
<tbody>
<tr class="odd">
<td><p>os_prompt&gt; ./ConfigNOW.sh example local simple</p>
<p>found setenv.sh</p>
<p>Initializing WebLogic Scripting Tool (WLST) ...</p>
<p>Welcome to WebLogic Server Administration Scripting Shell</p>
<p>Type help() for help on available commands</p>
<p>INFO Loading configuration from file: config/environments/local/simple.properties</p>
<p>INFO setenv file verified.</p>
<p>INFO WLST support: True</p>
<p>INFO Running command from jython file: custom/commands/example.py</p>
<p>INFO wls.oracle.home = /opt/wls1034</p>
<p>INFO running global post command plugin: custom/plugins/example_post.py</p>
<p>INFO wls.oracle.home = /opt/wls1034</p>
<p>INFO Command completed.</p>
<p>BUILD SUCCESS</p></td>
</tr>
</tbody>
</table>
<p><span id="_Ref298947927" class="anchor"><span id="_Toc317790326" class="anchor"></span></span></p>
<h3 id="example_using_ant"> example_using_ant</h3>
<p>example_using_ant is an example command implemented using an Ant build file. It is provided as part of ConfigNOW as a template for creating custom commands implemented using Ant build files. The Ant implementation can be found in a ConfigNOW distribution at custom\commands\ant\example_using_ant.xml</p>
<h4 id="section-33" class="ListParagraph"></h4>
<h4 id="command-12"> Command</h4>
<p>ConfigNOW example_using_ant &lt;env&gt; &lt;config&gt;</p>
<h4 id="parameters-12"> Parameters</h4>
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
<td>env</td>
<td>Yes</td>
<td>Environment to pass to command</td>
</tr>
<tr class="even">
<td>config</td>
<td>Yes</td>
<td>Configuration file to pass to command</td>
</tr>
</tbody>
</table>
<h4 id="section-34" class="ListParagraph"></h4>
<h4 id="properties-used-12"> Properties used</h4>
<p>All</p>
<h4 id="example-output-11"> Example output</h4>
<table>
<tbody>
<tr class="odd">
<td><p>os_prompt&gt; ./ConfigNOW.sh example_using_ant</p>
<p>found setenv.sh</p>
<p>Initializing WebLogic Scripting Tool (WLST) ...</p>
<p>Welcome to WebLogic Server Administration Scripting Shell</p>
<p>Type help() for help on available commands</p>
<p>INFO WLST support: True</p>
<p>INFO running global pre command plugin: custom/plugins/example_using_ant_pre.py</p>
<p>INFO -- in example_using_ant_pre.py - doing some global custom stuff pre ant task...</p>
<p>INFO Running command example_using_ant as ant target in build file: custom/commands/ant/example_using_ant.xml</p>
<p>example_using_ant:</p>
<p>[echo] hello from ant</p>
<p>[echo] wls.oracle.home=${wls.oracle.home}</p>
<p>INFO Command completed.</p>
<p>BUILD SUCCESS</p></td>
</tr>
</tbody>
</table>
<h3 id="section-35" class="ListParagraph"></h3>
<h3 id="help">help</h3>
<p>help displays all available ConfigNOW commands, with a brief description of each command.</p>
<h4 id="command-13"> Command</h4>
<p>ConfigNOW help</p>
<h4 id="parameters-13"> Parameters</h4>
<p>None</p>
<h4 id="properties-used-13"> Properties used</h4>
<p>None</p>
<h4 id="example-output-12"> Example output</h4>
<table>
<tbody>
<tr class="odd">
<td><p>os_prompt&gt; ConfigNOW help</p>
<p>INFO WLST support: False</p>
<p>INFO Running command from jython file: core\commands\help.py</p>
<p>Available commands are:</p>
<p>activate_composite Activate a composite</p>
<p>configure_domain Configure existing WebLogic Domain</p>
<p>configure_obpm Configure Oracle BPM 10g database and applications</p>
<p>create_domain Create WebLogic Domain</p>
<p>db_switchover Database Switchover to Alternate Site</p>
<p>deploy_apps Deploy JEE applications to WebLogic</p>
<p>deploy_composite Deploy a composite</p>
<p>deploy_composite_with_cp Deploy a composite specifying a config plan</p>
<p>deploy_eALOC Deploys eALOC components to target environment</p>
<p>install_obpm Install Oracle BPM 10g</p>
<p>install_osb Install Oracle Service Bus 11g</p>
<p>install_osb10g Install Oracle Service Bus 10g</p>
<p>install_soa_suite Install SOA Suite</p>
<p>install_weblogic Install WebLogic</p>
<p>list_composites List deployed composites</p>
<p>password_encrypter Encrypts all the password properties</p>
<p>retire_composite Retire a composite</p>
<p>run_rcu Runs Repository Creation Utility</p>
<p>set_default_composite Sets a composite revision as the default</p>
<p>setup_oer_reports Setup OER reports in BI Publisher</p>
<p>show_config Display the config as a fully resolved set of properties</p>
<p>start_composite Start a composite</p>
<p>start_wls_admin Start WebLogic admin server</p>
<p>stop_composite Stop a composite</p>
<p>stop_wls_admin Stop WebLogic admin server</p>
<p>undeploy_composite Undeploy a composite</p>
<p>INFO Command completed.</p>
<p>BUILD SUCCESS</p></td>
</tr>
</tbody>
</table>
<h3 id="section-36" class="ListParagraph"></h3>
<h3 id="install_obpm">install_obpm</h3>
<p>install_obpm installs Oracle BPM 10g.</p>
<h4 id="command-14"> Command</h4>
<p>ConfigNOW install_obpm &lt;env&gt; &lt;config&gt; -Dobpm.install.file=&lt;install file location&gt; -Dobpm.home=&lt;obpm home&gt;</p>
<h4 id="parameters-14"> Parameters</h4>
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
<td>env</td>
<td>No</td>
<td>Environment to use to install OBPM</td>
</tr>
<tr class="even">
<td>config</td>
<td>No</td>
<td>Configuration file to use to install OBPM</td>
</tr>
</tbody>
</table>
<h4 id="section-37" class="ListParagraph"></h4>
<h4 id="properties-used-14"> Properties used</h4>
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
<td>obpm.install.file</td>
<td>Yes</td>
<td>File to use to install OBPM</td>
</tr>
<tr class="even">
<td>obpm.home</td>
<td>Yes</td>
<td>Location to install OBPM to</td>
</tr>
<tr class="odd">
<td>password.prompt</td>
<td>No</td>
<td>Whether to prompt for database passwords if not supplied</td>
</tr>
<tr class="even">
<td>global.jdbc.password.value</td>
<td>Yes</td>
<td>Password to set for OBPM database users</td>
</tr>
</tbody>
</table>
<h4 id="section-38" class="ListParagraph"></h4>
<h4 id="example-output-13"> Example output </h4>
<table>
<tbody>
<tr class="odd">
<td><p>os_prompt&gt; ./ConfigNOW.sh install_obpm local soa11g -Dobpm.install.file=/media/Work/OracleBPMEnterpriseWL103200_lin_jvm32.bin -Dobpm.home=/opt/obpm10g -Dglobal.jdbc.password.value=password</p>
<p>found setenv.sh</p>
<p>Initializing WebLogic Scripting Tool (WLST) ...</p>
<p>Welcome to WebLogic Server Administration Scripting Shell</p>
<p>Type help() for help on available commands</p>
<p>INFO Loading configuration from file: config/environments/local/soa11g.properties</p>
<p>INFO setenv file verified.</p>
<p>INFO WLST support: True</p>
<p>INFO Running command install_obpm as ant target in build file: core/commands/ant/build-obpm.xml</p>
<p>validate.obpm.install:</p>
<p>install_obpm:</p>
<p>[echo] Installing Oracle BPM with the following settings:</p>
<p>[echo] ================================================</p>
<p>[echo] OBPM Home: /opt/obpm10g</p>
<p>[echo] ================================================</p>
<p>[echo] Please be patient the silent installer may take several minutes to run.</p>
<p>[exec] Preparing to install...</p>
<p>[exec] Extracting the JRE from the installer archive...</p>
<p>[exec] Unpacking the JRE...</p>
<p>[exec] Extracting the installation resources from the installer archive...</p>
<p>[exec] Configuring the installer for this system's environment...</p>
<p>[exec] Launching installer...</p>
<p>[exec] Preparing SILENT Mode Installation...</p>
<p>[exec] ===============================================================================</p>
<p>[exec] Oracle BPM Enterprise for Oracle WebLogic 10.3(created with InstallAnywhere by Macrovision)</p>
<p>[exec] -------------------------------------------------------------------------------------------</p>
<p>[exec] ===============================================================================</p>
<p>[exec] Installing...</p>
<p>[exec] -------------</p>
<p>[exec] [==================|==================|==================|==================]</p>
<p>[exec] [------------------|------------------|------------------|------------------]</p>
<p>[exec] Installation Complete.</p>
<p>[echo] ================================================</p>
<p>[echo] ================================================</p>
<p>[echo] Oracle BPM Install Finished</p>
<p>[echo] ================================================</p>
<p>[echo] ================================================</p>
<p>INFO Command completed.</p>
<p>BUILD SUCCESS</p></td>
</tr>
</tbody>
</table>
<h3 id="install_osb">install_osb</h3>
<p>install_osb creates a new Oracle Service Bus (11g or higher) installation non-interactively.</p>
<h4 id="command-15"> Command</h4>
<p>ConfigNOW install_osb &lt;env&gt; &lt;config&gt; -Dosb.install.zip=&lt;install file location&gt;</p>
<h4 id="parameters-15"> Parameters</h4>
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
<td>env</td>
<td>Yes</td>
<td>Environment to use while installing OSB</td>
</tr>
<tr class="even">
<td>config</td>
<td>Yes</td>
<td>Configuration file to use to guide OSB installation</td>
</tr>
<tr class="odd">
<td>osb_install_zip</td>
<td>Yes (unless property is specified in configuration properties)</td>
<td>The location of the OSB install file.</td>
</tr>
</tbody>
</table>
<h4 id="properties-used-15"> Properties used</h4>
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
<td>osb.install.zip</td>
<td>Yes (unless osb.install.dir is set)</td>
<td><p>The location of the OSB install file. Tested install files include:</p>
<ul>
<li><p>ofm_osb_generic_11.1.1.4.0_disk1_1of1.zip</p></li>
<li><p>ofm_osb_generic_11.1.1.3.0_disk1_1of1.zip</p></li>
</ul></td>
</tr>
<tr class="even">
<td>osb.install.dir</td>
<td>Yes (unless osb.install.zip is set)</td>
<td>The location of the Disk1 directory of the extract zip file.</td>
</tr>
<tr class="odd">
<td>wls.oracle.home</td>
<td>Yes</td>
<td>The full path of the existing Fusion Middleware (WebLogic) install home</td>
</tr>
<tr class="even">
<td>wls.name</td>
<td>Yes</td>
<td>The name of the existing WebLogic home directory. For all 10.3.x versions of WebLogic this is typically ‘wlserver_10.3’</td>
</tr>
<tr class="odd">
<td>osb.name</td>
<td>Yes</td>
<td>The desired name of the OSB home directory.</td>
</tr>
<tr class="even">
<td>wls.domain.javahome</td>
<td>Yes</td>
<td>The java instance to use for the installation</td>
</tr>
<tr class="odd">
<td>osb.install.tmp.dir</td>
<td>No</td>
<td>The temporary directory to extract the install files to when osb.install.zip property is set. Use this property to change from the default temp directory.</td>
</tr>
<tr class="even">
<td>oui.inventory.directory</td>
<td>Yes (when running on unix)</td>
<td>The directory to create the OUI inventory at</td>
</tr>
<tr class="odd">
<td>oui.install.group</td>
<td>Yes (when running on unix)</td>
<td>The unix group to use for the install (e.g. oinstall)</td>
</tr>
<tr class="even">
<td>oui.inventory.loc</td>
<td>Yes (when running on unix)</td>
<td>The location to create the oraInst.loc file</td>
</tr>
</tbody>
</table>
<h4 id="section-39" class="ListParagraph"></h4>
<h4 id="section-40" class="ListParagraph"></h4>
<h4 id="example-output-14"> Example output</h4>
<table>
<tbody>
<tr class="odd">
<td><p>os_prompt&gt; ./ConfigNOW.sh install_osb local osb11g</p>
<p>Initializing WebLogic Scripting Tool (WLST) ...</p>
<p>Welcome to WebLogic Server Administration Scripting Shell</p>
<p>Type help() for help on available commands</p>
<p>INFO Loading configuration from file: config/environments/local/osb11g.properties</p>
<p>INFO WLST support: True</p>
<p>INFO Running command install_osb as ant target in build file: core/commands/ant/build-osb.xml</p>
<p>validate.osb.install:</p>
<p>populate.osb.rsp:</p>
<p>[copy] Copying 1 file to /home/kevinpowe/programming/ConfigNOW/core/commands/ant/tmp</p>
<p>unzip.osb.install.file:</p>
<p>install_osb:</p>
<p>[echo] Installing OSB with the following settings:</p>
<p>[echo] ================================================</p>
<p>[echo] Middleware Home: /u02/app/oracle/product/fmw/11.1.1</p>
<p>[echo] OSB Home: /u02/app/oracle/product/fmw/11.1.1/Oracle_OSB1</p>
<p>[echo] WL Home: /u02/app/oracle/product/fmw/11.1.1/wlserver_10.3</p>
<p>[echo] ================================================</p>
<p>generic.oui.install:</p>
<p>[echo] Please be patient the silent installer may take several minutes to run.</p>
<p>[exec] Starting Oracle Universal Installer...</p>
<p>[exec] Checking if CPU speed is above 300 MHz. Actual 2768 MHz Passed</p>
<p>[exec] Checking Temp space: must be greater than 150 MB. Actual 7542 MB Passed</p>
<p>[exec] Checking swap space: must be greater than 512 MB. Actual 1725 MB Passed</p>
<p>[exec] Preparing to launch Oracle Universal Installer from /tmp/OraInstall2011-05-06_04-34-16PM. Please wait ...Log: /opt/oracle/oraInventory/logs/install2011-05-06_04-34-16PM.log</p>
<p>[exec] Copyright (c) 1999, 2010, Oracle and/or its affiliates. All rights reserved.</p>
<p>[exec] Reading response file..</p>
<p>[exec] sh: /bin/rpm: not found</p>
<p>[exec] sh: /bin/rpm: not found</p>
<p>[exec] Warning: Check:CertifiedVersions failed.</p>
<p>[exec] Expected result: One of enterprise-5.4,enterprise-4,enterprise-5,redhat-5.4,redhat-4,redhat-5,SuSE-10,SuSE-11</p>
<p>[exec] Actual Result: (Unknown OS version)</p>
<p>[exec] Check complete. The overall result of this check is: Failed &lt;&lt;&lt;&lt;</p>
<p>[exec] Problem: This Oracle software is not certified on the current operating system.</p>
<p>[exec] Recommendation: Make sure you are installing the software on the correct platform.</p>
<p>[exec] Check complete. The overall result of this check is: Failed &lt;&lt;&lt;&lt;</p>
<p>[exec] Problem: Some recommended packages are missing (see above).</p>
<p>[exec] Recommendation: You may actually have installed packages which have obsoleted these, in which case you can successfully continue with the install. If you have not, it is recommended that you do not continue. Refer to the product release notes to find out how to get the missing packages and update the system.</p>
<p>[exec] Expected result: 1024MB</p>
<p>[exec] Actual Result: 2012MB</p>
<p>[exec] Check complete. The overall result of this check is: Passed</p>
<p>[exec] Warning: Check:GLIBC failed.</p>
<p>[exec] TotalMemory Check: Success.</p>
<p>[exec] Verifying data......</p>
<p>[exec] Copying Files...</p>
<p>[exec] -----------20%----------40%----------60%----------80%--------100%</p>
<p>[exec] The installation of Oracle AS Common Toplevel Component, Oracle Service Bus completed successfully.</p>
<p>[delete] Deleting: /home/kevinpowe/programming/ConfigNOW/core/commands/ant/tmp/osb_Oracle_OSB1.rsp</p>
<p>[echo] ================================================</p>
<p>[echo] ================================================</p>
<p>[echo] OSB Install Finished</p>
<p>[echo] ================================================</p>
<p>[echo] ================================================</p>
<p>INFO Command completed.</p>
<p>BUILD SUCCESS</p></td>
</tr>
</tbody>
</table>
<h3 id="section-41" class="ListParagraph"></h3>
<h3 id="install_osb10g">install_osb10g</h3>
<p>install_osb10g creates a new Oracle Service Bus installation non-interactively.</p>
<h4 id="command-16"> Command</h4>
<p>ConfigNOW install_osb10g &lt;env&gt; &lt;config&gt; -Dosb.install.file=&lt;install file location&gt;</p>
<h4 id="parameters-16"> Parameters</h4>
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
<td>env</td>
<td>Yes</td>
<td>Environment to use while installing OSB</td>
</tr>
<tr class="even">
<td>config</td>
<td>Yes</td>
<td>Configuration file to use to guide OSB installation</td>
</tr>
<tr class="odd">
<td>osb_install_file</td>
<td>Yes (unless property is specified in configuration properties)</td>
<td>The location of the OSB install binary.</td>
</tr>
</tbody>
</table>
<h4 id="section-42" class="ListParagraph"></h4>
<h4 id="properties-used-16"> Properties used</h4>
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
<td>osb.install.file</td>
<td>Yes</td>
<td>The location of the OSB install binary.</td>
</tr>
<tr class="even">
<td>wls.bea.home</td>
<td>Yes</td>
<td>The full path of the existing Fusion Middleware (WebLogic) install home</td>
</tr>
<tr class="odd">
<td>wls.name</td>
<td>Yes</td>
<td>The name of the existing WebLogic home directory. For all 10.3.x versions of WebLogic this is typically ‘wlserver_10.3’</td>
</tr>
<tr class="even">
<td>osb.name</td>
<td>Yes</td>
<td>The desired name of the OSB home directory.</td>
</tr>
<tr class="odd">
<td>wls.nodemanager.port</td>
<td>Yes</td>
<td>Port to be used by default nodemanager configuration created on install</td>
</tr>
</tbody>
</table>
<h4 id="section-43" class="ListParagraph"></h4>
<h4 id="example-output-15"> Example output</h4>
<table>
<tbody>
<tr class="odd">
<td><p>os_prompt&gt; ConfigNOW install_osb10g dev osb10g</p>
<p>INFO Loading configuration from file: config\environments\dev\osb10g.properties</p>
<p>INFO WLST support: False</p>
<p>INFO Running command install_osb10g as ant target in build file: core\commands\ant\build-osb10g.xml</p>
<p>validate.osb.install:</p>
<p>populate.silent.xml:</p>
<p>[copy] Copying 1 file to C:\programming\projects\work\ConfigNOW\core\commands\ant\tmp</p>
<p>install_osb10g:</p>
<p>[echo] Temporary folder location: C:\Users\kpowe\AppData\Local\Temp\</p>
<p>[echo] Please be patient the silent installer may take several minutes to run.</p>
<p>[exec] Extracting .................................................................................................</p>
<p>... Done</p>
<p>[delete] Deleting: C:\programming\projects\work\ConfigNOW\core\commands\ant\tmp\silent_osb.x</p>
<p>ml</p>
<p>INFO Command completed.</p>
<p>BUILD SUCCESS</p></td>
</tr>
</tbody>
</table>
<h3 id="section-44" class="ListParagraph"></h3>
<h3 id="section-45" class="ListParagraph"></h3>
<h3 id="install_soa_suite">install_soa_suite</h3>
<p>install_soa_suite creates a new SOA Suite installation non-interactively.</p>
<h4 id="command-17"> Command</h4>
<p>ConfigNOW install_soa_suite &lt;env&gt; &lt;config&gt; [-Dsoa.suite.install.part1.zip=&lt;install file location&gt;]</p>
<h4 id="parameters-17"> Parameters</h4>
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
<td>env</td>
<td>Yes</td>
<td>Environment to use to install SOA Suite</td>
</tr>
<tr class="even">
<td>config</td>
<td>Yes</td>
<td>Configuration file to use to guide SOA Suite installation</td>
</tr>
<tr class="odd">
<td>soa.suite.install.part1.zip</td>
<td>Yes (unless property is specified in configuration properties, or soa.suite.install.zip or soa.suite.install.dir are specified)</td>
<td>Location of the primary SOA Suite install file.</td>
</tr>
<tr class="even">
<td>soa.suite.install.part2.zip</td>
<td>Yes (unless property is specified in configuration properties, or soa.suite.install.zip or soa.suite.install.dir are specified)</td>
<td>Location of the second part of the SOA Suite install file.</td>
</tr>
</tbody>
</table>
<h4 id="section-46" class="ListParagraph"></h4>
<h4 id="section-47" class="ListParagraph"></h4>
<h4 id="properties-used-17"> Properties used</h4>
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
<td>wls.oracle.home</td>
<td>Yes</td>
<td>The full path of the existing Fusion Middleware (WebLogic) install home</td>
</tr>
<tr class="even">
<td>soa.name</td>
<td>Yes</td>
<td>The desired name of the SOA home directory</td>
</tr>
<tr class="odd">
<td>wls.domain.javahome</td>
<td>Yes</td>
<td>The Java instance to use for the installation</td>
</tr>
<tr class="even">
<td>soa.install.tmp.dir</td>
<td>No</td>
<td>The temporary directory to extract the install files to when soa.suite.install.zip, soa.suite.install.part1.zip or soa.suite.install.part2.zip properties are set. Use this property to change from the default temp directory.</td>
</tr>
<tr class="odd">
<td>oui.inventory.directory</td>
<td>Yes (when running on Unix)</td>
<td>The directory to create the OUI inventory in</td>
</tr>
<tr class="even">
<td>oui.install.group</td>
<td>Yes (when running on Unix)</td>
<td>The unix group to use for the install (e.g. oinstall)</td>
</tr>
<tr class="odd">
<td>oui.inventory.loc</td>
<td>Yes (when running on Unix)</td>
<td>The location to create the oraInst.loc file</td>
</tr>
</tbody>
</table>
<h4 id="section-48" class="ListParagraph"></h4>
<h4 id="example-output-16"> Example output</h4>
<table>
<tbody>
<tr class="odd">
<td><p>os_prompt&gt;./ConfigNOW.sh install_soa_suite local soa11g -Dsoa.suite.install.part1.zip=/home/kevinpowe/Downloads/ofm_soa_generic_11.1.1.5.0_disk1_1of2.zip -Dsoa.suite.install.part2.zip=/home/kevinpowe/Downloads/ofm_soa_generic_11.1.1.5.0_disk1_2of2.zip</p>
<p>found setenv.sh</p>
<p>Initializing WebLogic Scripting Tool (WLST) ...</p>
<p>Welcome to WebLogic Server Administration Scripting Shell</p>
<p>Type help() for help on available commands</p>
<p>INFO Loading configuration from file: config/environments/local/soa11g.properties</p>
<p>INFO decrypting passwords in base file first: config/templates/simple/soa11g_template.properties</p>
<p>INFO decrypting passwords in base file first: config/templates/soa11g_template.properties</p>
<p>INFO decrypting passwords in base file first: config/templates/soa11g_template.properties</p>
<p>INFO setenv file verified.</p>
<p>INFO WLST support: True</p>
<p>INFO Running command install_soa_suite as ant target in build file: core/commands/ant/build-soasuite.xml</p>
<p>validate.soa.suite.install:</p>
<p>populate.soa.suite.rsp:</p>
<p>[copy] Copying 1 file to /home/kevinpowe/programming/work/ConfigNOW/core/commands/ant/tmp</p>
<p>unzip.install.files:</p>
<p>remove.soa.install.tmp.dir:</p>
<p>[unzip] Expanding: /home/kevinpowe/Downloads/ofm_soa_generic_11.1.1.5.0_disk1_1of2.zip into /tmp/soa-suite</p>
<p>[unzip] Expanding: /home/kevinpowe/Downloads/ofm_soa_generic_11.1.1.5.0_disk1_2of2.zip into /tmp/soa-suite</p>
<p>install_soa_suite:</p>
<p>[echo] Installing SOA Suite with the following settings:</p>
<p>[echo] ================================================</p>
<p>[echo] Middleware Home: /opt/wls1035_native</p>
<p>[echo] SOA Home: /opt/wls1035_native/soa</p>
<p>[echo] ================================================</p>
<p>generic.oui.install:</p>
<p>[echo] Please be patient the silent installer may take several minutes to run.</p>
<p>[exec] Starting Oracle Universal Installer...</p>
<p>[exec] Checking if CPU speed is above 300 MHz. Actual 2763 MHz Passed</p>
<p>[exec] Checking Temp space: must be greater than 150 MB. Actual 30269 MB Passed</p>
<p>[exec] Checking swap space: must be greater than 512 MB. Actual 3376 MB Passed</p>
<p>[exec] Preparing to launch Oracle Universal Installer from /tmp/OraInstall2011-08-31_03-48-53PM. Please wait ...Log: /home/kevinpowe/oraInventory/logs/install2011-08-31_03-48-53PM.log</p>
<p>[exec] Copyright (c) 1996, 2011, Oracle and/or its affiliates. All rights reserved.</p>
<p>[exec] Reading response file..</p>
<p>[exec] sh: /bin/rpm: not found</p>
<p>[exec] sh: /bin/rpm: not found</p>
<p>[exec] Expected result: One of enterprise-5.4,enterprise-4,enterprise-5,redhat-5.4,redhat-4,redhat-5,SuSE-10,SuSE-11</p>
<p>[exec] Actual Result: (Unknown</p>
<p>[exec] Check complete. The overall result of this check is: Failed &lt;&lt;&lt;&lt;</p>
<p>[exec] Problem: This Oracle software is not certified on the current operating system.</p>
<p>[exec] Recommendation: Make sure you are installing the software on the correct platform.</p>
<p>[exec] Warning: Check:CertifiedVersions failed.</p>
<p>[exec] Check complete. The overall result of this check is: Failed &lt;&lt;&lt;&lt;</p>
<p>[exec] Problem: Some recommended packages are missing (see above).</p>
<p>[exec] Recommendation: You may actually have installed packages which have obsoleted these, in which case you can successfully continue with the install. If you have not, it is recommended that you do not continue. Refer to the product release notes to find out how to get the missing packages and update the system.</p>
<p>[exec] Warning: Check:GLIBC failed.</p>
<p>[exec] Expected result: 1024MB</p>
<p>[exec] Actual Result: 3024MB</p>
<p>[exec] Check complete. The overall result of this check is: Passed</p>
<p>[exec] TotalMemory Check: Success.</p>
<p>[exec] Verifying data......</p>
<p>[exec] Copying Files...</p>
<p>[exec] -----------20%----------40%----------60%----------80%--------100%</p>
<p>[exec] The installation of Oracle AS Common Toplevel Component, Oracle SOA Suite 11g completed successfully.</p>
<p>[delete] Deleting: /home/kevinpowe/programming/work/ConfigNOW/core/commands/ant/tmp/soaSuite_soa.rsp</p>
<p>[echo] ================================================</p>
<p>[echo] ================================================</p>
<p>[echo] SOA Suite Install Finished</p>
<p>[echo] ================================================</p>
<p>[echo] ================================================</p>
<p>INFO Command completed.</p>
<p>BUILD SUCCESS</p></td>
</tr>
</tbody>
</table>
<h3 id="section-49" class="ListParagraph"></h3>
<h3 id="install_weblogic">install_weblogic</h3>
<p>install_weblogic creates a new WebLogic Server installation non-interactively.</p>
<h4 id="command-18"> Command</h4>
<p>ConfigNOW install_weblogic &lt;env&gt; &lt;config&gt; -Dwls.install.file=&lt;install file location&gt;</p>
<h4 id="parameters-18"> Parameters</h4>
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
<td>env</td>
<td>Yes</td>
<td>Environment to perform installation for</td>
</tr>
<tr class="even">
<td>config</td>
<td>Yes</td>
<td>Configuration file to use to install WebLogic Server</td>
</tr>
</tbody>
</table>
<h4 id="section-50" class="ListParagraph"></h4>
<h4 id="properties-used-18"> Properties used</h4>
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
<td>wls.install.file</td>
<td>Yes</td>
<td>The location of the WebLogic install binary.</td>
</tr>
<tr class="even">
<td>wls.oracle.home</td>
<td>Yes</td>
<td>The full path of the Fusion Middleware home that will be created as part of installing WebLogic Server</td>
</tr>
<tr class="odd">
<td>wls.name</td>
<td>Yes</td>
<td>The name of the WebLogic home directory that will be created.</td>
</tr>
<tr class="even">
<td>wls.nodemanager.port</td>
<td>Yes</td>
<td>Port to be used by default nodemanager configuration created on install</td>
</tr>
</tbody>
</table>
<h4 id="example-configuration-6"> Example configuration</h4>
<p>wls.oracle.home=/opt/wls1035</p>
<p>wls.name=wlserver_10.3</p>
<p>wls.domain.javahome=/opt/jdk1.6.0_25</p>
<h4 id="example-output-17"> Example output</h4>
<table>
<tbody>
<tr class="odd">
<td><p>os_prompt&gt; ./ConfigNOW.sh install_weblogic local wls1035 -Dwls.install.file=/home/kevinpowe/Downloads/wls1035_generic.jar</p>
<p>found setenv.sh</p>
<p>Initializing WebLogic Scripting Tool (WLST) ...</p>
<p>Welcome to WebLogic Server Administration Scripting Shell</p>
<p>Type help() for help on available commands</p>
<p>INFO Loading configuration from file: config/environments/local/wls1035.properties</p>
<p>INFO setenv file verified.</p>
<p>INFO WLST support: True</p>
<p>INFO Running command install_weblogic as ant target in build file: core/commands/ant/build-weblogic.xml</p>
<p>validate.weblogic.install:</p>
<p>populate.silent.xml:</p>
<p>[copy] Copying 1 file to /home/kevinpowe/programming/work/RECTBETA2/core/commands/ant/tmp</p>
<p>install_weblogic:</p>
<p>[echo] Temporary folder location: /tmp</p>
<p>[echo] Installing WebLogic with the following settings:</p>
<p>[echo] ================================================</p>
<p>[echo] BEA/Oracle Home: /opt/wls1035</p>
<p>[echo] WebLogic Home: /opt/wls1035/wlserver_10.3</p>
<p>[echo] Node Manager Port: 5556</p>
<p>[echo] ================================================</p>
<p>[echo] Please be patient the silent installer may take several minutes to run.</p>
<p>[echo] Performing install from jar file.</p>
<p>[delete] Deleting: /home/kevinpowe/programming/work/RECTBETA2/core/commands/ant/tmp/silent_weblogic.xml</p>
<p>[echo] ================================================</p>
<p>[echo] ================================================</p>
<p>[echo] WebLogic Install Finished</p>
<p>[echo] ================================================</p>
<p>[echo] ================================================</p>
<p>INFO Command completed.</p>
<p>BUILD SUCCESS</p></td>
</tr>
</tbody>
</table>
<p><span id="_Toc317790333" class="anchor"><span id="_Toc319506428" class="anchor"><span id="_Toc319506486" class="anchor"><span id="_Toc319506672" class="anchor"><span id="_Ref292455862" class="anchor"></span></span></span></span></span></p>
<h3 id="list_composites">list_composites</h3>
<p>list_composites lists metadata for all composites deployed in a SOA Suite domain.</p>
<h4 id="command-19"> Command</h4>
<p>ConfigNOW list_composites &lt;env&gt; &lt;config&gt;</p>
<h4 id="parameters-19"> Parameters</h4>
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
<td>Environment to list composites for</td>
</tr>
<tr class="even">
<td>Config</td>
<td>Yes</td>
<td>Configuration file to use to locate SOA Suite domain</td>
</tr>
</tbody>
</table>
<h4 id="section-51" class="ListParagraph"></h4>
<h4 id="properties-used-19"> Properties used</h4>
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
<td>soa.host</td>
<td>Yes</td>
<td>Hostname used to locate SOA Suite server</td>
</tr>
<tr class="even">
<td>wls.server.soa_server1.listener.port</td>
<td>Yes</td>
<td>Port SOA Suite server (named ‘soa_server1’ by default) is listening on</td>
</tr>
<tr class="odd">
<td>wls.admin.username</td>
<td>Yes</td>
<td>Administration user used to connect to domain</td>
</tr>
<tr class="even">
<td>wls.admin.password</td>
<td>Yes</td>
<td>Password for administration user</td>
</tr>
</tbody>
</table>
<h4 id="section-52" class="ListParagraph"></h4>
<h4 id="example-configuration-7"> Example configuration</h4>
<p>soa.host=localhost</p>
<p>wls.server.soa_server1.listener.port=8001</p>
<p>wls.admin.username=weblogic</p>
<p>wls.admin.password={AES}AHphcSZJOITrczv/9889iw==dw25kxa86GAb9gRukVf2eg==</p>
<h4 id="example-output-18"> Example output</h4>
<table>
<tbody>
<tr class="odd">
<td><p>os_prompt&gt; ./ConfigNOW.sh list_composites local soa11g</p>
<p>found setenv.sh</p>
<p>Initializing WebLogic Scripting Tool (WLST) ...</p>
<p>Welcome to WebLogic Server Administration Scripting Shell</p>
<p>Type help() for help on available commands</p>
<p>INFO Loading configuration from file: config/environments/local/soa11g.properties</p>
<p>INFO decrypting passwords in base file first: config/templates/simple/soa11g_template.properties</p>
<p>INFO decrypting passwords in base file first: config/templates/soa11g_template.properties</p>
<p>INFO decrypting passwords in base file first: config/templates/soa11g_template.properties</p>
<p>INFO setenv file verified.</p>
<p>INFO WLST support: True</p>
<p>INFO Running command list_composites as ant target in build file: core/commands/ant/composite-mgmt.xml</p>
<p>list_composites:</p>
<p>[echo] oracle.home = /opt/wls1035_native/soa/bin/..</p>
<p>listDeployedComposites:</p>
<p>[input] skipping input as property host has already been set.</p>
<p>[input] skipping input as property port has already been set.</p>
<p>[input] skipping input as property user has already been set.</p>
<p>[secure-input] skipping secure-input as property password has already been set.</p>
<p>INFO skipping secure-input as property password has already been set.</p>
<p>[echo] oracle.home = /opt/wls1035_native/soa/bin/..</p>
<p>compositeMgrTask:</p>
<p>[java] Connecting to: service:jmx:t3://brother-eye:8001/jndi/weblogic.management.mbeanservers.runtime</p>
<p>[java] connection initiated</p>
<p>[java] Following 2 composites are currently deployed to the platform:</p>
<p>[java] 1. SimpleApproval[1.0], partition=default, mode=active, state=on, isDefault=true, deployedTime=2011-11-02T12:37:16.311+11:00</p>
<p>[java] 2. schema-restriction[01.00.00], partition=default, mode=active, state=on, isDefault=true, deployedTime=2011-11-02T14:15:32.261+11:00</p>
<p>INFO Command completed.</p></td>
</tr>
</tbody>
</table>
<p><span id="_Toc317790334" class="anchor"><span id="_Toc319506429" class="anchor"><span id="_Toc319506487" class="anchor"><span id="_Toc319506673" class="anchor"></span></span></span></span></p>
<h3 id="opatch_xxx">opatch_XXX</h3>
<p>opatch_apply,opatch_lsinventory , opatch_rollback command applies oracle patches to offline domain. It’s based on Oracle’s opatch utility.</p>
<h4 id="command-20"> Command</h4>
<p>ConfigNOW opatch_apply &lt;env&gt; &lt;config&gt;</p>
<p>ConfigNOW opatch_lsinventory &lt;env&gt; &lt;config&gt;</p>
<p>ConfigNOW opatch_rollback &lt;env&gt; &lt;config&gt;</p>
<h4 id="parameters-20"> Parameters</h4>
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
<td>Environment to apply the patch for</td>
</tr>
<tr class="even">
<td>Config</td>
<td>Yes</td>
<td>Configuration file to use to pickup details like Oracle_Home , patch directory etc</td>
</tr>
</tbody>
</table>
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
<td>opatch.patchesdir</td>
<td>Yes</td>
<td>The directory that contains the Patch zip file</td>
</tr>
<tr class="even">
<td>opatch.patchname</td>
<td>Yes</td>
<td>Name of the patch file</td>
</tr>
<tr class="odd">
<td>opatch.patchid</td>
<td>Yes</td>
<td>Patch ID as specified by Oracle</td>
</tr>
</tbody>
</table>
<h4 id="example-output-19"> Example output</h4>
<table>
<tbody>
<tr class="odd">
<td><p>OS Prompt&gt;ConfigNOW opatch_lsinventory local soa12c</p>
<p>Java HotSpot(TM) 64-Bit Server VM warning: ignoring option MaxPermSize=256m; sup</p>
<p>port was removed in 8.0</p>
<p>Initializing WebLogic Scripting Tool (WLST) ...</p>
<p>Welcome to WebLogic Server Administration Scripting Shell</p>
<p>Type help() for help on available commands</p>
<p>INFO =========================================================================</p>
<p>INFO ConfigNOW 4.1.7</p>
<p>INFO The latest releases of ConfigNOW are available at our website at:</p>
<p>INFO http://www.integraltech.com.au</p>
<p>INFO =========================================================================</p>
<p>INFO Loading configuration from file: config\environments\local\soa12c.properti</p>
<p>es</p>
<p>INFO setenv file verified.</p>
<p>INFO WLST support: True</p>
<p>INFO Running command opatch_lsinventory as ant target in build file: core\comma</p>
<p>nds\ant\opatch.xml</p>
<p>opatch_lsinventory:</p>
<p>[echo] Applying an Oracle Patch using oPatch and the following settings:</p>
<p>[echo] =================================================================</p>
<p>[echo] Middleware Home: C:/Oracle12c</p>
<p>[echo] =================================================================</p>
<p>generic.opatch.run:</p>
<p>[echo] Please be patient the oPatch tools may take several minutes to run.</p>
<p>[echo] IMPORTANT: Please note that on Windows oPatch commands may need to b</p>
<p>e run as Administrator</p>
<p>[echo] IMPORTANT: If you are receiving message about a locked inventory or</p>
<p>OPatch is throwing</p>
<p>[echo] IMPORTANT: Null pointers, then this is likely your issue</p>
<p>[exec] Oracle Interim Patch Installer version 13.2.0.0.0</p>
<p>[exec] Copyright (c) 2014, Oracle Corporation. All rights reserved.</p>
<p>[exec]</p>
<p>[exec]</p>
<p>[exec] Oracle Home : C:/Oracle12c</p>
<p>[exec] Central Inventory : C:\Program Files (x86)\Oracle\Inventory</p>
<p>[exec] from : n/a</p>
<p>[exec] OPatch version : 13.2.0.0.0</p>
<p>[exec] OUI version : 13.2.0.0.0</p>
<p>[exec] Log file location : C:/Oracle12c\cfgtoollogs\opatch\opatch2016-07-01</p>
<p>_09-41-59AM_1.log</p>
<p>[exec]</p>
<p>[exec]</p>
<p>[exec] OPatch detects the Middleware Home as &quot;C:\Oracle12c&quot;</p>
<p>[exec]</p>
<p>[exec] Jul 01, 2016 9:43:17 AM oracle.sysman.oii.oiii.OiiiInstallAreaContro</p>
<p>l initAreaControl</p>
<p>[exec] INFO: Install area Control created with access level 0</p>
<p>[exec] Lsinventory Output file location : C:/Oracle12c\cfgtoollogs\opatch\l</p>
<p>sinv\lsinventory2016-07-01_09-41-59AM.txt</p>
<p>[exec]</p>
<p>[exec] --------------------------------------------------------------------</p>
<p>------------</p>
<p>[exec]</p>
<p>[exec] There are no Interim patches installed in this Oracle Home.</p>
<p>[exec]</p>
<p>[exec]INFO Command completed.</p>
<p>BUILD SUCCESS</p></td>
</tr>
</tbody>
</table>
<h4 id="section-53" class="ListParagraph"></h4>
<h3 id="validate_config">Validate_config</h3>
<p>Validate_config command verifies for the completeness and correctness of the properties in the supplied properties file. This command is useful when you are first building up the config files for a specific environment to ensure the requirements of property inheritance are covered.</p>
<h4 id="command-21"> Command</h4>
<p>ConfigNOW validate_config &lt;env&gt; &lt;config&gt;</p>
<h4 id="parameters-21"> Parameters</h4>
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
<td>Environment name</td>
</tr>
<tr class="even">
<td>Config</td>
<td>Yes</td>
<td>Configuration file to validate the properties of</td>
</tr>
</tbody>
</table>
<h4 id="properties-used-21"> Properties used</h4>
<p>No specific propert is required as long as you supply the name of the properties file whose config need to validated.</p>
<h4 id="example-output-20"> Example output</h4>
<table>
<tbody>
<tr class="odd">
<td><p>Initializing WebLogic Scripting Tool (WLST) ...</p>
<p>Welcome to WebLogic Server Administration Scripting Shell</p>
<p>Type help() for help on available commands</p>
<p>INFO =========================================================================</p>
<p>INFO ConfigNOW 4.2</p>
<p>INFO The latest releases of ConfigNOW are available at our website at:</p>
<p>INFO http://www.integraltech.com.au</p>
<p>INFO =========================================================================</p>
<p>1.8.0_91</p>
<p>INFO Loading configuration from file: config\environments\local\simple12c.properties</p>
<p>INFO setenv file verified.</p>
<p>INFO WLST support: True</p>
<p>INFO Running command from jython file: core\commands\validate_config.py</p>
<p>INFO Validating Configuration</p>
<p>INFO Command completed.</p>
<p>BUILD SUCCESS</p></td>
</tr>
</tbody>
</table>
<h3 id="password_encrypter">password_encrypter</h3>
<p>password_encrypter encrypts all password properties (any property ending in .password) in the properties files identified by command parameters, and writes the encrypted password values back to the properties file.</p>
<h4 id="command-22"> Command</h4>
<p>ConfigNOW password_encrypter &lt;env&gt; &lt;config&gt;</p>
<h4 id="parameters-22"> Parameters</h4>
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
<td>Environment to encrypt passwords for</td>
</tr>
<tr class="even">
<td>Config</td>
<td>Yes</td>
<td>Configuration file to use to encrypt passwords in chain of files</td>
</tr>
</tbody>
</table>
<h4 id="section-54" class="ListParagraph"></h4>
<h4 id="properties-used-22">Properties used</h4>
<p>None</p>
<h4 id="example-output-21"> Example output</h4>
<table>
<tbody>
<tr class="odd">
<td><p>os_prompt&gt; ConfigNOW password_encrypter dev soa11g</p>
<p>INFO Loading configuration from file: config\environments\dev\soa11g.properties</p>
<p>INFO WLST support: False</p>
<p>INFO Running command from jython file: core\commands\password_encrypter.py</p>
<p>INFO config file location :config\environments\dev\soa11g</p>
<p>INFO Encrypting Passwords in config file</p>
<p>INFO Command completed.</p>
<p>BUILD SUCCESS</p></td>
</tr>
</tbody>
</table>
<h3 id="run_rcu">run_rcu</h3>
<p>run_rcu runs the repository creation utility to create database schemas for Fusion products.</p>
<h4 id="command-23"> Command</h4>
<p>ConfigNOW run_rcu &lt;env&gt; &lt;config&gt; [-Ddrop.rcu.schemas=true]</p>
<h4 id="parameters-23"> Parameters</h4>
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
<td>env</td>
<td>Yes</td>
<td>Environment to run RCU for</td>
</tr>
<tr class="even">
<td>config</td>
<td>Yes</td>
<td>Configuration file to use to run RCU</td>
</tr>
<tr class="odd">
<td>drop.rcu.schemas</td>
<td>No</td>
<td>Indicates RCU should drop the configured schemas</td>
</tr>
</tbody>
</table>
<h4 id="section-55" class="ListParagraph"></h4>
<h4 id="properties-used-23"> Properties used</h4>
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
<td>rcu.home</td>
<td>Yes</td>
<td>The RCU home directory. Under this directory ‘bin/rcu.bat’ or ‘bin/rcu’ can be found.</td>
</tr>
<tr class="even">
<td>soa.sys.db.url</td>
<td>Yes</td>
<td>JDBC URL to access the database instance used by RCU</td>
</tr>
<tr class="odd">
<td>soa.schema.prefix</td>
<td>Yes</td>
<td>Database prefix to use when creating/dropping database tables. This allows multiple instances of a product to co-exist in the same database schema.</td>
</tr>
<tr class="even">
<td>rcu.db.sys.password</td>
<td>No</td>
<td>SYS password used to connect to database as an administrative user. If this is not set, run_rcu will prompt the user for the SYS password.</td>
</tr>
</tbody>
</table>
<h4 id="section-56" class="ListParagraph"></h4>
<h4 id="example-configuration-8"> Example configuration</h4>
<p>rcu.home=/home/batman/rcuTemp/rcuHome</p>
<p>soa.sys.db.url=jdbc:oracle:thin:@localhost:1521:xe</p>
<p>soa.schema.prefix=DEV</p>
<h4 id="section-57" class="ListParagraph"></h4>
<h4 id="example-output-22"> Example output</h4>
<table>
<tbody>
<tr class="odd">
<td><p>os_prompt&gt;confignow run_rcu local soa11g -Ddrop.rcu.schemas=true</p>
<p>Initializing WebLogic Scripting Tool (WLST) ...</p>
<p>Welcome to WebLogic Server Administration Scripting Shell</p>
<p>Type help() for help on available commands</p>
<p>INFO Loading configuration from file: config\environments\local\soa11g.properties</p>
<p>INFO setenv file verified.</p>
<p>INFO WLST support: True</p>
<p>INFO Running command from jython file: core\commands\run_rcu.py</p>
<p>INFO Executing RCU</p>
<p>[Enter the sys database password]</p>
<p>I got this:</p>
<p>C:/Oracle/Middleware/rcuHome\bin\rcu.bat -silent -dropRepository -databaseType ORACLE -connectString jdbc:oracle:thin:@l</p>
<p>ocalhost:1521:xe -dbUser sys -dbRole sysdba -schemaPrefix DEV -component MDS -component SOAINFRA -component BAM -compone</p>
<p>nt ORASDPM -f &lt; C:\Users\kpowe\AppData\Local\Temp\tmp19</p>
<p>Processing command line ....</p>
<p>Repository Creation Utility - Checking Prerequisites</p>
<p>Checking Global Prerequisites</p>
<p>Repository Creation Utility - Checking Prerequisites</p>
<p>Checking Component Prerequisites</p>
<p>Repository Creation Utility - Drop</p>
<p>Repository Drop in progress.</p>
<p>Percent Complete: 5</p>
<p>Percent Complete: 5</p>
<p>Percent Complete: 10</p>
<p>Percent Complete: 30</p>
<p>Percent Complete: 45</p>
<p>Percent Complete: 45</p>
<p>Percent Complete: 48</p>
<p>Percent Complete: 54</p>
<p>Percent Complete: 69</p>
<p>Percent Complete: 69</p>
<p>Percent Complete: 72</p>
<p>Percent Complete: 78</p>
<p>Percent Complete: 81</p>
<p>Percent Complete: 81</p>
<p>Percent Complete: 84</p>
<p>Percent Complete: 87</p>
<p>Percent Complete: 97</p>
<p>Percent Complete: 100</p>
<p>Repository Creation Utility: Drop - Completion Summary</p>
<p>Database details:</p>
<p>Connect Descriptor : jdbc:oracle:thin:@localhost:1521:xe</p>
<p>Connected As : sys</p>
<p>Prefix for (prefixable) Schema Owners : DEV</p>
<p>RCU Logfile : C:\Oracle\Middleware\rcuHome\rcu\log\logdir.2012-10-10_14-38\rcu.log</p>
<p>Component schemas dropped:</p>
<p>Component Status Logfile</p>
<p>Metadata Services Success C:\Oracle\Middleware\rcuHome\rcu\log\logdir.2012-10-10_14-38\mds.log</p>
<p>SOA Infrastructure Success C:\Oracle\Middleware\rcuHome\rcu\log\logdir.2012-10-10_14-38\soainfra.log</p>
<p>Business Activity Monitoring Success C:\Oracle\Middleware\rcuHome\rcu\log\logdir.2012-10-10_14-38\bam.log</p>
<p>User Messaging Service Success C:\Oracle\Middleware\rcuHome\rcu\log\logdir.2012-10-10_14-38\orasdpm.log</p>
<p>Repository Creation Utility - Drop : Operation Completed</p>
<p>INFO Command completed.</p>
<p>BUILD SUCCESS</p></td>
</tr>
</tbody>
</table>
<p><span id="_Toc317790337" class="anchor"><span id="_Toc319506432" class="anchor"><span id="_Toc319506490" class="anchor"><span id="_Toc319506676" class="anchor"><span id="_Ref299026621" class="anchor"><span id="_Ref299026623" class="anchor"></span></span></span></span></span></span></p>
<h3 id="set_default_composite">set_default_composite</h3>
<p>set_default_composite sets the default revision number for a particular composite.</p>
<h4 id="command-24"> Command</h4>
<p>ConfigNOW set_default_composite &lt;env&gt; &lt;config&gt;</p>
<h4 id="parameters-24"> Parameters</h4>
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
<td>env</td>
<td>Yes</td>
<td>Environment to use to locate SOA Suite domain</td>
</tr>
<tr class="even">
<td>config</td>
<td>Yes</td>
<td>Configuration file to use to locate SOA Suite domain</td>
</tr>
</tbody>
</table>
<h4 id="section-58" class="ListParagraph"></h4>
<h4 id="properties-used-24"> Properties used</h4>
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
<td>soa.host</td>
<td>Yes</td>
<td>Hostname used to locate SOA Suite server</td>
</tr>
<tr class="even">
<td>wls.server.soa_server1.listener.port</td>
<td>Yes</td>
<td>Port SOA Suite server (named ‘soa_server1’ by default) is listening on</td>
</tr>
<tr class="odd">
<td>wls.admin.username</td>
<td>Yes</td>
<td>Administration user used to connect to domain</td>
</tr>
<tr class="even">
<td>wls.admin.password</td>
<td>Yes</td>
<td>Password for administration user</td>
</tr>
<tr class="odd">
<td>composite.name</td>
<td>Yes</td>
<td>Name of composite to set default revision for</td>
</tr>
<tr class="even">
<td>composite.revision</td>
<td>Yes</td>
<td>Revision to set as default for composite</td>
</tr>
</tbody>
</table>
<h4 id="section-59" class="ListParagraph"></h4>
<h4 id="example-configuration-9"> Example configuration</h4>
<p>soa.host=localhost</p>
<p>wls.server.soa_server1.listener.port=8001</p>
<p>wls.admin.username=weblogic</p>
<p>wls.admin.password={AES}AHphcSZJOITrczv/9889iw==dw25kxa86GAb9gRukVf2eg==</p>
<p>composite.name=HelloWorld</p>
<p>composite.revision=1.0</p>
<h4 id="example-output-23"> Example output</h4>
<table>
<tbody>
<tr class="odd">
<td><p>os_prompt&gt; ./ConfigNOW.sh set_default_composite local soa11g -Dcomposite.name=HelloWorld -Dcomposite.revision=1.0</p>
<p>found setenv.sh</p>
<p>Initializing WebLogic Scripting Tool (WLST) ...</p>
<p>Welcome to WebLogic Server Administration Scripting Shell</p>
<p>Type help() for help on available commands</p>
<p>INFO Loading configuration from file: config/environments/local/soa11g.properties</p>
<p>INFO decrypting passwords in base file first: config/templates/simple/soa11g_template.properties</p>
<p>INFO decrypting passwords in base file first: config/templates/soa11g_template.properties</p>
<p>INFO decrypting passwords in base file first: config/templates/soa11g_template.properties</p>
<p>INFO setenv file verified.</p>
<p>INFO WLST support: True</p>
<p>INFO Running command set_default_composite as ant target in build file: core/commands/ant/composite-mgmt.xml</p>
<p>set_default_composite:</p>
<p>[echo] oracle.home = /opt/wls1035_native/soa/bin/..</p>
<p>assignDefaultComposite:</p>
<p>[input] skipping input as property host has already been set.</p>
<p>[input] skipping input as property port has already been set.</p>
<p>[input] skipping input as property user has already been set.</p>
<p>[secure-input] skipping secure-input as property password has already been set.</p>
<p>INFO skipping secure-input as property password has already been set.</p>
<p>[input] skipping input as property compositeName has already been set.</p>
<p>[input] skipping input as property revision has already been set.</p>
<p>[echo] oracle.home = /opt/wls1035_native/soa/bin/..</p>
<p>compositeMgrTask:</p>
<p>[java] Connecting to: service:jmx:t3://localhost:8001/jndi/weblogic.management.mbeanservers.runtime</p>
<p>[java] connection initiated</p>
<p>[java] Composite (default/HelloWorld!1.0) is successfully set as default composite.</p>
<p>INFO Command completed.</p>
<p>BUILD SUCCESS</p></td>
</tr>
</tbody>
</table>
<p><span id="_Toc317790338" class="anchor"><span id="_Toc319506433" class="anchor"><span id="_Toc319506491" class="anchor"><span id="_Toc319506677" class="anchor"></span></span></span></span></p>
<h3 id="setup_oer_reports">setup_oer_reports</h3>
<p>setup_oer_reports packages and deploys Oracle Enterprise Repository reports into a Business Intelligence Publisher domain.</p>
<h4 id="command-25"> Command</h4>
<p>ConfigNOW setup_oer_reports &lt;env&gt; &lt;config&gt;</p>
<h4 id="parameters-25"> Parameters</h4>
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
<td>env</td>
<td>Yes</td>
<td>Environment to use to locate SOA Suite domain</td>
</tr>
<tr class="even">
<td>config</td>
<td>Yes</td>
<td>Configuration file to use to locate SOA Suite domain</td>
</tr>
</tbody>
</table>
<h4 id="section-60" class="ListParagraph"></h4>
<h4 id="properties-used-25"> Properties used</h4>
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
<td>oer.name</td>
<td>Yes</td>
<td>Subdirectory underneath Oracle Home for OER installation</td>
</tr>
<tr class="even">
<td>INSTALL_PATH</td>
<td>Yes</td>
<td>Directory for Oracle home</td>
</tr>
<tr class="odd">
<td>wls.domain.dir</td>
<td>Yes</td>
<td>Root directory of WebLogic Server domain</td>
</tr>
<tr class="even">
<td>bi.publisher.app.location</td>
<td>Yes</td>
<td>Directory to use to create packaged application</td>
</tr>
<tr class="odd">
<td>bi.publisher.oer.xmlp.zip</td>
<td>Yes</td>
<td>Location of Business Intelligence reports to package</td>
</tr>
<tr class="even">
<td>bi.publisher.manual.dir</td>
<td>Yes</td>
<td>Directory under which deployable reports applications can be found</td>
</tr>
<tr class="odd">
<td>bi.publisher.wls.target</td>
<td>Yes</td>
<td>Target servers in domain to deploy application to</td>
</tr>
</tbody>
</table>
<h4 id="section-61" class="ListParagraph"></h4>
<h4 id="section-62" class="ListParagraph"></h4>
<h4 id="example-configuration-10"> Example configuration</h4>
<p>oer.name=repository111</p>
<p>INSTALL_PATH=/opt/wls1035_osb11115</p>
<p>wls.domain.dir=${INSTALL_PATH}/admin</p>
<p>bi.publisher.app.location=${wls.domain.dir}/apps/xmlpserver</p>
<p>bi.publisher.oer.xmlp.zip=${wls.oracle.home}/${oer.name}/core/tools/solutions/reports/BIP-Oracle.zip</p>
<p>bi.publisher.manual.dir=/home/kevinpowe/Downloads/bi/Oracle_Business_Intelligence_Publisher_Standalone/manual</p>
<p>bi.publisher.wls.target=AdminServer</p>
<h4 id="example-output-24"> Example output</h4>
<table>
<tbody>
<tr class="odd">
<td><p>os_prompt&gt; ./ConfigNOW.sh setup_oer_reports local oer_simple</p>
<p>found setenv.sh</p>
<p>Initializing WebLogic Scripting Tool (WLST) ...</p>
<p>Welcome to WebLogic Server Administration Scripting Shell</p>
<p>Type help() for help on available commands</p>
<p>INFO Loading configuration from file: config/environments/local/oer_simple.properties</p>
<p>INFO setenv file verified.</p>
<p>INFO WLST support: True</p>
<p>INFO running global pre command plugin: custom/plugins/setup_oer_reports_pre.py</p>
<p>INFO Running command setup_oer_reports as ant target in build file: core/commands/ant/build-bi-publisher.xml</p>
<p>validate.oer.reports.properties:</p>
<p>setup_oer_reports:</p>
<p>[unzip] Expanding: /opt/wls1035_osb11115/repository111/core/tools/solutions/reports/BIP-Oracle.zip into /opt/wls1035_osb11115/admin/apps/xmlpserver</p>
<p>[move] Moving 251 files to /opt/wls1035_osb11115/admin/apps/xmlpserver</p>
<p>validate.bi.deploy.properties:</p>
<p>deploy_bipublisher10_weblogic:</p>
<p>[unzip] Expanding: /home/kevinpowe/Downloads/bi/Oracle_Business_Intelligence_Publisher_Standalone/manual/generic/xmlpserver.war into /opt/wls1035_osb11115/admin/apps/xmlpserver</p>
<p>[java] weblogic.Deployer invoked with options: -adminurl t3://brother-eye:7001 -username weblogic -name xmlpserver -deploy -targets AdminServer -verbose /opt/wls1035_osb11115/admin/apps/xmlpserver</p>
<p>[java] &lt;23/02/2012 6:49:24 PM EST&gt; &lt;Info&gt; &lt;J2EE Deployment SPI&gt; &lt;BEA-260121&gt; &lt;Initiating deploy operation for application, xmlpserver [archive: /opt/wls1035_osb11115/admin/apps/xmlpserver], to AdminServer .&gt;</p>
<p>[java] Task 0 initiated: [Deployer:149026]deploy application xmlpserver on AdminServer.</p>
<p>[java] Task 0 completed: [Deployer:149026]deploy application xmlpserver on AdminServer.</p>
<p>[java] Target state: deploy completed on Server AdminServer</p>
<p>[java] Target Assignments:</p>
<p>[java] + xmlpserver AdminServer</p>
<p>INFO Command completed.</p>
<p>BUILD SUCCESS</p></td>
</tr>
</tbody>
</table>
<h3 id="section-63" class="ListParagraph"></h3>
<h3 id="show_config">show_config</h3>
<p>show_config shows the properties used by ConfigNOW at runtime for a particular environment and configuration file combination, with any property references fully resolved. Any password properties will be displayed as masked ‘****’</p>
<h4 id="command-26"> Command</h4>
<p>ConfigNOW show_config &lt;env&gt; &lt;config&gt;</p>
<h4 id="parameters-26"> Parameters</h4>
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
<td>env</td>
<td>Yes</td>
<td>Environment to show configuration properties for</td>
</tr>
<tr class="even">
<td>config</td>
<td>Yes</td>
<td>Configuration file to use to show configuration properties</td>
</tr>
</tbody>
</table>
<h4 id="section-64" class="ListParagraph"></h4>
<h4 id="properties-used-26"> Properties used</h4>
<p>None</p>
<h4 id="examples"> Examples</h4>
<table>
<tbody>
<tr class="odd">
<td><p>os_prompt&gt; ConfigNOW show_config local simple</p>
<p>INFO Loading configuration from file: config\environments\local\simple.properties</p>
<p>INFO WLST support: False</p>
<p>INFO Running command from jython file: core\commands\show_config.py</p>
<p>Configuration properties are:</p>
<p>config_file_location=config\environments\local\simple.properties</p>
<p>nodemanager.arguments=</p>
<p>nodemanager.crashrecovery=true</p>
<p>nodemanager.logcount=10</p>
<p>nodemanager.loglimit=10000</p>
<p>nodemanager.password=****</p>
<p>nodemanager.username=weblogic</p>
<p>redback.version=N/A</p>
<p>validation=on</p>
<p>wl.host=localhost</p>
<p>wls.admin.listener.address=localhost</p>
<p>wls.admin.listener.port=7001</p>
<p>wls.admin.name=as</p>
<p>wls.admin.password=****</p>
<p>wls.admin.startup.timeout=20</p>
<p>wls.admin.username=weblogic</p>
<p>wls.admin.vmarguments=-Xms512m -Xmx1024m</p>
<p>wls.bea.home=c:/oracle/middleware</p>
<p>wls.domain.dir=c:/oracle/middleware/domains</p>
<p>wls.domain.javahome=c:/oracle/middleware/jdk160_18</p>
<p>wls.domain.machine.machine1.name=machine1</p>
<p>wls.domain.machine.machine1.nodemanager.address=localhost</p>
<p>wls.domain.machine.machine1.nodemanager.port=5002</p>
<p>wls.domain.machine.machine1.nodemanager.type=Plain</p>
<p>wls.domain.machine.machine1.postBindGID=nobody</p>
<p>wls.domain.machine.machine1.postBindGIDEnabled=false</p>
<p>wls.domain.machine.machine1.postBindUID=nobody</p>
<p>wls.domain.machine.machine1.postBindUIDEnabled=false</p>
<p>wls.domain.machine.machine1.type=UnixMachine</p>
<p>wls.domain.machines=machine1</p>
<p>wls.domain.mode=prod</p>
<p>wls.domain.name=my_domain</p>
<p>wls.name=wlserver_10.3</p>
<p>wls.oracle.home=c:/oracle/middleware</p>
<p>wls.server.as.enableHostnameVerification=false</p>
<p>wls.server.as.listener.address=localhost</p>
<p>wls.server.as.machine=machine1</p>
<p>wls.server.as.name=as</p>
<p>wls.servers=as</p>
<p>wls.templates=</p>
<p>INFO Command completed.</p>
<p>BUILD SUCCESS</p></td>
</tr>
</tbody>
</table>
<h3 id="show_config_lineage"><br />
show_config_lineage</h3>
<p>show_config_lineage shows the properties used by ConfigNOW at runtime for a particular environment including the data linage of how the property was established and where the value has been inherited from. Any property references are fully resolved and any password properties will be displayed as masked ‘****’</p>
<h4 id="command-27"> Command</h4>
<p>ConfigNOW show_config_lineage &lt;env&gt; &lt;config&gt;</p>
<h4 id="parameters-27"> Parameters</h4>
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
<td>env</td>
<td>Yes</td>
<td>Environment to show configuration properties for</td>
</tr>
<tr class="even">
<td>config</td>
<td>Yes</td>
<td>Configuration file to use to show configuration properties</td>
</tr>
</tbody>
</table>
<h4 id="section-65" class="ListParagraph"></h4>
<h4 id="properties-used-27"> Properties used</h4>
<p>None</p>
<h4 id="examples-1"> Examples</h4>
<table>
<tbody>
<tr class="odd">
<td><p>os_prompt&gt; ConfigNOW show_config_lineage local simple_inherit</p>
<p>INFO Loading configuration from file: config\environments\local\simple_inherit.properties</p>
<p>INFO decrypting passwords in base file first: config/templates/wl_as_template_stripped.properties</p>
<p>INFO WLST support: False</p>
<p>INFO Running command from jython file: core\commands\show_config_linage.py</p>
<p>Data linage for this configuration is:</p>
<p>[base.wls.domain.machine.name]</p>
<p>Defined In : config\environments\local\simple_inherit.properties [Value=machine1] --&gt;</p>
<p>Inherited From : config/templates/wl_as_template_stripped.properties [Value=machine1]</p>
<p>[base.wls.domain.machine.nodemanager.address]</p>
<p>Defined In : config\environments\local\simple_inherit.properties [Value=${wl.host}] --&gt;</p>
<p>Inherited From : config/templates/wl_as_template_stripped.properties [Value=${wl.host}]</p>
<p>[base.wls.domain.machine.nodemanager.port]</p>
<p>Defined In : config\environments\local\simple_inherit.properties [Value=5002] --&gt;</p>
<p>Inherited From : config/templates/wl_as_template_stripped.properties [Value=5002]</p>
<p>[base.wls.domain.machine.nodemanager.type]</p>
<p>Defined In : config\environments\local\simple_inherit.properties [Value=Plain] --&gt;</p>
<p>Inherited From : config/templates/wl_as_template_stripped.properties [Value=Plain]</p>
<p>[=========================================]</p>
<p>[SOME TEXT REMOVED HERE TO SHORTEN EXAMPLE]</p>
<p>[=========================================]</p>
<p>INFO Command completed.</p>
<p>BUILD SUCCESS</p></td>
</tr>
</tbody>
</table>
<h3 id="shutdown_all_servers"><br />
shutdown_all_servers</h3>
<p>shutdown_all_servers stops all running servers in a domain, via contacting the admin server. This command will not perform correctly if the administration server for a domain is currently down.</p>
<h4 id="command-28"> Command</h4>
<p>ConfigNOW shutdown_all_servers &lt;env&gt; &lt;config&gt;</p>
<h4 id="parameters-28"> Parameters</h4>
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
<td>env</td>
<td>Yes</td>
<td>Environment to use to locate domain</td>
</tr>
<tr class="even">
<td>config</td>
<td>Yes</td>
<td>Configuration file to use to locate domain to stop all servers for</td>
</tr>
</tbody>
</table>
<h4 id="section-66" class="ListParagraph"></h4>
<h4 id="properties-used-28"> Properties used</h4>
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
<td>wls.servers</td>
<td>Yes</td>
<td>Comma-separated list of server IDs to shut down.</td>
</tr>
<tr class="even">
<td>wls.server.&lt;server&gt;.name</td>
<td>Yes</td>
<td>Actual name of server to shut down</td>
</tr>
<tr class="odd">
<td>wls.server.AdminServer.name</td>
<td>Yes</td>
<td>Name of administration server. Used to ensure admin server is shut down last.</td>
</tr>
</tbody>
</table>
<h4 id="section-67" class="ListParagraph"></h4>
<h4 id="example-configuration-11"> Example configuration</h4>
<p>wls.servers=AdminServer,soa_server1</p>
<p>wls.server.AdminServer.name=as</p>
<p>wls.server.soa_server1.name=soa_server1</p>
<h4 id="example-output-25"> Example output</h4>
<table>
<tbody>
<tr class="odd">
<td><p>os_prompt&gt; ./ConfigNOW.sh shutdown_all_servers local soa11g</p>
<p>found setenv.sh</p>
<p>Initializing WebLogic Scripting Tool (WLST) ...</p>
<p>Welcome to WebLogic Server Administration Scripting Shell</p>
<p>Type help() for help on available commands</p>
<p>INFO =========================================================================</p>
<p>INFO This version of ConfigNOW 4.1 is a Release Candidate and as such will</p>
<p>INFO expire on the 3rd of August 2012. At this time a subsequent Release</p>
<p>INFO Candidate or the final release will be available on our website at:</p>
<p>INFO http://www.integraltech.com.au</p>
<p>INFO =========================================================================</p>
<p>INFO Loading configuration from file: config/environments/local/soa11g.properties</p>
<p>INFO setenv file verified.</p>
<p>INFO WLST support: True</p>
<p>INFO Running command from jython file: custom/commands/shutdown_all_servers.py</p>
<p>INFO Establishing connection to Admin Server at URL [t3://localhost:7002], attempt #1</p>
<p>Connecting to t3://localhost:7002 with userid weblogic ...</p>
<p>Successfully connected to Admin Server 'soa_as' that belongs to domain 'soa_domain'.</p>
<p>Warning: An insecure protocol was used to connect to the</p>
<p>server. To ensure on-the-wire security, the SSL port or</p>
<p>Admin port should be used instead.</p>
<p>Location changed to domainRuntime tree. This is a read-only tree with DomainMBean as the root.</p>
<p>For more help, use help(domainRuntime)</p>
<p>INFO Sending shutdown command to server 'soa_server1'</p>
<p>Shutting down the server soa_server1 with force=true while connected to soa_as ...</p>
<p>..................................INFO ..not sending shutdown command to server 'bam_server1' due to state of 'SHUTDOWN'</p>
<p>INFO ..not sending shutdown command to server 'wsm_server1' due to state of 'SHUTDOWN'</p>
<p>INFO Sending shutdown command to admin server 'soa_as'</p>
<p>Shutting down the server soa_as with force=true while connected to soa_as ...</p>
<p>.Disconnected from weblogic server: soa_as</p>
<p>Disconnected from weblogic server:</p>
<p>INFO Command completed.</p>
<p>BUILD SUCCESS</p></td>
</tr>
</tbody>
</table>
<h3 id="start_composite">start_composite</h3>
<p>start_composite starts a previously stopped composite, allowing it to resume processing.</p>
<h4 id="command-29"> Command</h4>
<p>ConfigNOW start_composite &lt;env&gt; &lt;config&gt;</p>
<h4 id="parameters-29"> Parameters</h4>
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
<td>env</td>
<td>Yes</td>
<td>Environment to use to locate SOA Suite domain</td>
</tr>
<tr class="even">
<td>config</td>
<td>Yes</td>
<td>Configuration file to use to locate SOA Suite domain</td>
</tr>
</tbody>
</table>
<h4 id="section-68" class="ListParagraph"></h4>
<h4 id="properties-used-29"> Properties used</h4>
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
<td>soa.host</td>
<td>Yes</td>
<td>Hostname used to locate SOA Suite server</td>
</tr>
<tr class="even">
<td>wls.server.soa_server1.listener.port</td>
<td>Yes</td>
<td>Port SOA Suite server (named ‘soa_server1’ by default) is listening on</td>
</tr>
<tr class="odd">
<td>wls.admin.username</td>
<td>Yes</td>
<td>Administration user used to connect to domain</td>
</tr>
<tr class="even">
<td>wls.admin.password</td>
<td>Yes</td>
<td>Password for administration user</td>
</tr>
<tr class="odd">
<td>composite.name</td>
<td>Yes</td>
<td>Name of composite to start</td>
</tr>
<tr class="even">
<td>composite.revision</td>
<td>Yes</td>
<td>Revision of composite to start</td>
</tr>
</tbody>
</table>
<h4 id="section-69" class="ListParagraph"></h4>
<h4 id="example-configuration-12"> Example configuration</h4>
<p>soa.host=localhost</p>
<p>wls.server.soa_server1.listener.port=8001</p>
<p>wls.admin.username=weblogic</p>
<p>wls.admin.password={AES}AHphcSZJOITrczv/9889iw==dw25kxa86GAb9gRukVf2eg==</p>
<p>composite.name=HelloWorld</p>
<p>composite.revision=1.0</p>
<h4 id="example-output-26"> Example output</h4>
<table>
<tbody>
<tr class="odd">
<td><p>os_prompt&gt; ./ConfigNOW.sh start_composite local soa11g -Dcomposite.name=HelloWorld -Dcomposite.revision=1.0</p>
<p>found setenv.sh</p>
<p>Initializing WebLogic Scripting Tool (WLST) ...</p>
<p>Welcome to WebLogic Server Administration Scripting Shell</p>
<p>Type help() for help on available commands</p>
<p>INFO Loading configuration from file: config/environments/local/soa11g.properties</p>
<p>INFO decrypting passwords in base file first: config/templates/simple/soa11g_template.properties</p>
<p>INFO decrypting passwords in base file first: config/templates/soa11g_template.properties</p>
<p>INFO decrypting passwords in base file first: config/templates/soa11g_template.properties</p>
<p>INFO setenv file verified.</p>
<p>INFO WLST support: True</p>
<p>INFO Running command start_composite as ant target in build file: core/commands/ant/composite-mgmt.xml</p>
<p>start_composite:</p>
<p>[echo] oracle.home = /opt/wls1035_native/soa/bin/..</p>
<p>startComposite:</p>
<p>[input] skipping input as property host has already been set.</p>
<p>[input] skipping input as property port has already been set.</p>
<p>[input] skipping input as property user has already been set.</p>
<p>[secure-input] skipping secure-input as property password has already been set.</p>
<p>INFO skipping secure-input as property password has already been set.</p>
<p>[input] skipping input as property compositeName has already been set.</p>
<p>[input] skipping input as property revision has already been set.</p>
<p>[echo] oracle.home = /opt/wls1035_native/soa/bin/..</p>
<p>compositeMgrTask:</p>
<p>[java] Connecting to: service:jmx:t3://localhost:8001/jndi/weblogic.management.mbeanservers.runtime</p>
<p>[java] connection initiated</p>
<p>[java] Composite (default/HelloWorld!1.0) is successfully started.</p>
<p>INFO Command completed.</p>
<p>BUILD SUCCESS</p></td>
</tr>
</tbody>
</table>
<h3 id="section-70" class="ListParagraph"></h3>
<h3 id="start_wls_admin">start_wls_admin</h3>
<p>start_wls_admin starts the administration server for a WebLogic Server domain, using the domain’s startWebLogic.sh or startWebLogic.cmd start script. Output from the server starting is displayed to screen, but the terminal used to run the command can be safely closed without interrupting the administration server.</p>
<h4 id="command-30"> Command</h4>
<p>ConfigNOW start_wls_admin &lt;env&gt; &lt;config&gt;</p>
<h4 id="parameters-30"> Parameters</h4>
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
<td>Environment to use to start WebLogic admin server</td>
</tr>
<tr class="even">
<td>Config</td>
<td>Yes</td>
<td>Configuration file to use to locate WebLogic admin server to start</td>
</tr>
</tbody>
</table>
<h4 id="section-71" class="ListParagraph"></h4>
<h4 id="properties-used-30"> Properties used</h4>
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
<td>wls.admin.listener.address</td>
<td>Yes</td>
<td>Host name administration server is configured to listen on</td>
</tr>
<tr class="even">
<td>wls.admin.listener.port</td>
<td>Yes</td>
<td>Port administration server is configured to bind to for receiving network requests</td>
</tr>
<tr class="odd">
<td>wls.admin.name</td>
<td>Yes</td>
<td>Name of administration server</td>
</tr>
<tr class="even">
<td>wls.domain.dir</td>
<td>Yes</td>
<td>Parent directory domain is installed under</td>
</tr>
<tr class="odd">
<td>wls.domain.name</td>
<td>Yes</td>
<td>Name of domain</td>
</tr>
<tr class="even">
<td>wls.admin.startup.timeout</td>
<td>Yes</td>
<td>Number of minutes ConfigNOW will wait for administration server to boot successfully</td>
</tr>
</tbody>
</table>
<h4 id="section-72" class="ListParagraph"></h4>
<h4 id="examples-2"> Examples</h4>
<table>
<tbody>
<tr class="odd">
<td><p>os_prompt&gt; ./ConfigNOW.sh start_wls_admin local wls1035</p>
<p>found setenv.sh</p>
<p>Initializing WebLogic Scripting Tool (WLST) ...</p>
<p>Welcome to WebLogic Server Administration Scripting Shell</p>
<p>Type help() for help on available commands</p>
<p>INFO Loading configuration from file: config/environments/local/wls1035.properties</p>
<p>INFO setenv file verified.</p>
<p>INFO WLST support: True</p>
<p>INFO Running command start_wls_admin as ant target in build file: core/commands/ant/weblogic-common.xml</p>
<p>validate.admin.config:</p>
<p>[echo] WebLogic Domain Name: simple_domain</p>
<p>[echo] WebLogic Domain Directory: /opt/wls1035/domains</p>
<p>[echo] WebLogic Admin Server Name: as</p>
<p>[echo] WebLogic Admin Listener Address: localhost</p>
<p>[echo] WebLogic Admin Listener Port: 7001</p>
<p>start_wls_admin:</p>
<p>start-server:</p>
<p>[echo] Starting server as</p>
<p>[echo] Waiting for server to start... Will wait 20 minutes</p>
<p>[exec] .</p>
<p>[exec] .</p>
<p>[exec] JAVA Memory arguments: -Xms256m -Xmx512m -XX:MaxPermSize=128m</p>
<p>[exec] .</p>
<p>[exec] WLS Start Mode=Production</p>
<p>[exec] .</p>
<p>[exec] CLASSPATH=/opt/wls1034/patch_wls1034/profiles/default/sys_manifest_classpath/weblogic_patch.jar:/opt/jdk1.6.0_25/lib/tools.jar:/opt/wls1034/wlserver_10.3/server/lib/weblogic_sp.jar:/opt/wls1034/wlserver_10.3/server/lib/weblogic.jar:/opt/wls1034/modules/features/weblogic.server.modules_10.3.4.0.jar:/opt/wls1034/wlserver_10.3/server/lib/webservices.jar:/opt/wls1034/modules/org.apache.ant_1.7.1/lib/ant-all.jar:/opt/wls1034/modules/net.sf.antcontrib_1.1.0.0_1-0b2/lib/ant-contrib.jar:/opt/wls1034/wlserver_10.3/common/derby/lib/derbyclient.jar:/opt/wls1034/wlserver_10.3/server/lib/xqrl.jar:/opt/wls1034/patch_wls1034/profiles/default/sys_manifest_classpath/weblogic_patch.jar:/opt/jdk1.6.0_25/lib/tools.jar:/opt/wls1034/wlserver_10.3/server/lib/weblogic_sp.jar:/opt/wls1034/wlserver_10.3/server/lib/weblogic.jar:/opt/wls1034/modules/features/weblogic.server.modules_10.3.4.0.jar:/opt/wls1034/wlserver_10.3/server/lib/webservices.jar:/opt/wls1034/modules/org.apache.ant_1.7.1/lib/ant-all.jar:/opt/wls1034/modules/net.sf.antcontrib_1.1.0.0_1-0b2/lib/ant-contrib.jar:/opt/wls1034/wlserver_10.3/server/lib/weblogic.jar</p>
<p>[exec] .</p>
<p>[exec] PATH=/opt/wls1034/wlserver_10.3/server/bin:/opt/wls1034/modules/org.apache.ant_1.7.1/bin:/opt/jdk1.6.0_25/jre/bin:/opt/jdk1.6.0_25/bin:/opt/wls1034/wlserver_10.3/server/bin:/opt/wls1034/modules/org.apache.ant_1.7.1/bin:/opt/jdk1.6.0_25/jre/bin:/opt/jdk1.6.0_25/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/games:/opt/jdk1.6.0_25/bin</p>
<p>[exec] .</p>
<p>[exec] ***************************************************</p>
<p>[exec] * To start WebLogic Server, use a username and *</p>
<p>[exec] * password assigned to an admin-level user. For *</p>
<p>[exec] * server administration, use the WebLogic Server *</p>
<p>[exec] * console at http://hostname:port/console *</p>
<p>[exec] ***************************************************</p>
<p>[exec] starting weblogic with Java version:</p>
<p>[exec] java version &quot;1.6.0_25&quot;</p>
<p>[exec] Java(TM) SE Runtime Environment (build 1.6.0_25-b06)</p>
<p>[exec] Java HotSpot(TM) Server VM (build 20.0-b11, mixed mode)</p>
<p>[exec] Starting WLS with line:</p>
<p>[exec] /opt/jdk1.6.0_25/bin/java -server -Xms256m -Xmx512m -XX:MaxPermSize=128m -Dweblogic.Name=as -Djava.security.policy=/opt/wls1034/wlserver_10.3/server/lib/weblogic.policy -Dweblogic.ProductionModeEnabled=true -Xverify:none -da -Dplatform.home=/opt/wls1034/wlserver_10.3 -Dwls.home=/opt/wls1034/wlserver_10.3/server -Dweblogic.home=/opt/wls1034/wlserver_10.3/server -Dweblogic.management.discover=true -Dwlw.iterativeDev=false -Dwlw.testConsole=false -Dwlw.logErrorsToConsole=false -Dweblogic.ext.dirs=/opt/wls1034/patch_wls1034/profiles/default/sysext_manifest_classpath weblogic.Server</p>
<p>[exec] &lt;20/07/2011 2:33:13 PM EST&gt; &lt;Info&gt; &lt;Security&gt; &lt;BEA-090905&gt; &lt;Disabling CryptoJ JCE Provider self-integrity check for better startup performance. To enable this check, specify -Dweblogic.security.allowCryptoJDefaultJCEVerification=true&gt;</p>
<p>[exec] &lt;20/07/2011 2:33:13 PM EST&gt; &lt;Info&gt; &lt;Security&gt; &lt;BEA-090906&gt; &lt;Changing the default Random Number Generator in RSA CryptoJ from ECDRBG to FIPS186PRNG. To disable this change, specify -Dweblogic.security.allowCryptoJDefaultPRNG=true&gt;</p>
<p>[exec] &lt;20/07/2011 2:33:13 PM EST&gt; &lt;Info&gt; &lt;WebLogicServer&gt; &lt;BEA-000377&gt; &lt;Starting WebLogic Server with Java HotSpot(TM) Server VM Version 20.0-b11 from Sun Microsystems Inc.&gt;</p>
<p>[exec] &lt;20/07/2011 2:33:14 PM EST&gt; &lt;Info&gt; &lt;Management&gt; &lt;BEA-141107&gt; &lt;Version: WebLogic Server 10.3.4.0 Fri Dec 17 20:47:33 PST 2010 1384255 &gt;</p>
<p>[exec] &lt;20/07/2011 2:33:16 PM EST&gt; &lt;Notice&gt; &lt;WebLogicServer&gt; &lt;BEA-000365&gt; &lt;Server state changed to STARTING&gt;</p>
<p>[exec] &lt;20/07/2011 2:33:16 PM EST&gt; &lt;Info&gt; &lt;WorkManager&gt; &lt;BEA-002900&gt; &lt;Initializing self-tuning thread pool&gt;</p>
<p>[exec] &lt;20/07/2011 2:33:16 PM EST&gt; &lt;Notice&gt; &lt;Log Management&gt; &lt;BEA-170019&gt; &lt;The server log file /opt/wls1035/domains/simple_domain/servers/as/logs/as.log is opened. All server side log events will be written to this file.&gt;</p>
<p>[exec] &lt;20/07/2011 2:33:20 PM EST&gt; &lt;Notice&gt; &lt;Security&gt; &lt;BEA-090082&gt; &lt;Security initializing using security realm myrealm.&gt;</p>
<p>[exec] &lt;20/07/2011 2:33:20 PM EST&gt; &lt;Notice&gt; &lt;Security&gt; &lt;BEA-090083&gt; &lt;Storing boot identity in the file: /opt/wls1035/domains/simple_domain/servers/as/security/boot.properties&gt;</p>
<p>[exec] &lt;20/07/2011 2:33:23 PM EST&gt; &lt;Notice&gt; &lt;WebLogicServer&gt; &lt;BEA-000365&gt; &lt;Server state changed to STANDBY&gt;</p>
<p>[exec] &lt;20/07/2011 2:33:23 PM EST&gt; &lt;Notice&gt; &lt;WebLogicServer&gt; &lt;BEA-000365&gt; &lt;Server state changed to STARTING&gt;</p>
<p>[exec] 20/07/2011 2:33:29 PM com.sun.faces.config.ConfigureListener contextInitialized</p>
<p>[exec] INFO: Initializing Sun's JavaServer Faces implementation (1.2_03-b04-FCS) for context '/console'</p>
<p>[exec] 20/07/2011 2:33:29 PM com.sun.faces.config.ConfigureListener contextInitialized</p>
<p>[exec] INFO: Completed initializing Sun's JavaServer Faces implementation (1.2_03-b04-FCS) for context '/console'</p>
<p>[exec] &lt;20/07/2011 2:33:30 PM EST&gt; &lt;Notice&gt; &lt;Log Management&gt; &lt;BEA-170027&gt; &lt;The Server has established connection with the Domain level Diagnostic Service successfully.&gt;</p>
<p>[exec] &lt;20/07/2011 2:33:31 PM EST&gt; &lt;Notice&gt; &lt;WebLogicServer&gt; &lt;BEA-000365&gt; &lt;Server state changed to ADMIN&gt;</p>
<p>[exec] &lt;20/07/2011 2:33:31 PM EST&gt; &lt;Notice&gt; &lt;WebLogicServer&gt; &lt;BEA-000365&gt; &lt;Server state changed to RESUMING&gt;</p>
<p>[exec] &lt;20/07/2011 2:33:31 PM EST&gt; &lt;Notice&gt; &lt;Server&gt; &lt;BEA-002613&gt; &lt;Channel &quot;Default&quot; is now listening on 127.0.0.1:7001 for protocols iiop, t3, ldap, snmp, http.&gt;</p>
<p>[exec] &lt;20/07/2011 2:33:31 PM EST&gt; &lt;Notice&gt; &lt;WebLogicServer&gt; &lt;BEA-000329&gt; &lt;Started WebLogic Admin Server &quot;as&quot; for domain &quot;simple_domain&quot; running in Production Mode&gt;</p>
<p>[echo] Server started listening at port [7001] or [7001].</p>
<p>INFO Command completed.</p>
<p>BUILD SUCCESS</p></td>
</tr>
</tbody>
</table>
<h3 id="section-73" class="ListParagraph"></h3>
<h3 id="start_composite-1">start_composite</h3>
<p>start_composite stops a running composite, keeping it deployed but not actively processing requests</p>
<h4 id="command-31"> Command</h4>
<p>ConfigNOW start_composite &lt;env&gt; &lt;config&gt;</p>
<h4 id="parameters-31"> Parameters</h4>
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
<td>env</td>
<td>Yes</td>
<td>Environment to use to locate SOA Suite domain</td>
</tr>
<tr class="even">
<td>config</td>
<td>Yes</td>
<td>Configuration file to use to locate SOA Suite domain</td>
</tr>
</tbody>
</table>
<h4 id="section-74" class="ListParagraph"></h4>
<h4 id="properties-used-31"> Properties used</h4>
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
<td>soa.host</td>
<td>Yes</td>
<td>Hostname used to locate SOA Suite server</td>
</tr>
<tr class="even">
<td>wls.server.soa_server1.listener.port</td>
<td>Yes</td>
<td>Port SOA Suite server (named ‘soa_server1’ by default) is listening on</td>
</tr>
<tr class="odd">
<td>wls.admin.username</td>
<td>Yes</td>
<td>Administration user used to connect to domain</td>
</tr>
<tr class="even">
<td>wls.admin.password</td>
<td>Yes</td>
<td>Password for administration user</td>
</tr>
<tr class="odd">
<td>composite.name</td>
<td>Yes</td>
<td>Name of composite to stop</td>
</tr>
<tr class="even">
<td>composite.revision</td>
<td>Yes</td>
<td>Revision of composite to stop</td>
</tr>
</tbody>
</table>
<h4 id="section-75" class="ListParagraph"></h4>
<h4 id="example-configuration-13"> Example configuration</h4>
<p>soa.host=localhost</p>
<p>wls.server.soa_server1.listener.port=8001</p>
<p>wls.admin.username=weblogic</p>
<p>wls.admin.password={AES}AHphcSZJOITrczv/9889iw==dw25kxa86GAb9gRukVf2eg==</p>
<p>composite.name=HelloWorld</p>
<p>composite.revision=1.0</p>
<h4 id="example-output-27"> Example output</h4>
<table>
<tbody>
<tr class="odd">
<td><p>os_prompt&gt; ./ConfigNOW.sh start_composite local soa11g -Dcomposite.name=HelloWorld -Dcomposite.revision=1.0</p>
<p>found setenv.sh</p>
<p>Initializing WebLogic Scripting Tool (WLST) ...</p>
<p>Welcome to WebLogic Server Administration Scripting Shell</p>
<p>Type help() for help on available commands</p>
<p>INFO =========================================================================</p>
<p>INFO This version of ConfigNOW 4.1 is a Release Candidate and as such will</p>
<p>INFO expire on the 3rd of August 2012. At this time a subsequent Release</p>
<p>INFO Candidate or the final release will be available on our website at:</p>
<p>INFO http://www.integraltech.com.au</p>
<p>INFO =========================================================================</p>
<p>INFO Loading configuration from file: config/environments/local/soa11g.properties</p>
<p>INFO setenv file verified.</p>
<p>INFO WLST support: True</p>
<p>INFO Running command start_composite as ant target in build file: core/commands/ant/composite-mgmt.xml</p>
<p>start_composite:</p>
<p>[echo] oracle.home = /opt/wls1035/soa/bin/..</p>
<p>startComposite:</p>
<p>[input] skipping input as property host has already been set.</p>
<p>[input] skipping input as property port has already been set.</p>
<p>[input] skipping input as property user has already been set.</p>
<p>[secure-input] skipping secure-input as property password has already been set.</p>
<p>INFO skipping secure-input as property password has already been set.</p>
<p>[input] skipping input as property compositeName has already been set.</p>
<p>[input] skipping input as property revision has already been set.</p>
<p>[echo] oracle.home = /opt/wls1035/soa/bin/..</p>
<p>compositeMgrTask:</p>
<p>[java] Connecting to: service:jmx:t3://localhost:8051/jndi/weblogic.management.mbeanservers.runtime</p>
<p>[java] connection initiated</p>
<p>[java] Composite (default/HelloWorld!1.0) is successfully started.</p>
<p>INFO Command completed.</p>
<p>BUILD SUCCESS</p></td>
</tr>
</tbody>
</table>
<h3 id="section-76" class="ListParagraph"></h3>
<h3 id="stop_wls_admin">stop_wls_admin</h3>
<p>stop_wls_admin stops the administration server for a domain if it is running currently.</p>
<h4 id="command-32"> Command</h4>
<p>ConfigNOW stop_wls_admin &lt;env&gt; &lt;config&gt;</p>
<h4 id="parameters-32"> Parameters</h4>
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
<td>env</td>
<td>Yes</td>
<td>Environment to show configuration properties for</td>
</tr>
<tr class="even">
<td>config</td>
<td>Yes</td>
<td>Configuration file to use to show configuration properties</td>
</tr>
</tbody>
</table>
<h4 id="section-77" class="ListParagraph"></h4>
<h4 id="properties-used-32"> Properties used</h4>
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
<td>wls.admin.listener.address</td>
<td>Yes</td>
<td>Host name administration server is configured to listen on</td>
</tr>
<tr class="even">
<td>wls.admin.listener.port</td>
<td>Yes</td>
<td>Port administration server is configured to bind to for receiving network requests</td>
</tr>
<tr class="odd">
<td>wls.admin.name</td>
<td>Yes</td>
<td>Name of administration server</td>
</tr>
<tr class="even">
<td>wls.domain.dir</td>
<td>Yes</td>
<td>Parent directory domain is installed under</td>
</tr>
<tr class="odd">
<td>wls.domain.name</td>
<td>Yes</td>
<td>Name of domain</td>
</tr>
</tbody>
</table>
<h4 id="section-78" class="ListParagraph"></h4>
<h4 id="example-output-28"> Example output</h4>
<table>
<tbody>
<tr class="odd">
<td><p>os_prompt&gt; ./ConfigNOW.sh stop_wls_admin local wls1035</p>
<p>found setenv.sh</p>
<p>Initializing WebLogic Scripting Tool (WLST) ...</p>
<p>Welcome to WebLogic Server Administration Scripting Shell</p>
<p>Type help() for help on available commands</p>
<p>INFO Loading configuration from file: config/environments/local/wls1035.properties</p>
<p>INFO setenv file verified.</p>
<p>INFO WLST support: True</p>
<p>INFO Running command stop_wls_admin as ant target in build file: core/commands/ant/weblogic-common.xml</p>
<p>validate.admin.config:</p>
<p>[echo] WebLogic Domain Name: simple_domain</p>
<p>[echo] WebLogic Domain Directory: /opt/wls1035/domains</p>
<p>[echo] WebLogic Admin Server Name: as</p>
<p>[echo] WebLogic Admin Listener Address: localhost</p>
<p>[echo] WebLogic Admin Listener Port: 7001</p>
<p>stop_wls_admin:</p>
<p>stop-server:</p>
<p>[echo] Stopping server as</p>
<p>[echo] Waiting for admin server to stop.. Will wait 2 minutes</p>
<p>[exec] Stopping Weblogic Server...</p>
<p>[exec] Initializing WebLogic Scripting Tool (WLST) ...</p>
<p>[exec] Welcome to WebLogic Server Administration Scripting Shell</p>
<p>[exec] Type help() for help on available commands</p>
<p>[exec] Connecting to t3://localhost:7001 with userid weblogic ...</p>
<p>[exec] Successfully connected to Admin Server 'as' that belongs to domain 'simple_domain'.</p>
<p>[exec] Warning: An insecure protocol was used to connect to the</p>
<p>[exec] server. To ensure on-the-wire security, the SSL port or</p>
<p>[exec] Admin port should be used instead.</p>
<p>[exec] Shutting down the server as with force=false while connected to as ...</p>
<p>[echo] WebLogic admin server has been stopped.</p>
<p>INFO Command completed.</p>
<p>BUILD SUCCESS</p></td>
</tr>
</tbody>
</table>
<h3 id="section-79" class="ListParagraph"></h3>
<h3 id="undeploy_composite">undeploy_composite</h3>
<p>undeploy_composite undeploys an SCA composite from a SOA Suite domain.</p>
<h4 id="command-33"> Command</h4>
<p>ConfigNOW undeploy_composite &lt;env&gt; &lt;config&gt;</p>
<h4 id="parameters-33"> Parameters</h4>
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
<td>env</td>
<td>Yes</td>
<td>Environment to use to locate SOA Suite domain</td>
</tr>
<tr class="even">
<td>config</td>
<td>Yes</td>
<td>Configuration file to use to locate SOA Suite domain</td>
</tr>
</tbody>
</table>
<h4 id="section-80" class="ListParagraph"></h4>
<h4 id="properties-used-33"> Properties used</h4>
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
<td>soa.host</td>
<td>Yes</td>
<td>Hostname used to locate SOA Suite server</td>
</tr>
<tr class="even">
<td>wls.server.soa_server1.listener.port</td>
<td>Yes</td>
<td>Port SOA Suite server (named ‘soa_server1’ by default) is listening on</td>
</tr>
<tr class="odd">
<td>wls.admin.username</td>
<td>Yes</td>
<td>Administration user used to connect to domain</td>
</tr>
<tr class="even">
<td>wls.admin.password</td>
<td>Yes</td>
<td>Password for administration user</td>
</tr>
<tr class="odd">
<td>composite.name</td>
<td>Yes</td>
<td>Name of composite to undeploy</td>
</tr>
<tr class="even">
<td>composite.revision</td>
<td>Yes</td>
<td>Specific revision of composite to undeploy</td>
</tr>
</tbody>
</table>
<h4 id="section-81" class="ListParagraph"></h4>
<h4 id="example-configuration-14"> Example configuration</h4>
<p>soa.host=localhost</p>
<p>wls.server.soa_server1.listener.port=8001</p>
<p>wls.admin.username=weblogic</p>
<p>wls.admin.password={AES}AHphcSZJOITrczv/9889iw==dw25kxa86GAb9gRukVf2eg==</p>
<p>composite.name=HelloWorld</p>
<p>composite.revision=2.0</p>
<h4 id="example-output-29"> Example output</h4>
<table>
<tbody>
<tr class="odd">
<td><p>os_prompt&gt; ./ConfigNOW.sh undeploy_composite local composites_example -Dcomposite.name=HelloWorld -Dcomposite.revision=2.0</p>
<p>found setenv.sh</p>
<p>Initializing WebLogic Scripting Tool (WLST) ...</p>
<p>Welcome to WebLogic Server Administration Scripting Shell</p>
<p>Type help() for help on available commands</p>
<p>INFO Loading configuration from file: config/environments/local/composites_example.properties</p>
<p>INFO decrypting passwords in base file first: config/environments/local/soa11g.properties</p>
<p>INFO decrypting passwords in base file first: config/templates/simple/soa11g_template.properties</p>
<p>INFO decrypting passwords in base file first: config/templates/soa11g_template.properties</p>
<p>INFO decrypting passwords in base file first: config/templates/soa11g_template.properties</p>
<p>INFO decrypting passwords in base file first: config/templates/simple/soa11g_template.properties</p>
<p>INFO decrypting passwords in base file first: config/templates/soa11g_template.properties</p>
<p>INFO decrypting passwords in base file first: config/templates/soa11g_template.properties</p>
<p>INFO setenv file verified.</p>
<p>INFO WLST support: True</p>
<p>INFO Running command undeploy_composite as ant target in build file: core/commands/ant/composite-mgmt.xml</p>
<p>undeploy_composite:</p>
<p>[echo] oracle.home = /opt/wls1035_native/soa/bin/..</p>
<p>undeploy:</p>
<p>[input] skipping input as property serverURL has already been set.</p>
<p>[input] skipping input as property compositeName has already been set.</p>
<p>[input] skipping input as property revision has already been set.</p>
<p>setting user/password..., user=weblogic</p>
<p>compositeDN =default/HelloWorld!2.0</p>
<p>INFO: Creating HTTP connection to host:localhost, port:8001</p>
<p>INFO: Received HTTP response from the server, response code=200</p>
<p>----&gt;Undeploy composite success.</p>
<p>INFO Command completed.</p>
<p>BUILD SUCCESS</p></td>
</tr>
</tbody>
</table>
</body>
</html>
