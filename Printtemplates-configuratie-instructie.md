## **Printemplate files en locatie**
Een printtemplate bestaat uit een mapje met de naam van het template, in dit mapje staan ten minste twee files 
* report.html en 
* report.less. 

Dit mapje staat op het in geoide geconfigureerde pad naar de printtemplates, bijvoorbeeld C:/geoide-crs-config/templates/{templatenaam}. In de map templates moet zich ook een file grid.less bevinden die css oplevert ten behoeve van de grid lay-out van een template. De file report.html bevat de template html (grid lay-out) en report.less bevat specifieke template styling.

## **Report.html**
Voor de lay-out van printemplates wordt een zgn grid-layout gebruikt. 
De printpagina is hiervoor onderverdeeld in vakken van 12 rijen en 12 kolommen.

Een van de bestaande lay-outs kan als basis worden genomen om aan te passen.

##Vrije opmaak en variabelen uit programmatuur**
