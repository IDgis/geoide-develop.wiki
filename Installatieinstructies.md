Installatieset Geoide CRS
=========================

- ``crs-geoide-[versie]-distribution.zip``: distributie van de geoide viewer.
- ``mapbrowser_64.reg`` / ``mapbrowser_32.reg``
- ``cs-templates``: directory met print template files
- ``geoide-crs-test.conf``: voorbeeld configuratie bestand
- (optioneel) ``etc``: directory met configuratiebestanden voor verschillende crs-geoide instanties
- (optioneel) ``bin``: directory met batch files voor verschillende crs-geoide instanties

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

De viewer wordt geconfigureerd door middel van ``.conf`` bestanden in de ``etc``-directory van de viewerdistributie. Bij een installatie van een enkele instantie volstaat het om in het standaard meegeleverde configuratiebestand (geoide-crs.conf) de verwijzing naar de juiste database toe te voegen. De bijgeleverde geoide-crs-test.conf kan hiertoe als voorbeeld dienen. 

Een configuratie voor meerdere instanties kan op één van de hieronder beschreven manieren tot stand komen 

1. Kopieer het bijgeleverde voorbeeld configuratie bestand en geef het de naam van de betreffende instantie, wijzig vervolgens de settings in het bestand (poortnummers, database settings etc).

2. Kopieer de (optioneel) bijgeleverde directory met ``.conf``-bestanden in de ``etc`` directory: één bestand per instantie.

Serviceconfiguratie:

De Windows-service behorende bij de viewerapplicatie wordt beheerd middels één of meerdere batch-files in de ``bin``-directory van de viewerdistributie. Bij een installatie van een enkele instantie volstaat de batch-file die wordt meegeleverd, een installatie met meerdere instanties kan op één van de onderstaande manieren tot stand komen:

1. Kopieer de batch-file ``crs-geoide.bat`` éénmaal voor iedere instantie, en hernoem de file zodat de naam overeen komt met de naam van de instantie. Er moet een configuratiebestand met corresponderende naam bestaan in de ``etc``-directory met de configuratie behorende bij de instantie.

2. Kopieer een als onderdeel van de installatieset meegeleverde directory met batch-files naar de ``bin``-directory.

De service voor een instantie wordt geregistreerd en gederegistreerd door middel van respectievelijk de commando's:
``crs-geoide install`` en ``crs-geoide remove``. Voer deze commando's uit in een terminal met administrator-rechten.

Het starten van de service kan via de windows service manager, of door het commando ``crs-geoide start`` uit te voeren. Ook worden de services bij het opstarten van de machine automatisch gestart.

In bovenstaande commando's kan de naam van de batch-file worden door de naam van de te registreren of te starten service.

De installatie kan worden getest door de volgende URL te openen in de browser: http://localhost:[poort]/geoide/test/[kaartnaam], waarbij het poortnummer is opgenomen in de serviceconfiguratie (standaard 9000).

Wijziging in de registry voor de juiste browser in Foxpro
=========================================================

1. Log in als system administrator
2. wijzig eventueel de applicatie naam in ondergenoemde files
3. run de file mapbrowser_64.reg voor een 64 bits of mapbrowser_32.reg voor en 32 bits machine(dubbel klikken)

Updateinstructies
=================

Instructies voor het installeren van een nieuwe versie:

1. Stop alle services en verwijder deze: ``crs-geoide stop`` en ``crs-geoide remove``.
2. Vervang de onderdelen die bijgewerkt moeten worden door gebruik te maken van bovenstaande installatieinstructies.
3. Registreer en start de services opnieuw.

