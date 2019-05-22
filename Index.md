## Geoide5 voor CRS2 en CA

1. [Algemeen](#algemeen)
1. [Architectuur](#Architectuur)
1. [Ontwikkel omgeving](#ontwikkel-omgeving)  
    1. [geoide-commons](#geoide-commons)
        1. [Opzetten ontwikkel omgeving](#opzetten-ontwikkel-omgeving)
        1. [Testen in ontwikkel-omgeving](#testen-in-ontwikkel-omgeving)
    1. [geoide](#geoide)
        1. [Opzetten ontwikkel omgeving](#opzetten-ontwikkel-omgeving-1)
        1. [Testen in ontwikkel-omgeving](#testen-in-ontwikkel-omgeving-1)
    1. [geoide-vfp](#geoide-vfp)
1. [Builden en releasen](#builden-en-releasen)
1. [CRS2 Testomgeving](#crs2-testomgeving)
1. [Installeren op productieomgeving](#installeren-op-productieomgeving)
1. [Printen met Geoide5](#printen-met-geoide5)



## Algemeen
Het Geoide applicatie landschap bevat een aantal repositories. Dit zijn:

- Geoide5
    - Geoide-commons
    - (Geoide-web*)
    - (Geoide-web-service*)
- Geoide-composer
- Geoide-vfp
- Geoide-viewer (nu nog ca-crs-app)

\* Het is onduidelijk of deze twee repositories nog wel nodig zijn. Het lijkt erop dat deze beide zijn samengevoegd in Geoide5.

## Geoide5
Geoide5 is in eerste instantie opgezet als een viewer platform met een gelaagde structuur. De basis wordt gevormd door een generiek deel (geoide-commons) dat herbruikerbaar is bij het bouwen van verschillende viewer applicaties. In geoide-commons vindt je bijv model klassen voor kaart en lagen, services voor printen etc. De volgende laag is meer applicatie specifiek (geoide-web): bijvoorbeeld programmatuur voor verschillende knoppen in de viewer met bijbehorende functionaliteit. In eerste instantie was er nog een laag voorzien, die met name bedoeld was voor een viewer stijl (look and feel). Deze laag is nooit gerealiseerd. De architectuur voorziet in een server- en een client kant. Waarbij de server gebouwd is met java en de client met js/html. 
Bij de ontwikkeling van Geoide5 wordt gebruik gemaakt van het Play framework. 

## Geoide-composer
Geoide-Composer is een web applicatie waar kaarten kunnen worden samengesteld. Deze kaarten bestaan dan weer uit lagen uit verschillende bestaande wms-services. Aan lagen kunnen ook wfs-featureTypes gekoppeld worden voor bijvoorbeeld zoeken of featureInfo aanvragen. De resulterende configuratie wordt door middel van een rest-api als json aangeboden.
Geoide-composer wordt door CRS2 klanten gebruikt. Voor CA3 klanten wordt kaartconfiguratie in de vorm van json files in de installatieset meegeleverd.

## Geoide-vfp
Geoide-vfp is een 'wrapper' project om de Geoide5-viewer te laten werken binnen de de `CRS2` en `CA3` applicaties van Meulenkamp. De geoide-crs viewer draait binnen de VisualFoxPro desktop CRS2/CA3 applicatie in een browser (IE9) die is geïntegreerd in een formulier. Het verkeer van en naar de CRS2/CA3 formulieren verloopt via een speciaal daarvoor ontwikkelde API.

Voor de geoide-crs viewer wordt gebruik gemaakt van lagen en featuretypes uit een aangepaste deegree installatie. 

Daarnaast voorziet Geoide-vfp ook in het aanmaken van een windows-service zodat en de viewer en deegree worden gestart.

Als laatste staat in deze repository ook de default configuratie voor deegree, de viewer en (bij gebrek aan een composer bij ca3) geoide-composer json output configuratie bestanden. 

> Bestaande CRS2 klanten zijn: Landschapen van Limburg, Brabant, Zeeland, Gelderland, Friesland en Groningen

> Bestaande CA3 klanten zijn: diverse rentmeesters kantoren



## Architectuur
In het (verouderde) plaatje P:/Geoide5/ProjectInrichting/overzicht projecten.graphml staat een overzicht van de verschillende projecten in de oorspronkelijke opzet. De onderste laag in dit plaatje (CRS) is nooit gerealiseerd, bovendien zijn verschillende delen van de applicatie uit elkaar getrokken om de buildtijden in de hand te kunnen houden en om dependency-conflicten tussen play en deegree te omzeilen. Dit heeft tot gevolg gehad dat veel communicatie over een ingewikkeld Akka kanaal loopt. Om het ontwikkelen te vereenvoudigen is er een facade gebouwd geoide-remote genaamd. Zie voor een plaatje van de architectuur van deze oplossing: P:/Geoide5/remote api architecture.graphml

Het oorspronkelijk idee van Geoide5 was om onderdelen zoveel mogelijk herbruikbaar te maken. Het idee was om functionaliteit te ontwikkelen als onafhankelijke pijlers. Voorbeelden van pijlers zijn bijv. Search, Identify, Legend of Printen. Afhankelijk van de applicatie eisen konden de verschillende pijlers al dan niet worden meegenomen in een uitrol.  Dit pijler mechanisme heeft in sommige gevallen geleid tot ingewikkelde constructies. Zo wordt op een aantal plekken gebruik gemaakt van het java Traits mechanisme "Traits give you the ability to compose and share behaviour in a clean and reusable way." Zie verder https://opencredo.com/traits-java-8-default-methods/

In Github staat beschreven wat er nog verbetert zou kunnen worden tav geoide-commons
https://github.com/IDgis/CRS2-develop/wiki/Verbeterpunten-Geoide-commons. Met name punt 3 maakt het gehele project waarschijnlijk (weer) een stuk eenvoudiger.

Alle ontwerp documenten, plaatjes, en schattingen die in de loop van de tijd voor dit project gemaakt zijn te vinden in de map P:\Geoide5.

## Ontwikkel omgeving 
Geoide wordt ontwikkeld met:
* java8, akka v2.3 en play v2.4 
* js met dojo v1.10
(Omdat de dojo webjar nogal groot is, is er tbv geoide een subset van dojo als webjar gedeployed (nl.idgis.webjars:dojo-base:1.10.0-1)
* html5, css2, less, bootstrap en font-awesome
* ol3

Voor het builden van de projecten wordt de gradle plugin gebruikt:
com.github.houbie:lesscss-gradle-plugin:1.0.3-less-1.7.0

`Geoide5` wordt ontwikkeld in 4 aparte projecten, met elk eigen gitHub repositories: 
(Edit Michiel: Is dit nog zo? 'Geoide-web' en 'geoide-web-service' lijken te zijn samengevoegd in 'geoide5' https://github.com/IDgis/geoide5)
* `geoide-commons` https://github.com/IDgis/geoide-commons
* `geoide-web` https://github.com/IDgis/geoide-web
* `geoide-web-service` https://github.com/IDgis/geoide-web-service
* `geoide-vfp` https://github.com/IDgis/geoide-vfp

De trunk van geoide-web, geoide-web-service en geoide-vfp zijn van een svn repository naar github gemigreerd. (Oude) tags en branches zijn nog terug te vinden in svn ('repos.idgis.eu/cosurvey')

De issues van deze drie projecten worden bijgehouden in een gezamenlijk waffle board:
https://waffle.io/idgis/geoide-commons

(technische)Issues van de CRS2/CA applicatie worden verzameld in een GitHub repositorie:
https://github.com/IDgis/CRS2-develop

### geoide-commons

Het geoide-commons project bestaat uit play modules en aantal pure java modules:

`play modules:`
* geoide-core
* geoide-mapview
* geoide-print-service
* geoide-toc
* geoide-viewer

`pure java modules:`
* geoide-config
* geoide-document-cache
* geoide-domain
* geoide-http-client
* geoide-layer
* geoide-main
* geoide-map
* geoide-ogc-client
* geoide-print
* geoide-remote
* geoide-service
* geoide-util

#### Opzetten ontwikkel omgeving
Check de master branch uit vanuit gitHub in de lokale IDE (bijv Eclipse). Zie verder 
[[Build- en releaseinstructies]] om het project te kunnen builden

#### Testen in ontwikkel-omgeving

De geoide-viewer module is bedoeld om nieuwe geoide-commons functionaliteit in een simpele viewer te kunnen testen. 
Om de viewer te kunnen starten moet er een geoide-server actief zijn. Voor het starten van de service is een gradle project gemaakt: `geoide-app`
Het commando “gradlew :geoide-app:run” start een geoide-service met de configuratie uit application.conf

In application.conf moet worden verwezen naar kaart- en layer- en servicesconfiguratie. Ofwel als een map op de harde schijf, ofwel als url verwijzigen naar een draaiende GeoideComposer instantie.

De viewer kan vervolgens gestart worden met:
> gradlew --continuous :geoide-viewer:runPlayBinary

### geoide

Het Geoide project bestaat uit 1 play project (de viewer voor CRS2/CA). 
Het project bevat:
* een API klasse 
* Code om de viewer te laten werken in Visual Foxpro
* Code voor het aansturen van CRS lagen (zetten van selecties, filtering, labels etc)

`js voor:`
* FeatureInfo
* Zoekresultaten
* TOC
* tools (knoppen in knoppenbalk)

`verder:`
* html/style 
* Viewer Controller voor opstarten Geoide viewer met of zonder test formulier
* routes voor de geoide viewer incl routes uit commons projecten ( mapView, core, printService) 

#### Opzetten ontwikkel omgeving

Check de master branch uit vanuit gitHub in de lokale IDE (bijv Eclipse). Zie verder 
[[Build- en releaseinstructies]] om het project te kunnen builden

#### Testen in ontwikkel omgeving

Om de CRS2viewer te kunnen starten moet er een geoide-server actief zijn. Voor het starten van de service is een gradle project gemaakt: `geoide-web`

Het commando “gradlew :geoide-web-service:run” start een geoide-service met de configuratie uit application.conf. Dit project bevat ook een aantal java klassen die specifieke CRS2 functionaliteit aan de geoide-server toevoegen:
* CoSurveySQLLayerType.java
* TOCCoSurveySQLLayerTypeTrait.java

In application.conf moet worden verwezen naar kaart- en layer- en servicesconfiguratie. Ofwel als een map op de harde schijf, ofwel als url verwijzigen naar een draaiende GeoideComposer instantie.

De viewer kan vervolgens gestart worden met:
> gradlew --continuous :geoide-web:runPlayBinary --stacktrace

### geoide-vfp

Wrapper project voor het maken van distributies voor CRS2 en CA. Recentelijk is er aan dit project niets meer ontwikkeld.

Het project valt uiteen in de volgende onderdelen:
* crs-deegree
* geoide-vfp

Check de master branch uit vanuit gitHub in de lokale IDE (bijv Eclipse). Zie verder 
[[Build- en releaseinstructies]] om het project te kunnen builden.

crs-deegree bevat code om deegree uit te breiden met een zogenaamde crs-sql-featurestore. Dit is een dynamische sql feature store die kan worden geparametriseerd met een query en een envelope.

geoide-vfp bevat:
* een java main voor het initialiseren van geoide-crs
* default configuratie voor crs/ca
* wrapper voor windows om geoide-crs als windows service te kunnen draaien

### Geoide-composer (Geoide-Composer)
Geoide-composer is gebouwd met meteorjs. Naast de geoide-composer GitHub repositorie is er een repositorie voor de deployment van geoide-composer .
* `Geoide-Composer` https://github.com/IDgis/geoide-composer 
* `Geoide-Composer-deployment` https://github.com/IDgis/geoide-composer-deployment

De GeoideComposer issues worden bijgehouden in een waffle board:
https://waffle.io/IDgis/geoide-admin

## Builden en releasen
Voor het builden van de Geoide5, geoide en geoide-vfp projecten wordt gebruik gemaakt van gradle. 
Zie [[Build- en releaseinstructies]]


## CRS2 Testomgeving
Voor het testen en demonstreren van geoide-crs en geoide-ca is een testserver ingericht (test.crs2.nl)
Zie [[inrichting crs test server]] voor meer details

## Installeren op productieomgeving
Voor installatie bij een klant zie de [wiki](https://github.com/IDgis/geoide-vfp-deployment/wiki/Installatie-Geoide-vfp) van het geoide-vfp-deployment repository

## Printen met Geoide5
Zie P:\Geoide5\Printen\geoidePrintTO.odt voor een Technisch Ontwerp. Niet alle functionaliteit die in dit document wordt beschreven is gerealiseerd, zoals het printen van FeatureInfo of een Legenda werkt nog niet.

Voor het printen met Geoide5 worden html templates gebruikt. Voor een instructie voor het maken van de templates zie:
[[Printtemplates configuratie instructie]]


