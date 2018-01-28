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

