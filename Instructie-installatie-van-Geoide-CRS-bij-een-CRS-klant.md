## De installatieset van Geoide CRS bestaat uit de volgende onderdelen:

- ``crs-geoide-[versie]-distribution-crs.zip``: distributie van de geoide viewer

- ``mapbrowser_64.reg`` / ``mapbrowser_32.reg``

- **conf directory met:**
  - ``templates``: directory met print template files
  - ``geoide-crs.conf``: configuratie bestand met omgevingsinstellingen
  - map crs met kaart configuratie bestanden


Installatie JRE
===============

Geoide CRS vereist een installatie van de 64 bits Java JRE 1.8 of hoger. Deze dient geïnstalleerd te worden conform de instructies van Oracle.

Na installatie kan in een commandprompt / opdrachtprompt worden nagegaan dat de juiste versie is geïnstalleerd:

```
C:\>java -version
java version "1.8.0_31"
Java(TM) SE Runtime Environment (build 1.8.0_31-b13)
Java HotSpot(TM) 64-Bit Server VM (build 25.31-b07, mixed mode)
```

Hier behoort tenminste Java versie 1.8 te worden teruggemeld.

Installatiestappen Geoide-CRS
=============================

Onderstaande stappen hebben betrekking op het installeren van de productieomgeving. 
1. Maak de map geoide-crs op een schijf op de server
2. Plaats de map crs-geoide-[versie] uit de zip file crs-geoide-[versie]-distribution-crs.zip in de map geoide-crs 
2. Plaats eveneens de conf directory in de map geoide-crs. 

Configuratie:

De viewer wordt geconfigureerd door middel van het ``crs-geoide.conf`` bestanden in de ``conf``-map. 
Wijzig, waar nodig, de volgende settings in de configuratie file:
- http.port (de http poort waarop de viewer draait, default 9000)
- geoide.map.configpath (het pad op de server naar de kaart configuratie, eindigt met /crs-geoide/conf/crs)
- geoide.services.print.templatepath (het pad op de server naar de print templates, eindigt met /crs-geoide/conf/templates)
- geoide.service.app (de url naar de kaartservice (WMS WFS), default "localhost:8080/crs-deegree-webservices"
- crs/services/port (de http poort waarop de kaartservice (WMS/WFS) draait, default 8080 en gelijk aan poort nummer in geoide.service.app)
- crsJdbc/properties.url (jdbc url naar de database, default "jdbc:sqlserver://{servernaam}:1433;databasName={dbnaam})
- crsJdbc/properties.username (gebruikersnaam voor de database)
- crsJdbc/properties.password (password voor de database)

Geoide-crs wordt geïnstalleerd als Windows service. Hiervoor zijn scripts meegeleverd.

De Windows-service behorende bij de viewerapplicatie wordt beheerd middels een batch-file in de ``bin``-directory van de viewerdistributie. 

De service voor een instantie wordt geregistreerd en gederegistreerd door middel van respectievelijk de commando's:
``crs-geoide install`` of ``ca-geoide install``  en ``crs-geoide remove`` of ``ca-geoide remove``. Voer deze commando's uit in een terminal met administrator-rechten.

Het starten van de service kan via de windows service manager, of door het commando ``crs-geoide start`` of ``ca-geoide start`` uit te voeren. Ook worden de services bij het opstarten van de machine automatisch gestart.

**Let wel:**
De naam van de batchfile is ook de naam van de te registreren service. Om meerdere services op eenzelfde machine te kunnen registreren (bijvoorbeeld tbv meerdere landschappen en/of voor test, acceptatie en productie versies) dient de bat file in de bin map te worden gerenamed evenals het conf bestand in de etc map. De namen van deze bestanden dienen overeen komen.

De installatie kan worden getest door de volgende URL te openen in de browser: http://localhost:[poort]/geoide/test/[kaartnaam], waarbij het poortnummer het poortnummer is dat is opgenomen in de serviceconfiguratie (standaard 9000).

Wijziging in de registry voor de juiste browser in Foxpro
=========================================================

1. Log in als system administrator
2. wijzig eventueel de applicatie naam in ondergenoemde files of voeg een applicatie toe (bijv ca3.exe)
3. run de file mapbrowser_64.reg voor een 64 bits of mapbrowser_32.reg voor en 32 bits machine(dubbel klikken)

Updateinstructies
=================

Instructies voor het installeren van een nieuwe versie:

1. Stop de windows service en verwijder deze: ``crs-geoide stop`` en ``crs-geoide remove`` .
2. Vervang de onderdelen die bijgewerkt moeten worden door gebruik te maken van bovenstaande installatieinstructies.
3. Registreer en start de services opnieuw.

