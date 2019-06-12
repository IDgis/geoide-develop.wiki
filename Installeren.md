De installatie van de applicaties wordt beschreven in de eigen deployment repositories. 
Een applicatie kan afhankelijk zijn van andere applicaties. 

## Afhankelijkheden

De geoide-composer is het basis-component. Hierin worden de gebruikte kaarten geconfigureerd. 
Dit component wordt gebruikt door geoide-vfp (CRS2) en geoide-viewer. 

Geoide-vfp komt in twee varianten. Er is een 'CRS2' variant die afhankelijk is van geoide-composer en een 'CA3' variant. Deze laatste heeft geen composer nodig. Deze installatie heeft eigen configuratie bestanden voor de kaarten.

De ca-featureInfo-service is een los component, maar is wel afhankelijk van dezelfde database als waar geoide-vfp van afhankelijk is.

De geoide-viewer kan gebruik maken van de door geoide-vpf beschikbaar gemaakte wms/wfs services, maar dat hoeft niet. 
Hetzelfde geldt voor de ca-featureInfo-service. Deze is specifiek gemaakt om gebruikt te worden door geoide-viewer, maar een andere viewer kan er ook gebruik van maken. Andersom geldt ook, de geoide-viewer werkt ook zonder dat er een ca-featureInfo-service is. 

## Bestaande installaties
Geoide-composer met Geoide-vfp (CRS2) is momenteel geinstalleerd bij diverse provinciale landschappen en bij Kroondomein Het Loo en het Twickel

Geoide-vfp (CA3) is momenteel geinstalleerd bij diverse rentmeesterskantoren. 

ca-featureInfo-service is geinstalleerd bij gebruikers van de CA-Webapp.

De geoide-viewer applicatie draait (samen met geoide-composer) op een eigen server. Dit gaat via docker en de installatie staat beschreven in de repo [proxy-rijssen](https://github.com/IDgis/proxy-rijssen)
