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
<li><a href="#section"></a></li>
<li><a href="#soa-suite-functionality">SOA Suite Functionality</a></li>
<li><a href="#installing-the-soa-suite-using-confignow">Installing the SOA Suite Using ConfigNOW</a><ul>
<li><a href="#step-1---install-weblogic-server">Step 1 - Install WebLogic Server</a></li>
<li><a href="#step-2-run-the-repository-creation-utility">Step 2 – Run the Repository Creation Utility</a></li>
<li><a href="#step-3---install-soa-suite-11g-release-1">Step 3 - Install SOA Suite (11g Release 1)</a></li>
<li><a href="#step-4-create-the-domain">Step 4 – Create the Domain</a></li>
</ul></li>
<li><a href="#soa-suite-composite-deployment">SOA Suite Composite Deployment</a><ul>
<li><a href="#deploy-a-composite">Deploy a Composite:</a></li>
<li><a href="#deploy-a-composite-with-a-configuration-plan">Deploy a Composite with a Configuration Plan:</a></li>
<li><a href="#section-1"></a></li>
<li><a href="#undeploy-a-composite">Undeploy a Composite:</a></li>
<li><a href="#list-the-deployed-composites">List the Deployed Composites:</a></li>
</ul></li>
<li><a href="#soa-composite-lifecycle-commands">SOA Composite Lifecycle Commands</a><ul>
<li><a href="#start-a-composite">Start a Composite:</a></li>
<li><a href="#stop-a-composite">Stop a Composite:</a></li>
<li><a href="#to-activate-a-composite">To Activate a Composite:</a></li>
<li><a href="#to-retire-a-composite">To Retire a Composite:</a></li>
<li><a href="#section-2"></a></li>
<li><a href="#set-a-default-revision-for-a-composite">Set a Default Revision for a Composite:</a></li>
</ul></li>
</ul>
</div>
<h3 id="section"></h3>
<p><span id="_Toc315960551" class="anchor"></span></p>
<h1 id="soa-suite-functionality">SOA Suite Functionality</h1>
<p>The ConfigNOW solution has specific extensions to support the installation and configuration of Oracle SOA Suite 11g instances, the details of which are below.</p>
<h1 id="installing-the-soa-suite-using-confignow">Installing the SOA Suite Using ConfigNOW</h1>
<p>The installation and configuration of the Oracle SOA Suite in ConfigNOW is defined as a multi-step process. While it is possible to define the entire process to run as a single ConfigNOW command, we have historically found that due to the complexity of the SOA Suite environment it makes more sense to run the installation as a set of discrete steps.</p>
<p>Note that if you have already installed the SOA Suite, then steps 1 to 4 can be skipped and you can move straight to the process of configuring the domain.</p>
<h2 id="step-1---install-weblogic-server">Step 1 - Install WebLogic Server</h2>
<p>The first step in the process is to install the core WebLogic Server. To do this you run the install_weblogic command in ConfigNOW. This step is only required if you do not already have the WebLogic Instance installed.</p>
<table>
<tbody>
<tr class="odd">
<td>confignow install.weblogic local soa11g<br />
-Dwls.install.file=C:\installers\wls1034_generic.jar</td>
</tr>
</tbody>
</table>
<p>For more details on installing WebLogic using ConfigNOW please refer to the <em>ConfigNOW User Guide.</em></p>
<h2 id="step-2-run-the-repository-creation-utility">Step 2 – Run the Repository Creation Utility</h2>
<p>The repository creation utility is used to set up the necessary database tables to support the SOA Suite.</p>
<p>This step is required to be run before installing the SOA Suite, but can also be run again at a later stage if you wish to re-create the SOA Suite database repositories.</p>
<table>
<tbody>
<tr class="odd">
<td><p>confignow run_rcu local soa11g</p>
<p>-Drcu.home=C:\temp\ofm_rcu_win_11.1.1.3.0_disk1_1of1\rcuHome</p></td>
</tr>
</tbody>
</table>
<p>For more details on running RCU using ConfigNOW see the <em>ConfigNOW User Guide.</em></p>
<h2 id="step-3---install-soa-suite-11g-release-1">Step 3 - Install SOA Suite (11g Release 1)</h2>
<p>Depending on the version of the SOA Suite that you are using, the ConfigNOW commands to run are slightly different.</p>
<p>To install SOA Suite 11gR1 patch set 4:</p>
<table>
<tbody>
<tr class="odd">
<td>confignow install_soa_suite local soa11g<br />
-Dsoa.suite.install.part1.zip=C:/temp/ofm_soa_generic_11.1.1.5.0_disk1_1of2.zip<br />
-Dsoa.suite.install.part2.zip=C:/temp/ofm_soa_generic_11.1.1.5.0_disk1_2of2.zip</td>
</tr>
</tbody>
</table>
<p>To install SOA Suite 11gR1 patch set 3:</p>
<table>
<tbody>
<tr class="odd">
<td>confignow install_soa_suite local soa11g<br />
-Dsoa.suite.install.part1.zip=C:/temp/ofm_soa_generic_11.1.1.4.0_disk1_1of2.zip<br />
-Dsoa.suite.install.part2.zip=C:/temp/ofm_soa_generic_11.1.1.4.0_disk1_2of2.zip</td>
</tr>
</tbody>
</table>
<p>To install SOA Suite 11g patch set 2 follow the two step process which involves first installing patch set 1</p>
<table>
<tbody>
<tr class="odd">
<td><p>confignow install_soa_suite local soa11g<br />
-Dsoa.suite.install.dir=C:/temp/ofm_soa_generic_11.1.1.2.0_disk1_1of1/Disk1</p>
<p>confignow install_soa_suite local soa11g<br />
-Dsoa.suite.install.dir=C:/temp/ofm_soa_generic_11.1.1.3.0_disk1_1of1/Disk1</p></td>
</tr>
</tbody>
</table>
<p>To install SOA Suite 11g patch set 1:</p>
<table>
<tbody>
<tr class="odd">
<td>confignow install_soa_suite local soa11g<br />
-Dsoa.suite.install.dir=C:/temp/ofm_soa_generic_11.1.1.2.0_disk1_1of1/Disk1</td>
</tr>
</tbody>
</table>
<p>For more details on installing SOA Suite using ConfigNOW see the <em>ConfigNOW Command Reference</em>.</p>
<h2 id="step-4-create-the-domain">Step 4 – Create the Domain</h2>
<p>The final step in the process is to create the SOA Suite domain. If you have previously installed the SOA Suite either via steps 1 to 4 of this process or separately, then you can run this command at any time to recreate the actual SOA Suite domain.</p>
<table>
<tbody>
<tr class="odd">
<td>confignow create_domain local soa11g</td>
</tr>
</tbody>
</table>
<h1 id="soa-suite-composite-deployment">SOA Suite Composite Deployment</h1>
<p>As well as the creation of the domain, ConfigNOW also includes functionality to enable the deployment of SOA composite applications. In order for SOA Suite composite deployments to work you must have the following properties defined in your ConfigNOW environment configuration file. The properties required for a SOA Suite domain as contained in the ConfigNOW template file soa11g_template.properties can be overwritten as required in your own properties files.</p>
<ul>
<li><p>soa.home – The absolute path to your SOA Suite home directory, eg. c:/oracle/middleware/Oracle_SOA1</p></li>
</ul>
<p>The following properties are optional, but make the composite management commands easier to use:</p>
<ul>
<li><p>A property for each composite archive, eg. my.composite.rev1.sar=c:/work/my_composite_rev1.0.jar</p></li>
<li><p>A property for each configuration plan, eg. my.composite.rev1.cp=c:/work/my_composite_cfgplan.xml</p></li>
</ul>
<h2 id="deploy-a-composite">Deploy a Composite:</h2>
<table>
<tbody>
<tr class="odd">
<td><p>confignow deploy_composite &lt;env&gt; &lt;config&gt;</p>
<blockquote>
<p>-D&quot;composite.location=&lt;loc&gt;&quot;</p>
<p>–D&quot;composite.overwrite=&lt;true|<strong>false</strong>&gt;&quot;</p>
<p>–D&quot;composite.default=&lt;<strong>true</strong>|false&gt;&quot;</p>
</blockquote></td>
</tr>
</tbody>
</table>
<table>
<thead>
<tr class="header">
<th>Param</th>
<th>Required</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>Env</td>
<td>Yes</td>
<td>The name of the environment being configured, eg. dev</td>
</tr>
<tr class="even">
<td>Config</td>
<td>Yes</td>
<td>The name of the properties file used to configure the environment, eg. my_soa.properties</td>
</tr>
<tr class="odd">
<td>composite.location</td>
<td>Yes</td>
<td>The absolute path of the composite archive, eg. c:/work/my_composite_rev1.0.jar, this can also be a ZIP file containing multiple composites, eg. c:/work/some_composites.zip</td>
</tr>
<tr class="even">
<td>composite.overwrite</td>
<td>No</td>
<td>Overwrite if the revision already exists. Defaults to false</td>
</tr>
<tr class="odd">
<td>composite default</td>
<td>No</td>
<td>Set this revision as the default. Defaults to true</td>
</tr>
<tr class="even">
<td></td>
<td></td>
<td></td>
</tr>
</tbody>
</table>
<p>Examples:</p>
<table>
<tbody>
<tr class="odd">
<td><p>os_prompt&gt; confignow deploy_composite dev my_soa.properties</p>
<blockquote>
<p>–D&quot;composite.location=${my.composite.rev1.sar}&quot;</p>
</blockquote>
<p>os_prompt&gt; confignow deploy_composite dev my_soa.properties</p>
<p>–D&quot;composite.location=${my.composite.rev1.sar}&quot;</p>
<p>-D&quot;composite.overwrite=true&quot;</p>
<p>os_prompt&gt; confignow deploy_composite dev my_soa.properties</p>
<blockquote>
<p>–D&quot;composite.location=c:/work/some_composites.zip&quot;</p>
</blockquote></td>
</tr>
</tbody>
</table>
<h2 id="deploy-a-composite-with-a-configuration-plan">Deploy a Composite with a Configuration Plan:</h2>
<table>
<tbody>
<tr class="odd">
<td><blockquote>
<p>confignow deploy_composite_with_cp &lt;env&gt; &lt;config&gt;</p>
<p>-D&quot;composite.location=&lt;loc&gt;&quot;</p>
<p>-D&quot;composite.cp=&lt;loc&gt;&quot;</p>
<p>–D&quot;composite.overwrite=&lt;true/false&gt;&quot;</p>
<p>–D&quot;composite.default=&lt;true/false&gt;&quot;</p>
</blockquote></td>
</tr>
</tbody>
</table>
<table>
<thead>
<tr class="header">
<th>Param</th>
<th>Required</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>Env</td>
<td>Yes</td>
<td>The name of the environment being configured, eg. dev</td>
</tr>
<tr class="even">
<td>Config</td>
<td>Yes</td>
<td>The name of the properties file used to configure the environment, eg. my_soa.properties</td>
</tr>
<tr class="odd">
<td>composite.location</td>
<td>Yes</td>
<td>The absolute path of the composite archive, eg. c:/work/my_composite_rev1.0.jar</td>
</tr>
<tr class="even">
<td>Composite.cp</td>
<td>Yes</td>
<td>The absolute path of the configuration plan, eg c:/work/my_composite_cfgplan.xml</td>
</tr>
<tr class="odd">
<td>composite.overwrite</td>
<td>No</td>
<td>Overwrite if the revision already exists. Defaults to false</td>
</tr>
<tr class="even">
<td>composite default</td>
<td>No</td>
<td>Set this revision as the default. Defaults to true</td>
</tr>
</tbody>
</table>
<p>Examples:</p>
<table>
<tbody>
<tr class="odd">
<td><p>os_prompt&gt; confignow deploy_composite.with.cp dev my_soa.properties</p>
<blockquote>
<p>–D&quot;composite.location=${my.composite.rev1.sar}&quot;</p>
<p>–D&quot;composite.cp=${my.composite.rev1.cp}&quot;</p>
</blockquote>
<p>os_prompt&gt; confignow deploy_composite.with.cp dev my_soa.properties</p>
<blockquote>
<p>–D&quot;composite.location=${my.composite.rev1.sar}&quot;</p>
<p>–D&quot;composite.cp=${my.composite.rev1.cp}&quot;</p>
<p>-D&quot;composite.overwrite=true&quot;</p>
</blockquote></td>
</tr>
</tbody>
</table>
<h2 id="section-1" class="ListParagraph"></h2>
<h2 id="undeploy-a-composite">Undeploy a Composite:</h2>
<table>
<tbody>
<tr class="odd">
<td><blockquote>
<p>confignow undeploy_composite &lt;env&gt; &lt;config&gt;</p>
<p>-D&quot;composite.name=&lt;name&gt;&quot;</p>
<p>–D&quot;composite.revision=&lt;rev&gt;&quot;</p>
</blockquote></td>
</tr>
</tbody>
</table>
<table>
<thead>
<tr class="header">
<th>Param</th>
<th>Required</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>Env</td>
<td>Yes</td>
<td>The name of the environment being configured, eg. dev</td>
</tr>
<tr class="even">
<td>Config</td>
<td>Yes</td>
<td>The name of the properties file used to configure the environment, eg. my_soa.properties</td>
</tr>
<tr class="odd">
<td>composite.name</td>
<td>Yes</td>
<td>The name of the composite to undeploy, eg. my_composite</td>
</tr>
<tr class="even">
<td>composite revision</td>
<td>Yes</td>
<td>The revision of the composite to undeploy, eg. 1.0</td>
</tr>
</tbody>
</table>
<p>Example:</p>
<table>
<tbody>
<tr class="odd">
<td><blockquote>
<p>os_prompt&gt; confignow undeploy_composite dev my_soa.properties</p>
<p>–D&quot;composite.name=my_composite&quot;</p>
<p>-D&quot;composite.revision=1.0&quot;</p>
</blockquote></td>
</tr>
</tbody>
</table>
<h2 id="list-the-deployed-composites">List the Deployed Composites:</h2>
<table>
<tbody>
<tr class="odd">
<td><blockquote>
<p>confignow list_composites &lt;env&gt; &lt;config&gt;</p>
</blockquote></td>
</tr>
</tbody>
</table>
<table>
<thead>
<tr class="header">
<th>Param</th>
<th>Required</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>Env</td>
<td>Yes</td>
<td>The name of the environment being configured, eg. dev</td>
</tr>
<tr class="even">
<td>Config</td>
<td>Yes</td>
<td>The name of the properties file used to configure the environment, eg. my_soa.properties</td>
</tr>
</tbody>
</table>
<p>Example:</p>
<table>
<tbody>
<tr class="odd">
<td>os_prompt&gt; confignow list_composites dev my_soa.properties</td>
</tr>
</tbody>
</table>
<h1 id="soa-composite-lifecycle-commands">SOA Composite Lifecycle Commands</h1>
<h2 id="start-a-composite">Start a Composite:</h2>
<table>
<tbody>
<tr class="odd">
<td><blockquote>
<p>confignow start_composite &lt;env&gt; &lt;config&gt;</p>
<p>-D&quot;composite.name=&lt;name&gt;&quot;</p>
<p>–D&quot;composite.revision=&lt;rev&gt;&quot;</p>
</blockquote></td>
</tr>
</tbody>
</table>
<table>
<thead>
<tr class="header">
<th>Param</th>
<th>Required</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>Env</td>
<td>Yes</td>
<td>The name of the environment being configured, eg. dev</td>
</tr>
<tr class="even">
<td>Config</td>
<td>Yes</td>
<td>The name of the properties file used to configure the environment, eg. my_soa.properties</td>
</tr>
<tr class="odd">
<td>composite.name</td>
<td>Yes</td>
<td>The name of the composite to start, eg. my_composite</td>
</tr>
<tr class="even">
<td>composite revision</td>
<td>Yes</td>
<td>The revision of the composite to start, eg. 1.0</td>
</tr>
</tbody>
</table>
<p>Example:</p>
<table>
<tbody>
<tr class="odd">
<td><blockquote>
<p>os_prompt&gt; confignow start_composite dev my_soa.properties</p>
<p>–D&quot;composite.name=my_composite&quot;</p>
<p>-D&quot;composite.revision=1.0&quot;</p>
</blockquote></td>
</tr>
</tbody>
</table>
<h2 id="stop-a-composite">Stop a Composite:</h2>
<table>
<tbody>
<tr class="odd">
<td><blockquote>
<p>confignow stop_composite &lt;env&gt; &lt;config&gt;</p>
<p>-D&quot;composite.name=&lt;name&gt;&quot;</p>
<p>–D&quot;composite.revision=&lt;rev&gt;&quot;</p>
</blockquote></td>
</tr>
</tbody>
</table>
<table>
<thead>
<tr class="header">
<th>Param</th>
<th>Required</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>Env</td>
<td>Yes</td>
<td>The name of the environment being configured, eg. dev</td>
</tr>
<tr class="even">
<td>Config</td>
<td>Yes</td>
<td>The name of the properties file used to configure the environment, eg. my_soa.properties</td>
</tr>
<tr class="odd">
<td>composite.name</td>
<td>Yes</td>
<td>The name of the composite to stop, eg. my_composite</td>
</tr>
<tr class="even">
<td>composite revision</td>
<td>Yes</td>
<td>The revision of the composite to stop, eg. 1.0</td>
</tr>
</tbody>
</table>
<p>Example:</p>
<table>
<tbody>
<tr class="odd">
<td><blockquote>
<p>os_prompt&gt; confignow stop_composite dev my_soa.properties</p>
<p>–D&quot;composite.name=my_composite&quot;</p>
<p>-D&quot;composite.revision=1.0&quot;</p>
</blockquote></td>
</tr>
</tbody>
</table>
<h2 id="to-activate-a-composite">To Activate a Composite:</h2>
<table>
<tbody>
<tr class="odd">
<td><blockquote>
<p>confignow activate_composite &lt;env&gt; &lt;config&gt;</p>
<p>-D&quot;composite.name=&lt;name&gt;&quot;</p>
<p>–D&quot;composite.revision=&lt;rev&gt;&quot;</p>
</blockquote></td>
</tr>
</tbody>
</table>
<table>
<thead>
<tr class="header">
<th>Param</th>
<th>Required</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>Env</td>
<td>Yes</td>
<td>The name of the environment being configured, eg. dev</td>
</tr>
<tr class="even">
<td>Config</td>
<td>Yes</td>
<td>The name of the properties file used to configure the environment, eg. my_soa.properties</td>
</tr>
<tr class="odd">
<td>composite.name</td>
<td>Yes</td>
<td>The name of the composite to activate, eg. my_composite</td>
</tr>
<tr class="even">
<td>composite revision</td>
<td>Yes</td>
<td>The revision of the composite to activate, eg. 1.0</td>
</tr>
</tbody>
</table>
<p>Example:</p>
<table>
<tbody>
<tr class="odd">
<td><blockquote>
<p>os_prompt&gt; confignow activate_composite dev my_soa.properties</p>
<p>–D&quot;composite.name=my_composite&quot;</p>
<p>-D&quot;composite.revision=1.0&quot;</p>
</blockquote></td>
</tr>
</tbody>
</table>
<h2 id="to-retire-a-composite">To Retire a Composite:</h2>
<table>
<tbody>
<tr class="odd">
<td><blockquote>
<p>confignow retire_composite &lt;env&gt; &lt;config&gt;</p>
<p>-D&quot;composite.name=&lt;name&gt;&quot;</p>
<p>–D&quot;composite.revision=&lt;rev&gt;&quot;</p>
</blockquote></td>
</tr>
</tbody>
</table>
<table>
<thead>
<tr class="header">
<th>Param</th>
<th>Required</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>Env</td>
<td>Yes</td>
<td>The name of the environment being configured, eg. dev</td>
</tr>
<tr class="even">
<td>Config</td>
<td>Yes</td>
<td>The name of the properties file used to configure the environment, eg. my_soa.properties</td>
</tr>
<tr class="odd">
<td>composite.name</td>
<td>Yes</td>
<td>The name of the composite to retire, eg. my_composite</td>
</tr>
<tr class="even">
<td>composite revision</td>
<td>Yes</td>
<td>The revision of the composite to retire, eg. 1.0</td>
</tr>
</tbody>
</table>
<p>Example:</p>
<table>
<tbody>
<tr class="odd">
<td><blockquote>
<p>os_prompt&gt; confignow retire_composite dev my_soa.properties</p>
<p>–D&quot;composite.name=my_composite&quot;</p>
<p>-D&quot;composite.revision=1.0&quot;</p>
</blockquote></td>
</tr>
</tbody>
</table>
<h2 id="section-2" class="ListParagraph"></h2>
<h2 id="set-a-default-revision-for-a-composite">Set a Default Revision for a Composite:</h2>
<table>
<tbody>
<tr class="odd">
<td><blockquote>
<p>confignow set_default_composite &lt;env&gt; &lt;config&gt;</p>
<p>-D&quot;composite.name=&lt;name&gt;&quot;</p>
<p>–D&quot;composite.revision=&lt;rev&gt;&quot;</p>
</blockquote></td>
</tr>
</tbody>
</table>
<table>
<thead>
<tr class="header">
<th>Param</th>
<th>Required</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>Env</td>
<td>Yes</td>
<td>The name of the environment being configured, eg. dev</td>
</tr>
<tr class="even">
<td>Config</td>
<td>Yes</td>
<td>The name of the properties file used to configure the environment, eg. my_soa.properties</td>
</tr>
<tr class="odd">
<td>composite.name</td>
<td>Yes</td>
<td>The name of the composite, eg. my_composite</td>
</tr>
<tr class="even">
<td>composite revision</td>
<td>Yes</td>
<td>The revision of the composite to make the default, eg. 1.0</td>
</tr>
</tbody>
</table>
<p>Example:</p>
<table>
<tbody>
<tr class="odd">
<td><blockquote>
<p>os_prompt&gt; confignow set_default.composite dev my_soa.properties</p>
<p>–D&quot;composite.name=my_composite&quot;</p>
<p>-D&quot;composite.revision=1.0&quot;</p>
</blockquote></td>
</tr>
</tbody>
</table>

</body>
</html>
