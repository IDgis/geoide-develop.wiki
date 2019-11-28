De CA-webapp is een benaming voor een gecombineerd product voor CA3-klanten om de gegevens van CA3 via een website te ontsluiten. 
CA-webapp is daarom een uitbreiding op CA3. [CA3](https://github.com/IDgis/geoide-develop/wiki/CA3) moet daarom ook geinstalleerd zijn of worden. Het product bestaat uit een account op mobiel.geoide.nl (bestaande installatie van geoide-viewer) en de installatie van de ca-featureInfo-service. Deze ca-featureInfo-service haalt data op uit de database en serveert dit voor consumptie.

De installatie bestaat uit een aantal stappen:
1. Installeer als dat nog niet is gebeurd [CA3](https://github.com/IDgis/geoide-develop/wiki/CA3).
1. Installatie van [CA-featureInfo-service](https://github.com/IDgis/CA-featureInfo-service-deployment/wiki)
1. Account aanmaken in [LDAP](https://github.com/IDgis/proxy-rijssen/tree/master/deploy-scripts/ldap)
1. Kaart aanmaken in [composer.geoide.nl](https://github.com/IDgis/geoide-composer/wiki/ca-webapp)
1. Toepassing maken in [viewer-beheer.geoide.nl](https://github.com/IDgis/geoide-viewer-beheer/wiki)
1. inloggen op [test-viewer.geoide.nl](https://test-viewer.geoide.nl) of [mobiel.geoide.nl](https://mobiel.geoide.nl)