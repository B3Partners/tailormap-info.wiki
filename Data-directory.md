# Why
As of Tailormap version 4.3.3 it is necessary to set a data directory. It is used for storing the index which is built by Solr.

# How
1. Make a directory which is readable and writeable for the servlet container (ie. tomcat).
1. Point the parameter Tailormap.data.dir to that directory. For this, there are several options:
  1. WEB-INF/web.xml: edit the context-param Tailormap.data.dir 
  1. META-INF/context.xml: edit the parameter with the name Tailormap.data.dir
  1. ${Catalina_base}/conf/server.xml: add a context with the paramters


i:

>     <context-param>
>         <param-name>Tailormap.data.dir</param-name>
>         <param-value>/opt/Tailormap_data</param-value>
>     </context-param>


ii: 

`<Parameter name="Tailormap.data.dir" value="/opt/Tailormap_data" override="false"/>`

iii:
Under <Host> add the following:
>       <Context path="/viewer">
>            <Parameter name="Tailormap.data.dir value="/opt/Tailormap_data" override="false"/>
>       </Context>

Documentation on how to set the data directory comes from the [[Geoserver documentation | http://docs.geoserver.org/stable/en/user/datadirectory/data-dir-setting.html ]]. 


