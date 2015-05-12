Installatieset Geoide CRS
=========================

- ``crs-geoide-[versie]-distribution.zip``: distributie van de geoide viewer.
- ``mapbrowser_64.reg`` / ``mapbrowser_32.reg``
- ``cs-templates``: directory met print template files
- (optioneel) ``etc``: directory met configuratiebestanden voor (niet-standaard) crs-geoide instanties
- (optioneel) ``bin``: directory met batch files voor (niet-standaard) crs-geoide instanties

Installatie JRE
===============

Geoide CRS vereist een installatie van de Java JRE 1.8 of hoger. Deze dient geïnstalleerd te worden conform de instructies van Oracle.

Na installatie kan in een commandprompt / opdrachtprompt worden nagegaan dat de juiste versie is geïnstalleerd:

```
C:\>java -version
java version "1.8.0_31"
Java(TM) SE Runtime Environment (build 1.8.0_31-b13)
Java HotSpot(TM) 64-Bit Server VM (build 25.31-b07, mixed mode)
```

Hier behoort tenminste Java versie 1.8 te worden teruggemeld.

Installatie viewerapplicatie
============================
Installatie:

1. Pak de zip-file met de distributie van de viewerapplicatie uit direct op de ``c:``-schijf.
2. Plaats de map met templates direct op de ``c:``-schijf.

Configuratie:

De viewer wordt geconfigureerd door middel van ``.conf`` bestanden in de ``etc``-directory van de viewerdistributie. Bij een installatie van een enkele instantie volstaat het om in het standaard meegeleverde configuratiebestand de verwijzing naar de database goed te zetten (voor zo ver dit nog niet is gedaan). Bij een installatie van meerdere instanties wordt een directory met ``.conf``-bestanden in de ``etc`` directory gekopieerd: één bestand per instantie.

Serviceconfiguratie:

De Windows-service behorende bij de viewerapplicatie wordt beheerd middels een batch-file in de ``bin``-directory van de viewerdistributie.