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


# Geoide vfp

Dit project wrapt alle componenten en maakt een build voor distributie. 

## Releasen

Er wordt nog niet voorzien in een automatische releaseprocedure, het versienummer van Geoide vfp is voor handmatig releasen echter te bewerken door deze in de ``build.gradle`` op het hoofdniveau aan te passen. Zorg ook dat de juiste geoide-web staat geconfigureerd. Verdere aanpassingen zijn niet nodig. Voer vervolgens het commando ``gradlew clean build`` uit om de applicatie te bouwen. Er worden 3 zip files voor distributie gemaakt in de map geoide-vfp/build/distributions. Voor CRS en CA een zip file met default configuratie en een zipfile met de programmatuur. 