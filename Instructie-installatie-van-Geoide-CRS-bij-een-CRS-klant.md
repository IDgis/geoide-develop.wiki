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
1. Plaats de map crs-geoide-[versie] uit de zip file crs-geoide-[versie]-distribution-crs.zip in de map geoide-crs 
1. Plaats eveneens de conf directory in de map geoide-crs. 

Configuratie:

De viewer wordt geconfigureerd door middel van het ``crs-geoide.conf`` bestanden in de ``conf``-map. 
Wijzig de volgende settings in de configuratie file:

- ``geoide.map.configpath ``(het pad op de server naar de kaart configuratie, eindigt met /crs-geoide/conf/crs)

- ``geoide.services.print.templatepath`` (het pad op de server naar de print templates, eindigt met /crs-geoide/conf/templates)

De te gebruiken DB connectie parameters zijn op te vragen bij Meulenkamp Automatisering

- ``crsJdbc/properties.url`` (jdbc url naar de database, default "jdbc:sqlserver://{servernaam}:1433;databasName={dbnaam})

_**Wat zijn de DB namen bij de verschillende CRS klanten?**_

- ``crsJdbc/properties.username`` (gebruikersnaam voor de database)

- ``crsJdbc/properties.password`` (password voor de database)

Onderstaande poortnummers moeten alleen aangepast worden als deze poortnummers al in gebruik zijn, bijvoorbeeld als op de server zowel een productie- als testomgeving van de applicatie draait.

- ``http.port`` (de http poort waarop de viewer draait, default 9000)

- ``geoide.service.app`` (de url naar de kaartservice (WMS WFS), default "localhost:8080/crs-deegree-webservices"

- ``crs/services/port`` (de http poort waarop de kaartservice (WMS/WFS) draait, default 8080 en gelijk aan poort nummer in geoide.service.app)

Geoide-crs wordt geïnstalleerd als Windows service. Hiervoor zijn scripts meegeleverd.

De Windows-service behorende bij de viewerapplicatie wordt beheerd middels een batch-file (crs-geoide.bat).
Voor het installeren en starten van de viewerapplicatie:
- Open een cmd window met administrator rechten
- navigeer naar de bin map van de applicatie software (../crs-geoide/crs-geoide-[versie]/bin)
- installeer de service met het commando ``crs-geoide install``
- start de service met het commando ``crs-geoide start``

Het starten van de service kan ook via de windows service manager. De service wordt bij het opstarten van de machine automatisch gestart.

***

**Let wel:**
De naam van de batchfile is de naam van de te registreren service (crs-geoide). Het is mogelijk om meerdere services op eenzelfde machine te registreren, volg hiervoor onderstaande stappen:

Installeren van een service met de naam crs-geoide-test:
- Installeer de viewer sofware en configuratie in een map crs-geoide-test 
- wijzig de configuratie in crs-geoide-test/con/crs-geoide.conf. Let er met name op dat de gebruikte poortnummers niet gelijk mogen zijn.  
- Verander de naam van de file crs-geoide-[versie]/bin/crs-geoide.bat naar crs-geoide-[versie]/bin/crs-geoide-test.bat
- Verander de naam van de file crs-geoide-[versie]/etc/crs-geoide.conf naar crs-geoide-[versie]/etc/crs-geoide-test.conf
- Installeer en start de service zoals hiervoor beschreven met dit verschil dat i.p.v. crs-geoide.bat het bestand crs-geoide-test.bat moet worden gebruikt.

_**Moet de appName in conf/crs-geoide ook gewijzigd worden?**_

***

De viewerinstallatie kan worden getest door de volgende URL te openen in een browser venster: http://localhost:[poort]/geoide/test/[kaartnaam], waarbij het poortnummer overeenkomt met de http.port uit de configuratie.

bijv. _http://localhost:9000/geoide/test/afdelingen_

Wijziging in de registry voor de juiste browser in CRS
=========================================================
Deze stappen moeten worden uitgevoerd op de machine waarop de CRS applicatie draait.

1. Log in als system administrator
2. run de file mapbrowser_64.reg voor een 64 bits of mapbrowser_32.reg voor en 32 bits machine uit de installatie set door erop dubbel te klikken

Updateinstructies
=================

Instructies voor het installeren van een nieuwe versie:

1. Stop de windows service en verwijder deze: ``crs-geoide stop`` en ``crs-geoide remove`` .
2. Vervang de onderdelen die bijgewerkt moeten worden door gebruik te maken van bovenstaande installatieinstructies.
3. Registreer en start de services opnieuw.

