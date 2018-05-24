# Algemene instructies / inrichting

Het builden van de verschillende onderdelen van het Geoide project gebeurt mbv Gradle.

Gradle hoeft niet geïnstalleerd te zijn om er mee te kunnen werken: ieder Gradle project bevat een wrapper-script (``gradlew.bat``), vanuit dit script wordt de juiste versie van Gradle automatisch gedownload indien deze nog niet beschikbaar is lokaal.

Gradle kan ook geïnstalleerd worden, dit is noodzakelijk wanneer een nieuw Gradle project wordt opgezet. Zorg in dat geval voor de meest recente (stabiele) versie van Gradle (2.6 op het moment van schrijven), of tenminste de versie die wordt genoemd in ``geoide-commons/gradle/wrapper/gradle-wrapper.properties``.

Gradle heeft toegang nodig tot Nexus om te kunnen deployen en om artifacts te kunnen downloaden. In de Gradle build-scripts wordt gewerkt met variabelen voor de gebruikersnaam en het wachtwoord, deze kunnen via de algemene Gradle configuratie een waarde krijgen. Zorg dat deze waarden *nooit* onder versiebeheer terecht komen. Algemene Gradle instellingen kunnen worden gedaan in het bestand ``%USERPROFILE%\.gradle\gradle.properties``. Zorg voor de volgende inhoud:

```
org.gradle.daemon=true
nexusUser=<nexus gebruikersnaam>
nexusPassword=<nexus wachtwoord>
```

De eerste regel activeert de Gradle daemon. Deze blijft bij gebruik van Gradle (kortstondig) draaien tussen verschillende losse builds om dingen in het geheugen te cachen. Het is verstandig om deze te activeren wanneer je circa 1 GiB geheugen kunt missen. De nexus gebruikersnaam en wachtwoord worden ingevuld met je eigen accountgegevens.

# Geoide commons

De volgende taken zijn relevant bij het werken met Geoide commons onder Gradle:

- ``gradlew clean``: voert een "clean" uit op het hoofdproject en alle deelprojecten.
- ``gradlew build``: bouwt alle projecten waar wijzigingen in gedetecteerd worden. Na een clean worden alle projecten opnieuw gebouwd.
- ``gradlew uploadArtifacts``: publiceert alle artifacts van de (deel-)projecten naar Nexus. Wanneer de algemene instructies voor het inrichten van de Gradle omgeving zijn opgevolgd beschikt Gradle over voldoende rechten om dit te kunnen doen.
- ``gradlew :geoide-app:run``: voert de Geoide app applicatie uit als onderdeel van de huidige build. Afsluiten met Ctrl-C.
- ``gradlew --continuous :geoide-viewer:runPlayBinary``: voert de Play applicatie uit in continuous mode. Wanneer er een wijziging wordt gedaan in één van de sourcefiles of in één van de dependencies wordt de applicatie gecompileerd en geherstart. Stoppen met Ctrl-D gevolgd door Enter.

## Releasen

Er wordt nog niet voorzien in een automatische releaseprocedure, het versienummer van Geoide commons is voor handmatig releasen echter te bewerken door deze in de ``build.gradle`` op het hoofdniveau aan te passen. Verdere aanpassingen zijn niet nodig. Voer vervolgens het commando ``gradlew clean uploadArtifacts`` uit om de applicatie te deployen naar Nexus. SNAPSHOT versie worden in Nexus overschreven een release versie (zonder SNAPSHOT) kan maar één keer naar Nexus worden geschreven. 
Bij een nieuwe (niet snapshot release) moet er handmatig in GitHub een nieuwe release gemaakt worden.

# Geoide web

Het project ``geoide`` en de deelprojecten (``geoide-web`` en ``geoide-web-service```) zijn ook voorzien van Gradle buildscripts. Hier gelden de volgende Gradle commando's voor het dagelijks werk:

- ``gradlew clean``: voert een "clean" uit op het hoofdproject en alle deelprojecten.
- ``gradlew build``: bouwt alle projecten waar wijzigingen in gedetecteerd worden. Na een clean worden alle projecten opnieuw gebouwd.
- ``gradlew uploadArtifacts``: publiceert alle artifacts van de (deel-)projecten naar Nexus. Wanneer de algemene instructies voor het inrichten van de Gradle omgeving zijn opgevolgd beschikt Gradle over voldoende rechten om dit te kunnen doen.
- ``gradlew :geoide-web-service:run``: voert de Geoide app applicatie uit als onderdeel van de huidige build. Afsluiten met Ctrl-C.
- ``gradlew --continuous :geoide-web:runPlayBinary``: voert de Play applicatie uit in continuous mode. Wanneer er een wijziging wordt gedaan in één van de sourcefiles of in één van de dependencies wordt de applicatie gecompileerd en geherstart. Stoppen met Ctrl-D gevolgd door Enter.
- ``gradle --refresh-dependencies build``: voert een build uit op het project waarbij de (SNAPSHOT-)dependencies worden bijgewerkt. Voer deze stap uit nadat er een nieuwe snapshot versie van Geoide-commons is gedeployed naar Nexus.

## Releasen

Er wordt nog niet voorzien in een automatische releaseprocedure, het versienummer van Geoide is voor handmatig releasen echter te bewerken door deze in de ``build.gradle`` op het hoofdniveau aan te passen. Zorg ook dat de juiste geoideCommonsVersion staat geconfigureerd. Verdere aanpassingen zijn niet nodig. Voer vervolgens het commando ``gradlew clean uploadArtifacts`` uit om de applicatie te deployen naar Nexus. SNAPSHOT versie worden in Nexus overschreven een release versie (zonder SNAPSHOT) kan maar één keer naar Nexus worden geschreven.
Bij een nieuwe (niet snapshot release) moet er handmatig in gitHub een nieuwe (release)tag gemaakt worden.

# Geoide vfp

Dit project wrapt alle componenten en maakt een build voor distributie. 

## Releasen

Er wordt nog niet voorzien in een automatische releaseprocedure, het versienummer van Geoide vfp is voor handmatig releasen echter te bewerken door deze in de ``build.gradle`` op het hoofdniveau aan te passen. Zorg ook dat de juiste geoide-web staat geconfigureerd. Bij conventie wordt hetzelfde versie nummer voor geoide-vfp als voor geoide-web aangehouden. Verdere aanpassingen zijn niet nodig. Voer vervolgens het commando ``gradlew clean build`` uit om de applicatie te bouwen. Er worden 3 zip files voor distributie gemaakt in de map geoide-vfp/build/distributions. Voor CRS en CA een zip file met default configuratie en een zipfile met de programmatuur. 