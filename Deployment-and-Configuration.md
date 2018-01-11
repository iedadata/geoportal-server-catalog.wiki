# IEDA Integrated Catalog  Geoportal deployment and configuration
The IEDA integrated catalog is implemented using the (ESRI) Geoportal v2.5 software. This sofware was originally developed by ESRI, starting around 2008,  and was made an open-source project, with a first github release in 2013.  The IEDA implmentation is a configuration forked from the v2.5 master at https://github.com/Esri/geoportal-server-catalog. The IEDA fork is in the IEDA organization github as a public repository at https://github.com/iedadata/geoportal-server-catalog.  
The Geoportal application is designed to harvest metadata in a wide variety of metadata interchange formats, index the content using Elasticsearch, and provide a search interface with free text search, a map widget for specifying geographic bounding box search, and a collection of facets assisting users with browse search approach and results filtering.
## Dependencies:
Geoportal v2.5 from iedadata/geoportal-server-catalog
Harvester. Build from https://github.com/Esri/geoportal-server-harvester
Elasticsearch
# Configuration
## Connecting portal with Elastic search 
Connection to an accessible ElasticSearch instance is documented at https://github.com/Esri/geoportal-server-catalog/wiki/Elasticsearch-configuration.  The configuration document is at geoportal/src/main/resources/config/app-context.xml. The IEDA geoportal ElasticSearch is configured with the following parameters:
Elastic context:
```
<beans:property name="clusterName" value="ieda-catalog-cluster" />
		<beans:property name="indexName" value="metadata" />
		<beans:property name="indexNameIsAlias" value="true" />
		<beans:property name="autoCreateIndex" value="true" />
		<beans:property name="allowFileId" value="false" />
		<beans:property name="mappingsFile" value="config/elastic-mappings_hierarchy.json" />
		<beans:property name="nodes">
<!-- The list of host names within the Elasticsearch cluster, one value element per host -->
			<beans:list>
				<beans:value>catalog-dev.iedadata.org</beans:value>
			</beans:list>
		</beans:property>
```
Harvester context defines host name where harvester is running:
```
<beans:property name="nodes">
<!-- The list of host names within the Harvester cluster, one value element per host -->
			<beans:list>
				<beans:value>catalog-dev.iedadata.org</beans:value>
			</beans:list>
		</beans:property>
```
## Login configuration, API permissions
The configuration file  geoportal/src/main/resources/config/app-security.xml configures various access control elements. Line 13 “ <beans:import resource="authentication-simple.xml"/>” sets up user authentication by simple password. See https://github.com/Esri/geoportal-server-catalog/wiki/Security-configuration-Simple for more information. There are other authentication template configurations to use LDAP, ArcGIS, or Oauth, but these have not been test for IEDA.
App-security.xml defines the roles that can access Get, Put, Post, Delete http requests on the API resources. The API is documented at https://github.com/Esri/geoportal-server-catalog/blob/master/geoportal/doc/api.txt 
## Users
User names, passwords and roles are defined in geoportal/src/main/resources/config/authentication-simple.xml lines 12-16:
```
        <security:user name="iedaadmin2" password="^i3d@Adm1n!" authorities="ROLE_ADMIN,ROLE_PUBLISHER" />
        <security:user name="iedapublisher" password="^i3d@pub!" authorities="ROLE_PUBLISHER" />
        <security:user name="user" password="user" authorities="ROLE_USER" />
```
## Metadata schema configuration
A configuration file is required for each input metadata format and usage profile. The configuration files define how each metadata format is recognized (evaluator.js), and passes the document to a component that parses the format (e.g. evaluatorISO.js).
Base evaluator.  geoportal/src/main/resources/metadata/js/Evaluator.js
Updates for IEDA process gmd (ISO19115/ISO19139) and gmi (ISO19115-2/ISO19139-2) metadata with the same parser.
``` 
	// IEDA update:  make interrogation path //gmd:MD_Metadata instead of /gmd:MD_Metadata; that will capture gmd:MD_Metadata elements that are in other wrappers
	// change the details XSLT to the ISO19139ToHTML.xsl presentation, an updated presentation from USGIN
	// Skip schema validation so can process invalid documents
           // toKnownXslt is null, could insert path to XSLT for pre processing here
   "iso19115": {
       key: "iso19115",
       evaluator: G.evaluators.iso,
       interrogationXPath: "//gmd:MD_Metadata",
       identifier: "http://www.isotc211.org/2005/gmd",
       detailsXslt: "metadata/details/iso-details/ISO19139ToHTML.xsl",
    //xsdLocation: "http://schemas.opengis.net/csw/2.0.2/profiles/apiso/1.0.0/apiso.xsd",
    //schematronXslt: "metadata/schematron/Gemini2_R2r2-schematron.xslt",
       toKnownXslt: null
       },
  // updates same as iso19115 evaluator
  "iso19115-2": {
      key: "iso19115-2",
      evaluator: G.evaluators.iso,
      interrogationXPath: "//gmi:MI_Metadata",
      identifier: "http://www.isotc211.org/2005/gmi",
      detailsXslt: "metadata/details/iso-details/ISO19139ToHTML.xsl",
    //xsdLocation: "http://ngdc.noaa.gov/metadata/published/xsd/schema.xsd",
      schematronXslt: null
      }
```
The G.evaluators.iso parser (evaluator) is defined in the file EvaluatorFor_ISO.js (same directory as Evalutor.js). This program maps content from  xpaths in the ISO xml document to content in the ElasticSearch index fields. New index fields can be defined, but the index will need to be rebuilt.

Customizations in EvaluatorFor_ISO.js are documented with comments in the javascript. 
## Language localization
The geoportal is implemented with a resource file containing a javascript object that maps UI text items to the strings that should be presented. This allows language localization by substituting resource files that have strings in any language. The resource file is located at geoportal/src/main/webapp/nls/resource.js.  References to the language-localized string resoruces look like this: ${i18n.nav.signIn} in the html templates.  In some of the IEDA customizations,  these references to the resource.js file have been replaces by strings since we don’t plan on releases in different languages.
## User interface customizations:
The web site is constructed using dojo. In the source code directory, the web site is defined in the webapp/app directory.  The webapp/app/main directory contains definitions of the major web pages. The webapp/images directory contains the logos displayed on the web pages. In the app/main directory, there is a %PageName%.js file for each page, and a templates direcory containing a %PageName%.html file for each page.  
### Configuring facets
The search facets displayed on the left side of the search page are configured in geoportal/src/main/webapp/app/main/templates/SearchPanel.html. This page defines a set of html div elements, one for each facet. The data-dojo-type for the div references javascript components in the app/search directory that implemente the behavior for each facet. Each div has a set of data-dojo-props (properties) that bind the facet to a field in the Elastic search index (‘field’, ‘toField’), the label for the facet (‘label’), and optional tooltip for the facet. Some facet types get other properties as well.   In particular, a ‘props’ attribute containing a javascript object specifying the ‘size’ (number of elements to show in the facet list) and sort order (‘order’). Default sorting is by frequency of occurrance of given facet value. 
### Configuing header, footer
The application main page frame, including a header and footer and the top level functionality tabs (Search and About) are defined in geoportal/src/main/webapp/app/main/templates/App.html.  Comments in that file indicate customizations made, which include the main application title, inserting the IEDA logo, the color of the header and footer bar, hiding the link to the ‘Map’ panel, and moving the admin sign in into the ‘hamburger’ drop down menu in upper right.
The footer element is inserted separately in the Search and About html template pages. During development the footer was initially placed on the App page, but didn’t work with the way the Map page was implemented, so the footer was placed on the pages separately.  This is not currently necessary since the Map page has been disabled, but the footer hasn’t been moved back to the App page.
### Content for about page
The contents of the about page are currently rendered in an html file at geoportal/src/main/webapp/app/main/templates/AboutPanel.html.  This text was by hand crafted in html from an out of the box example page.
### Configuration of result cards
The presentation of search results is via a ‘Card’ object. The text displayed in the card heading was modified to show authors, creation date and the source repository with updates to code in lines  480-535 of geoportal/src/main/webapp/app/search/ItemCard.js. Font size on the card was increased by editing the geoportal/src/main/webapp/app/style/main.css file, lines 249 and 266.
# Elasticsearch operations
When the geoportal starts, it checks to see if the configured index is present in the linked Elasticsearch cluster. If an index with the IndexName specified in geoportal/src/main/resources/config/app-context.xml  is not present, a new index is created based on the fields defined in the evaluator javascript modules in the  geoportal/src/main/resources/metadata/js  directory.  If new index fields are defined in an evaluator function, the Elasticsearch index must be purged and Tomcat restarted to build a new index. All metadata will need to be reharvested once Tomcat is started. 
To purge the index, make an HTTP Delete request to the elasticsearch index at 
http://username:password@%catalog host location%/geoportal/elastic/metadata. 
Where ‘metadata’ is the name of the index. The host location currently is catalog-dev.iedadata.org:8080, but that will change in production.
# Development environment:
Modifications to the Geoportal application were done in the source code in a clone of the iedadata/geoportal-server-catalog repository, using Eclipse JEE Oxygen 4.7.1a (FOSS). To create the project, open Eclipse, create new project and point to the geoportal-server-catalog\geoportal directory. Commits were made frequently to document the changes being made. Development was mostly done on a separate branch. Pull requests were used to sync with some updates from the ESRI master.  

A war file for testing was created by right-click on the geoportal project in the Eclipse Project Explorer, selecting ‘Export’ and ‘War file’ in the context menu that opens (make sure the ‘Java EE’  perspective is enabled to see this menu option). 
# Deployment:
Tomcat installation is in /opt/tomcat/webapps. To deploy geoportal, copy the war file generated from Eclipse to this directory and restart Tomcat.
## Restarting Geoportal
Restart Geoportal by restarting the the host Tomcat instance.  Log in to the server.
```
$newgrp tomcat
$ sudo /opt/tomcat/bin/catalina.sh stop
[sudo] password:
$ sudo /opt/tomcat/bin/catalina.sh start
```
If the war file in the webapps directory has been updated since last restart, it will be unpacked and deployed as a new Geoportal build.
# Harvest tool
Metadata harvesting into the geoportal is managed by a separate application. The IEDA integrated Catalog is currently using release 2.5.0, obtainable at https://github.com/Esri/geoportal-server-harvester/releases. Unzip the archive there, copy the harvester.war file to the Tomcat webapps directory, and restart Tomcat. 
The harvester operates by executing tasks that collect metadata from an input broker and pass it to an output broker for processing.   Input brokers provide connection to various kinds of service end points. The IEDA Integrated Catalog content is currently havested using the Web Accessible Folder (WAF) broker.  Output brokers connect to several kinds of end points: Arcgis portal (not used by IEDA), Geoportal v2.5 (IEDA Geoportal), and a folder. Harvesting to a folder is useful for testing and debugging the harvest process.
 
Current endpoints:

Input brokers

ECL from IEDA: Web accessible folder.  http://get.iedadata.org/metadata/iso/ecl/
MGDL from IEDA: Web accessible folder. http://get.iedadata.org/metadata/iso/mgdl/
USAP from IEDA: Web accessible folder. http://get.iedadata.org/metadata/iso/usap/

Output Broker

Localhost: This is the IEDA Integrated Catalog Geoportal, running on the same Tomcat instance as the harvester.  http://localhost:8080/geoportal/.   User name gptadmin
Harvests can be scheduled by clicking on the ‘schedule’ link in the ‘tasks’ view of the harvester.
# Metadata sources
The DataCite XML needs to get saved to /public/mgg/web/get.iedadata.org/htdocs/metadata/doi on seafloor, with a file name that is the 6 numeral unique token at the end of the doi, e.g. for doi:10.1594/IEDA/100728 the DataCiteXML file name in that directory is 100728. Landing pages for MGDL and ECL are generated from these DataCite XML documents by transforming them to HTML using https://github.com/iedadata/resources/blob/master/dataciteToHTML.xsl .  Bob Arko implemented some kind of Apache wizardry so that DOI urls redirected here pick up the xml and transform it.
The DataCiteXML should also be processed with the DataCite to ISO xslt.  
For usap records use https://github.com/iedadata/resources/blob/master/USAPmetadata/USAP-dataciteToISO19139v3.1.xslt
for ECL records use https://github.com/iedadata/resources/blob/master/EarthChemLibrary/ECL-dataciteToISO19139v3.1.xslt
The ISO xml files should be deposited at 
for USAP: /public/mgg/web/get.iedadata.org/htdocs/metadata/iso/USAP-new  filename like submission-id600025iso.xml  
for ECL: /public/mgg/web/get.iedadata.org/htdocs/metadata/iso/ecl,  file names like 100004-submission-id0124iso.xml 
for MGDS: /public/mgg/web/get.iedadata.org/htdocs/metadata/iso/mgdl, file names like 34_iso.xml
ISO xml file names are not critical.  The ISO XML records get harvested to the IEDA Integrated Catalog Geoportal by the harvester.

