### De installatieset voor de update van Geoide CRS bestaat uit: 

- ``geoide-vfp-[versie].zip``: distributie van de geoide viewer


Instructies voor het installeren van een nieuwe versie:

Open een command prompt als administrator
Navigeer naar de bin folder van de geoideviewer programmatuur folder (bijv c:/geoide-vfp/geoide-vfp 
1. Stop de windows service en verwijder deze: ``geoide-vfp stop`` en ``geoide-vfp remove``.
1. Vervang de map geoide-vfp/geoide-vfp-[versie] met de inhoud van de hierboven genoemde zip.
3. Installeer en start de services opnieuw: ``geoide-vfp install`` en ``geoide-vfp start``.

### window services dependencies

Bij een herstart van de server machine worden de windows services automatisch herstart. Wanneer de database en geoide-vfp service beide op eenzelfde server geïnstalleerd staan, kan het voorkomen dat de database service nog niet in de lucht is terwijl geoide-vfp probeert te starten. Dit resulteert in het niet juist starten van de crs-kaartlaag services waardoor het kaartbeeld in CRS2 leeg blijft. Om dit te voorkomen kun je de geoide-vfp service laten dependen op de databaseservice (MSSQLSERVER) om te bewerkstelligen dat de service pas start als de database service klaar is.

In deze link staat beschreven hoe dit in zijn werk gaat:
[ https://support.microsoft.com/en-us/kb/193888]( https://support.microsoft.com/en-us/kb/193888)