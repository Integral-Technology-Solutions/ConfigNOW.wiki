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
<li><a href="#confignow-4.x-release-notes-overview">ConfigNOW 4.X Release Notes Overview</a><ul>
<li><a href="#supported-platforms">Supported platforms:</a></li>
<li><a href="#open-source-licence-subscriptions">Open Source Licence &amp; Subscriptions</a></li>
</ul></li>
<li><a href="#confignow-4.3-release-notes">ConfigNOW 4.3 Release Notes</a><ul>
<li><a href="#new-features">New Features</a></li>
<li><a href="#known-issues">Known Issues</a></li>
</ul></li>
<li><a href="#confignow-4.2-release-notes">ConfigNOW 4.2 Release Notes</a><ul>
<li><a href="#new-features-1">New Features</a></li>
<li><a href="#known-issues-1">Known Issues</a></li>
</ul></li>
<li><a href="#confignow-4.1-rc8-release-notes">ConfigNOW 4.1 (RC8) Release Notes</a><ul>
<li><a href="#new-features-2">New Features</a></li>
<li><a href="#fixes-2">Fixes</a></li>
<li><a href="#known-issues-2">Known Issues</a></li>
<li><a href="#extensions">Extensions</a></li>
</ul></li>
<li><a href="#previous-confignow-versions">Previous ConfigNOW Versions </a><ul>
<li><a href="#confignow-4.1-rc4-release-notes">ConfigNOW 4.1 (RC4) Release Notes</a><ul>
<li><a href="#new-features-3">New Features</a></li>
<li><a href="#fixes-3">Fixes</a></li>
<li><a href="#known-issues-3">Known Issues</a></li>
</ul></li>
<li><a href="#confignow-4.1-rc3-release-notes">ConfigNOW 4.1 (RC3) Release Notes</a><ul>
<li><a href="#new-features-4">New Features</a></li>
<li><a href="#fixes-4">Fixes</a></li>
<li><a href="#known-issues-4">Known Issues</a></li>
</ul></li>
<li><a href="#confignow-4.1-rc2-release-notes">ConfigNOW 4.1 (RC2) Release Notes</a><ul>
<li><a href="#new-features-5">New Features</a></li>
<li><a href="#fixes-5">Fixes</a></li>
<li><a href="#known-issues-5">Known Issues</a></li>
</ul></li>
<li><a href="#confignow-4.1-rc1-release-notes">ConfigNOW 4.1 (RC1) Release Notes</a><ul>
<li><a href="#new-features-6">New Features</a></li>
<li><a href="#fixes-6">Fixes</a></li>
<li><a href="#known-issues-6">Known Issues</a></li>
</ul></li>
</ul></li>
</ul>
</div>
<p><span id="_Toc315960551" class="anchor"></span></p>
<p>TABLE OF CONTENTS</p>
<h1 id="confignow-4.x-release-notes-overview">ConfigNOW 4.X Release Notes Overview</h1>
<p>This document provides specific information regarding the current release of ConfigNOW 4.3 Information on each release is separated into three categories:</p>
<ul>
<li><p>New Features – lists new features and functionality</p></li>
<li><p>Fixes – lists specific issues resolved in this release</p></li>
<li><p>Known Issues – lists issues that have been identified but not resolved in this release.</p></li>
</ul>
<h2 id="supported-platforms">Supported platforms:</h2>
<blockquote>
<p>Unless otherwise stated explicitly, ConfigNOW is supported on the following platform and middleware versions.</p>
<p><strong>Operating System</strong>: Windows 7+, Centos versions 6+ or equivalent Red Hat Linux version.</p>
<p><strong>Java Platforms: </strong></p>
<p><strong>Oracle Fusion Middleware (OFM)</strong> <a href="http://www.oracle.com/technetwork/middleware/ias/downloads/fusion-certification-100350.html" class="uri">http://www.oracle.com/technetwork/middleware/ias/downloads/fusion-certification-100350.html</a></p>
<p><strong>Red Hat</strong></p>
<p>JBoss EAP: <a href="https://access.redhat.com/articles/2026253" class="uri">https://access.redhat.com/articles/2026253</a></p>
<p>JBoss A-MQ/Fuse: <a href="https://access.redhat.com/articles/310613" class="uri">https://access.redhat.com/articles/310613</a></p>
<p><strong>Apache</strong></p>
<p>Tomcat: <a href="http://tomcat.apache.org/whichversion.html" class="uri">http://tomcat.apache.org/whichversion.html</a></p>
</blockquote>
<h2 id="open-source-licence-subscriptions">Open Source Licence &amp; Subscriptions</h2>
<blockquote>
<p>ConfigNOW Community Edition is available under an open source licence, free for up to 3 environments (domains).</p>
<p>If you are intending to use ConfigNOW for more than 3 environments, your organisation will require ConfgiNOW Enterprise Edition. Please contact us by email <a href="mailto:product@integraltech.com.au">product@integraltech.com.au</a> for subscription pricing, training and support options for ConfigNOW Enterprise Edition. ConfigNOW Enterprise Eidtion also includes the ConfigNOW GUI interface which also provides an additional Security Module.</p>
</blockquote>
<h1 id="confignow-4.3-release-notes">ConfigNOW 4.3 Release Notes</h1>
<blockquote>
<p>ConfigNOW version 4.3 provides backwards compatibility with Oracle FMW 12.2.x and all prior versions and also combines the 4.2 and 4.1 (RC8) code lines into a single master code line. Version 4.3 will provide the baseline for all future versions of ConfigNOW.</p>
<p>We have also taken the major step of including all Extensions as part of the core open source release of ConfigNOW. This is to encourage use of the product and provide better capability to the community. In doing so, we have provided support for Red Hat JBoss EAP and A-MQ/Fuse, as well as Apache Tomcat in this release.</p>
</blockquote>
<h3 id="new-features">New Features</h3>
<ul>
<li><p>ConfigNOW now supports Oracle Fusion middleware versions 12.2.x on both Windows and Linux platforms and includes compete backwards compatibility with versions 12.1.3 and prior.</p></li>
<li><p>Support for Red Hat’s JBoss EAP and A-MQ/Fuse as well as ApacheTomcat are now available as part of the core v4.3 release. This support was previously only available upon request as Extensions.</p>
<ol style="list-style-type: decimal">
<li><h3 id="fixes">Fixes</h3></li>
</ol></li>
</ul>
<p>Minor fixes to a few identified backwards compatibility issues identified in ConfigNOW 4.2</p>
<h3 id="known-issues">Known Issues</h3>
<p>None.</p>
<h1 id="confignow-4.2-release-notes">ConfigNOW 4.2 Release Notes</h1>
<blockquote>
<p>ConfigNOW 4.2 is an interim release to include Oracle FMW 12.2.x version and also the Red Hat extension modules are now included as part of core package. Main focus of this release is to introduce support for Oracle FMW 12.2 version due to considerable changes in the WLST functionality as of this version, this release is only focused at support for this version and ensuring backwards compatibility has been put off for next release.</p>
</blockquote>
<h3 id="new-features-1">New Features</h3>
<ul>
<li><p>ConfigNOW now supports Oracle Fusion middleware versions 12.2.x on both Windows and Linux platforms.</p></li>
<li><p>ConfigNOW now ships with JBoss EAP, Fuse, Active MQ and Tomcat support out of the box as of this version.</p></li>
<li><p>ConfigNOW now has a new command validate_config</p>
<ol style="list-style-type: decimal">
<li><h3 id="fixes-1">Fixes</h3></li>
</ol></li>
</ul>
<p>Documentation updates related to this release.</p>
<h3 id="known-issues-1">Known Issues</h3>
<blockquote>
<p>Although care has been taken not to break backwards compatibility with Oracle FMW releases 12.1.3 and before, this version is mainly intended for customers interested in Oracle FMW 12.2.X version and/or other extension modules as listed above. Please note that if you are still on Oracle FMW 12.1.3 or before, you are advised to stick to ConfigNOW 4.1.8 for best performance.</p>
</blockquote>
<h1 id="confignow-4.1-rc8-release-notes">ConfigNOW 4.1 (RC8) Release Notes</h1>
<ul>
<li><p>ConfigNOW 4.1.8 is a major mile stone in the way that the Command Line version of ConfigNOW is now available under opensource licence. You can download the engine from this GitHub location – <a href="https://github.com/Integral-Technology-Solutions/ConfigNOW" class="uri">https://github.com/Integral-Technology-Solutions/ConfigNOW</a></p></li>
<li><p>Integral also offers a fully supported commercial version of ConfigNOW, with no licence or royalty fees, as per the open source model. Integral, like other open source vendors, offers the fully supported commercial version for the modest cost of annual support &amp; maintenance fees, on a per server (node, CPU, core, VM) basis or an enterprise licence to allow for unlimited use.”</p></li>
<li><p>ConfigNOW GUI is also available under Commercial licence.</p></li>
<li><p>Any related enquiries can be sent to <a href="mailto:product@integraltech.com.au">product@integraltech.com.au</a> or speak to one of our product team members at 1300 305 089 or +61 7 3839 1477</p></li>
<li><p>ConfigNOW is supported on Windows 7+ versions and RHEL 6.5 versions and thereafter.</p></li>
<li><p>Integral also provides additional Extensions such as JBoss EAP, Fuse, Tomcat support modules upon request. If interested in any of these extension modules please contact us as above.</p></li>
</ul>
<h3 id="new-features-2">New Features</h3>
<ul>
<li><p>ConfigNOW now supports Oracle Fusion middleware versions up to and including 12.1.3 on both Windows and Linux platforms.</p></li>
<li><p>ConfigNOW now supports patching of an Oracle home via oPatch_XXX commands</p></li>
<li><p>ConfigNOW now has a new command config_diff</p></li>
<li><p>ConfigNOW engine is now available as GITHUB repository under open source licence</p></li>
</ul>
<h3 id="fixes-2">Fixes</h3>
<p>Documentation updates related to this release</p>
<h3 id="known-issues-2">Known Issues</h3>
<blockquote>
<p>ConfigNOW extension modules are not included as part of this release and will be available upon request. We intend to phase them into the core module as part of our future releases.</p>
</blockquote>
<h3 id="extensions">Extensions</h3>
<h1 id="previous-confignow-versions">Previous ConfigNOW Versions </h1>
<p>This section provides Release Notes for previous ConfigNOW versions which were not provided as open source software (ie previously provided as a closed source Perpetual License). These release notes are simply kept here for historical reasons, in case they are of interest to the community.</p>
<h2 id="confignow-4.1-rc4-release-notes">ConfigNOW 4.1 (RC4) Release Notes</h2>
<h3 id="new-features-3">New Features</h3>
<p>ConfigNOW now hides passwords when they are entered interactively by a user.</p>
<h3 id="fixes-3">Fixes</h3>
<p>The following bugs have been fixed as part of this release.</p>
<ul>
<li><p>[CONFIGNOW-14] – run_rcu command now completes execution correctly, allowing RCU tasks to be automated reliably.</p></li>
<li><p>[CONFIGNOW-163] – the wls.admin.log.custom and wls.admin.httplog.enable properties now behave correctly.</p></li>
<li><p>[CONFIGNOW-179] – An issue with loading the simple.properties properties file out of the box has now been resolved.</p></li>
<li><p>[CONFIGNOW-201] – the Properties Reference has now been updated to document</p></li>
</ul>
<h3 id="known-issues-3">Known Issues</h3>
<ul>
<li><p>Creating an OSB 10gR3 domain via ConfigNOW is currently unsupported. The workaround for this is to create required domains manually.</p></li>
</ul>
<h2 id="confignow-4.1-rc3-release-notes">ConfigNOW 4.1 (RC3) Release Notes</h2>
<h3 id="new-features-4">New Features</h3>
<p>No new functionality is provided as part of this release.</p>
<h3 id="fixes-4">Fixes</h3>
<p>The following bugs have been fixed as part of this release.</p>
<ul>
<li><p>[CONFIGNOW-138] - Commands reliant on the ConfigNOW.home property (such as install_weblogic) will now work without specifying an environment and configuration.</p></li>
<li><p>[CONFIGNOW-137] - All commands which connect to a running WebLogic Server instance will fail on first attempt if an authentication error is returned</p></li>
<li><p>[CONFIGNOW-106] – No error message is displayed for the deploy_osb_config command when Oracle Service Bus is unavailable</p></li>
<li><p>[CONFIGNOW-93] – ConfigNOW will check the version of Java in use at launch, and warn for unsupported versions</p></li>
<li><p>[CONFIGNOW-84] – The install_weblogic command now displays a more specific error message on failing to install</p></li>
<li><p>[CONFIGNOW-76] – install_soa_suite command now performs version-specific validation on the files provided.</p></li>
<li><p>[CONFIGNOW-12] – Required parameters for commands implemented as Ant build scripts are now enforced</p></li>
<li><p>[CONFIGNOW-10] – start_wls_admin command now verifies whether a process using the same port as the admin server for a domain is the admin server for that domain</p></li>
<li><p>[CONFIGNOW-4] – Clear text password values are no longer displayed in ConfigNOW log files</p></li>
</ul>
<h3 id="known-issues-4">Known Issues</h3>
<ul>
<li><p>run_rcu command does not close on completion. The workaround for this is to manually kill the process, once RCU reports back saying the task (either create repository/drop repository) is finished.</p></li>
<li><p>create_domain command should always be executed from a clean environment, as this has been observed to behave inconsistently if a different version of weblogic.jar has been set in classpath previously.</p></li>
<li><p>Creating an OSB 10gR3 domain via ConfigNOW is currently unsupported. The workaround for this is to create required domains manually. A fix for this issue is underway for the RC4 release.</p></li>
</ul>
<h2 id="confignow-4.1-rc2-release-notes">ConfigNOW 4.1 (RC2) Release Notes</h2>
<h3 id="new-features-5">New Features</h3>
<ul>
<li><p>Extended support for property inheritance, properties can now be inherited at the property level as well as at the file level</p></li>
<li><p>Show Config Lineage command shows the full data lineage of the properties including where they have inherited from</p></li>
<li><p>Patches included to support SOA Suite 11.1.1.5 and 11.1.1.6</p></li>
</ul>
<p>The following improvements have also been made to this release.</p>
<ul>
<li><p>[CONFIGNOW-40] - help command displays confusing information if a parameter is provided</p></li>
<li><p>[CONFIGNOW-44] - Review ConfigNOW codebase for references to wls.bea.home</p></li>
<li><p>[CONFIGNOW-46] - password_encryptor should have a test case for failing to write to a read only file</p></li>
<li><p>[CONFIGNOW-54] - Document all Types of Configuration Properties</p></li>
<li><p>[CONFIGNOW-55] - Documentation for next release should include section for each command</p></li>
<li><p>[CONFIGNOW-60] - Command to shut down any running servers inside an existing domain</p></li>
<li><p>[CONFIGNOW-68] - Ability to assign work to development cycles and get visibility on suitability</p></li>
<li><p>[CONFIGNOW-89] - run_rcu should not set a default schema prefix</p></li>
<li><p>[CONFIGNOW-99] - Improve error for missing properties when installing OSB 11g</p></li>
<li><p>[CONFIGNOW-94] - Support deploying OSB applications</p></li>
<li><p>[CONFIGNOW-98] - Enabling configuration archiving as part of domain creation</p></li>
<li><p>[CONFIGNOW-99] - Improve error for missing properties when installing OSB 11g</p></li>
<li><p>[CONFIGNOW-101] - Merge the OSB deploy functionality in to ConfigNOW</p></li>
<li><p>[CONFIGNOW-102] - Merge in the enhanced inheritance and data_linage and CONFIGNOW properties</p></li>
<li><p>[<a href="https://jira.integraltech.com.au/jira/browse/CONFIGNOW-108">CONFIGNOW-108</a>] - Rename show_config_linage to show_config_lineage</p></li>
</ul>
<h3 id="fixes-5">Fixes</h3>
<p>The following bugs have been fixed as part of this release.</p>
<ul>
<li><p>[CONFIGNOW-2] - Creating a SOA Suite domain using standard properties files does not work out of the box</p></li>
<li><p>[CONFIGNOW-3] - Cannot install SOA Suite 11.1.1.5 correctly. Mike has done this at Griffith, so only a few modifications are required</p></li>
<li><p>[CONFIGNOW-9] - jdbc_offline tries to assign the JDBC resource to original managed server name instead of the new name(as in case of replace.name property is applied for a managed server instance)</p></li>
<li><p>[CONFIGNOW-11] - install_weblogic command assumes that we are on 64 bit architecture , if it is non-windows OS, and hence failing if it is a 32 bit OS ( 32 bit Linux for instance)</p></li>
<li><p>[CONFIGNOW-13] - install_osb (install OSB 11g) command appears broken</p></li>
<li><p>[CONFIGNOW-15] - boot.properties not created for managed server in SOA Suite domain</p></li>
<li><p>[CONFIGNOW-66] - The SOA response file (soaSuite.rsp) is receiving a null when attempting to set variable ORACLE_HOME</p></li>
<li><p>[CONFIGNOW-91] - ConfigNOW4.1 RC1 OSB template files are failing to be used for RCU creation for OSB damain</p></li>
<li><p>[CONFIGNOW-133] - ConfigNOW property changes break password_encrypter</p></li>
<li><p>[CONFIGNOW-134] - password_decrypter not using password values loaded via inheritance</p></li>
</ul>
<h3 id="known-issues-5">Known Issues</h3>
<ul>
<li><p>Run_rcu command does not close on completion. The work around for this is to manually kill the process, once RCU reports back saying the task (either create repository/drop repository) is finished.</p></li>
<li><p>Install_soa_suite command will expect 2 parts of zip files via “soa.suite.install.part1.zip” and “soa.suite.install.part2.zip” file parameters even in case of SOA Suite 11.1.1.2.0 and 11.1.1.3.0 versions. The work around for this issue is to extract the zip files manually and then supplying them via “soa.suite.install.dir” property.This behaviour is correct in case of later versions.</p></li>
<li><p>Create_domain command should always be executed from a clean environment, as this has been observed to behave inconsistently if a different version of weblogic.jar has been set in classpath previously.</p></li>
<li><p>deploy_osb_config command fails with error “deploy_osb_config.py could not be processed: exceptions.ImportError”</p></li>
</ul>
<h2 id="confignow-4.1-rc1-release-notes">ConfigNOW 4.1 (RC1) Release Notes</h2>
<h3 id="new-features-6">New Features</h3>
<ul>
<li><p>run_rcu command now supports Drop Repository option along with Create Repository</p></li>
<li><p>Password Encryption is now intelligent enough to track the password properties all the way up in the template hierarchy and encrypting all of them.</p></li>
<li><p>ConfigNOW can now create a domain extending both SOA and OSB simultaneously.</p></li>
</ul>
<h3 id="fixes-6">Fixes</h3>
<ul>
<li><p>Configure_domain command now does not fail if run simultaneously.</p></li>
<li><p>Create_domain command does not fail if wls.domain.name property is not set. Instead it will now alert the user saying that its a required property.</p></li>
<li><p>Documentation updates to reflect recent changes to different properties.</p></li>
<li><p>Create_domain command now does not fail when REPLACE environment variable is previously set.</p></li>
<li><p>Password decryption does not fail if the property is being referenced by another property.</p></li>
<li><p>Setting a property without a value (such as –Dproperty=) will now alert the user, instead if entering into “indexOutofBoundsException” as before.</p></li>
</ul>
<h3 id="known-issues-6">Known Issues</h3>
<ul>
<li><p>Run_rcu command does not close on completion. The work around for this is to manually kill the process, once RCU reports back saying the task(either create repository/drop repository) is finished.</p></li>
<li><p>Install_soa_suite command will expect 2 parts of zip files via “soa.suite.install.part1.zip” and “soa.suite.install.part2.zip” file parameters even in case of SOA Suite 11.1.1.2.0 and 11.1.1.3.0 versions. The work around for this issue is to extract the zip files manually and then supplying them via “soa.suite.install.dir” property. This behaviour is correct in case of later versions.</p></li>
<li><p>Create_domain command should always be executed from a clean environment, as this has been observed to behave inconsistently if a different version of weblogic.jar has been set in classpath previously</p></li>
</ul>
</body>
</html>
