### De installatieset voor de update van Geoide CRS bestaat uit: 

- ``geoide-vfp-[versie].zip``: distributie van de geoide viewer

Instructies voor het installeren van een nieuwe versie:

1. Unzip de inhoud van bovengenoemde zip in de installatie folder van de geoide viewer (geoide-vfp of crs-geoide)
De nieuwe versie staat naast de oude versie van de viewer programmatuur.

2. Open een command prompt als administrator en navigeer naar de bin folder van de oude geoide-viewer programmatuur folder (bijv c:/geoide-vfp/geoide-vfp-{oude-versie}/bin of c:/crs-geoide/crs-geoide-{oude-versie}/bin) 
3. Stop de windows service en verwijder deze: ``geoide-vfp stop`` en ``geoide-vfp remove`` of ``crs-geoide-vfp stop`` en ``crs-geoide remove`` (afhankelijk van de oude versie)
4. Wijzig het configuratie bestand in de conf map (c:/geoide-vfp/conf/crs-geoide.conf of c:/crs-geoide/conf/crs-geoide.conf). Hiervoor kan de file crs-geoide-default.conf uit de nieuwe programmatuur map als voorbeeld dienen:

   ***

   * Het pad op de server naar de kaart configuratie moet worden uitgecommentarieerd of weggehaald
   (bijv # geoide.service.components.mapProvider.configDir = "C:/geoide-crs-config/maps")
   * Hiervoor in de plaats komen de paden naar de bijbehorende GeoideComposer 

   ```
   geoide.service.components {
         mapProvider {
		resources.maps = "http://localhost:3010/json-gv-api-maps"
		resources.services = "http://localhost:3010/json-gv-api-services"
		resources.featureTypes = "http://localhost:3010/json-gv-api-featuretypes"
		resources.serviceLayers = "http://localhost:3010/json-gv-api-servicelayers"
		resources.layers = "http://localhost:3010/json-gv-api-layers"
	 }
   }
   ```
   * Voeg het pad naar de plaatjes map toe. Deze is gelijk aan de map in de composer configuratie 
   `geoide.service.components.imageProvider.dir = "C:/geoide-crs-config/images"`
 
   ***
1. Kopieer alle images (*.png) uit de map geoide-crs-config/maps naar geoide-crs-config/images
5. Open een command prompt als administrator en navigeer naar de bin folder van de nieuwe geoideviewer programmatuur folder (bijv c:/geoide-vfp/geoide-vfp-{nieuwe-versie}/bin) 
6. Installeer de windows service en start deze: ``geoide-vfp install`` en ``geoide-vfp start``.

1. Test de nieuwe viewer in CRS2
   * Controleer de versie dmv het about knopje in de viewer
   * Zijn de kaartlagen zichtbaar
   * Zijn de legenda plaatjes zichtbaar
   * Werkt het zoeken


### window services dependencies

Bij een herstart van de server machine worden de windows services automatisch herstart. Wanneer de database en geoide-vfp service beide op eenzelfde server geïnstalleerd staan, kan het voorkomen dat de database service nog niet in de lucht is terwijl geoide-vfp probeert te starten. Dit resulteert in het niet juist starten van de crs-kaartlaag services waardoor het kaartbeeld in CRS2 leeg blijft. Om dit te voorkomen kun je de geoide-vfp service laten dependen op de databaseservice (MSSQLSERVER) om te bewerkstelligen dat de service pas start als de database service klaar is.

In deze link staat beschreven hoe dit in zijn werk gaat:
[ https://support.microsoft.com/en-us/kb/193888]( https://support.microsoft.com/en-us/kb/193888)