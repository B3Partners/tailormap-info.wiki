# Installation
1. Set up the viewer-admin and viewer for setting up the configuration for solr. See ad 1, ad. 2 and ad 3. Setting the contextvariables
1. Start the viewer-admin
1. Drop the solr war in a directory (we recommend the Tailormap data directory)
1. Link to the war via [[ this | Solr-tomcat.xml ]] xml file. 
  1. Change the `docBase` directory to which the war file resides
  1. Update and activate the `Environment` element in the solr.xml for `solr/home` to point to the data directory, eg. `/opt/Tailormap_data/.solr`
  1. Copy (or symlink) from ${catalina.base}/conf/Catalina/localhost/solr.xml to the xml file
1. Start solr from the Tomcat admin interface (unless you have auto-deploy enabled)
1. Shield solr from the outside world. You can use apache webserver for example, using [[ this | apacheConfigShieldSolr]] configuration. (Perhaps this doesn't work: TODO)

Extra reference (in dutch): thanks to the Province of Groningen. [[Here is how they installed it | http://files.b3p.nl/Tailormap/HL_SOLR.doc]].

ad 1.: Defining the context variables in web.xml
>     <context-param>
>         <description>
>             Configure whether or not this web application had to create the directory structure for solr. Default is false. Set to true for the viewer-admin, because the 
>             viewer-admin has the resources for a new server/core istance to be created.
>         </description>
>         <param-name>Tailormap.solr.setup</param-name>
>         <param-value>true</param-value>
>     </context-param>
>     <context-param>
>         <description>
>            Configure the directory at which the Tailormap data directory is located. This application must have permissions to write/read to that directory. In this directory the solr configuration and index will be located.
>        </description>
>        <param-name>Tailormap.data.dir</param-name>
>        <param-value>/opt/Tailormap_data</param-value>
>     </context-param>
>      <context-param>
>         <description>
>             Configure at which interval in minutes the solr indexing job should be run.
>             Comment out this parameter or set to -1 to disable. See http://en.wikipedia.org/wiki/Cron.
>         </description>
>         <param-name>Tailormap.solr.schedule</param-name>
>         <param-value>0 10 * 1 * *</param-value>
>       </context-param>
>      <context-param>
>        <description>
>            The url on where the solr server is to be found.
>        </description>
>        <param-name>Tailormap.solr.url</param-name>
>        <param-value>http://localhost:8084/solr/</param-value>
>      </context-param>

Advantage: quick and doesn't require the tomcat to be restarted, only the webapp. However when undeploying en redeploying, the configuration settings are lost.
ad 2: Configuring the context parameters in context.xml, in Tomcat/conf/Catalina/<sites-instance>/viewe(-admin).xml. For scheduling see: [http://en.wikipedia.org/wiki/Cron]. Set Tailormap.solr.setup to true in the viewer-admin.xml, and to false in viewer.xml.

>
>       <Parameter name="Tailormap.data.dir" value="/opt/Tailormap_data" override="false"/>
>       <Parameter name="Tailormap.solr.url" value="http://webkaart.b3p.nl/solr/" override="false"/>
>       <Parameter name="Tailormap.solr.schedule" value="0 1 * ? * *" override="false"/>
>       <Parameter name="Tailormap.solr.setup" value="true" override="false"/>
>

The advantage here is when you copy a new war, the settings will be saved. However, when undeploying it is removed and you have to set them again. Changing the values will require a restart of tomcat.

ad 3: For configuration of the variables in server.xml do the following.

Under the _Host_ node add the following:
>       <Context path="/viewer-admin">
>              <Parameter name="Tailormap.data.dir" value="/opt/Tailormap_data" override="false"/>
>              <Parameter name="Tailormap.solr.url" value="http://webkaart.b3p.nl/solr/" override="false"/>
>              <Parameter name="Tailormap.solr.schedule" value="0 1 * ? * *" override="false"/>
>              <Parameter name="Tailormap.solr.setup" value="true" override="false"/>
>       </Context>
>       <Context path="/viewer">
>              <Parameter name="Tailormap.data.dir" value="/opt/Tailormap_data" override="false"/>
>              <Parameter name="Tailormap.solr.url" value="http://webkaart.b3p.nl/solr/" override="false"/>
>              <Parameter name="Tailormap.solr.schedule" value="0 1 * ? * *" override="false"/>
>              <Parameter name="Tailormap.solr.setup" value="false" override="false"/>
>       </Context>

Will always be stored, even after a undeploy. It requires a restart of tomcat when changing values. Match the _path_ attribute to the applications (so the variables under path="/viewer" will be for viewer).

# FAQ
1. I get an error opening the solr url. I get the following error "HTTP Status 500 - {msg=SolrCore 'collection1' is not available due to init failure"
 1. Answer: Stop the solr webapp from the manager, Start the viewer-admin, start the solr webapp. The viewer-admin sets variables needed for solr. Alternatively, you could set a variable in the JvM point to the datadirectory. The viewer-admin sets this variable, which - under normal circumstances - should suffice.However, when you restart tomcat often, this might be causing some trouble. This might also occur when you have deployed your solr instance in a different tomcat.
Edit the file bin/setclasspath.sh under the root of the Tomcat installation. Specify the solr.solr.home system property by setting the CATALINA_OPTS variable: 
 `CATALINA_OPTS="-Dsolr.solr.home=<Tailormap_datadirectory>/.solr" `
1. There is no viewer(-admin).xml in conf/Catalina/<instance>/ 
  1. Since tomcat 7 the defaultvalue for copyXML (responsible for copying the context.xml to that folder) is set to false. You can change this in Catalina/conf/server.xml, and then at <Host>, change it (or type it if it isn't already there) to true.


# How to use
ToDo
## Adding to index
ToDo
## Configure search components
ToDo