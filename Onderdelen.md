`Geoide5` wordt ontwikkeld in 3 aparte projecten, met elk eigen gitHub repositories: 

* [geoide5](https://github.com/IDgis/geoide5)
* [geoide-commons](https://github.com/IDgis/geoide-commons)
* [geoide-vfp](https://github.com/IDgis/geoide-vfp)

Daarnaast is er nog:

* LDAP: [openldap](https://github.com/IDgis/openldap) en [ldap-server-api](https://github.com/IDgis/ldap-server-api)
* [geoide-composer](https://github.com/IDgis/geoide-composer)
* [geoide-viewer-beheer](https://github.com/IDgis/geoide-viewer-beheer)
* [geoide-viewer](https://github.com/IDgis/ca-crs-app)
* [ca-featureInfo-service](https://github.com/IDgis/ca-featureInfo-service)
* [accounts-ldap](https://github.com/IDgis/accounts-ldap)

De trunk van de oude geoide-web, geoide-web-service (beide nu in geoide5) en geoide-vfp zijn van een svn repository naar github gemigreerd. (Oude) tags en branches zijn nog terug te vinden in svn ('repos.idgis.eu/cosurvey')

Issues kunnen door klanten van de CRS2/CA3 applicatie (lees: installatie van geoide-vfp) worden gemeld in een openbare GitHub repositorie: https://github.com/IDgis/geoide-issues

De verschillende onderdelen hebben elk hun eigen github repositorie. 
Wanneer het gaat om een broncode repositorie (geoide-commons, geoide-vfp, geoide-composer etc), dan heeft zo'n repositorie in beginsel ook wikipagina's met daarin uitgelegd hoe een lokale ontwikkeling omgeving op te zetten en hoe je eventueel kan testen, bouwen en releasen. 

Het installeren van de software heeft dan zijn eigen repositorie (-deployment). Daar vind je instructies hoe je de desbetreffende software kan installeren op windows en/of mbv docker.
  