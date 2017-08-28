## Geoide5 voor CRS2 en CA

## Algemeen
`Geoide5` is in eerste instantie opgezet als een viewer platform met een gelaagde structuur. De basis wordt gevormd door een generiek deel (geoide-commons) dat herbruikerbaar is bij het bouwen van verschillende viewer applicaties. In geoide-commons vindt je bijv model klassen voor kaart en lagen, services voor printen etc. De volgende laag is meer applicatie specifiek (geoide-web): bijvoorbeeld programmatuur voor verschillende knoppen in de viewer met bijbehorende functionaliteit. In eerste instantie was er nog een laag voorzien, die met name bedoeld was voor het stylen van de viewer. Deze laag is nooit gerealiseerd. De architectuur voorziet in een server- en een client kant. Waarbij de server gebouwd is met java en de client met js/html. 
Bij de ontwikkeling van Geoide5 wordt gebruik gemaakt van het Play framework. 

Geoide5 wordt momenteel alleen gebruikt voor de `CRS2 en CA3` applicaties van Meulenkamp. De geoide-crs viewer draait binnen een VisualFoxpro desktop applicatie in een browser (IE9) die is geïntegreerd in een formulier. Het verkeer van en naar de CRS2/CA3 formulieren verloopt via een speciaal daarvoor ontwikkelde API.

Voor de geoide-crs viewer wordt gebruik gemaakt van lagen en featuretypes uit een aangepaste deegree installatie. 

Voor het configureren van kaarten voor de viewer is een meteor applicatie `GeoideComposer` (geoide-admin) ontwikkeld. Deze GeoideComposer wordt door CRS2 klanten gebruikt. Voor CA3 klanten wordt kaartconfiguratie in de vorm van json files in de installatieset meegeleverd.

> Bestaande CRS2 klanten zijn: Landschapen van Limburg, Brabant, Zeeland, Gelderland, Friesland en Groningen

> Bestaande CA3 klanten zijn: diverse rentmeesters kantoren

In Github staat beschreven wat er nog verbetert zou kunnen worden tav geoide-commons
https://github.com/IDgis/CRS2-develop/wiki/Verbeterpunten-Geoide-commons. Met name punt 3 maakt het gehele project waarschijnlijk (weer) een stuk eenvoudiger.

Alle ontwerp documenten, plaatjes, en schattingen die in de loop van de tijd voor dit project gemaakt zijn te vinden in de map P:/Geoide5.

## Architectuur
In het (verouderde) plaatje P:/Geoide5/ProjectInrichting/overzicht projecten.graphml staat een overzicht van de verschillende projecten in de oorspronkelijke opzet. De onderste laag in dit plaatje (CRS) is nooit gerealiseerd, bovendien zijn verschillende delen van de applicatie uit elkaar getrokken om de buildtijden in de hand te kunnen houden en om dependency-conflicten tussen play en deegree te omzeilen. Dit heeft tot gevolg gehad dat veel communicatie over een ingewikkeld Akka kanaal loopt. Om het ontwikkelen te vereenvoudigen is er een facade gebouwd geoide-remote genaamd. Zie voor een plaatje van de architectuur van deze oplossing: P:/Geoide5/remote api architecture.graphml

Het oorspronkelijk idee van Geoide5 was om onderdelen zoveel mogelijk herbruikbaar te maken. Het idee was om functionaliteit te ontwikkelen als onafhankelijke pijlers. Voorbeelden van pijlers zijn bijv. Search, Identify, Legend of Printen. Afhankelijk van de applicatie eisen konden de verschillende pijlers al dan niet worden meegenomen in een uitrol.  Dit pijler mechanisme heeft in sommige gevallen geleid tot ingewikkelde constructies. Zo wordt op een aantal plekken gebruik gemaakt van het java Traits mechanisme "Traits give you the ability to compose and share behaviour in a clean and reusable way." Zie verder https://opencredo.com/traits-java-8-default-methods/

## Ontwikkel omgeving 
### Geoide5
Geoide5 wordt ontwikkeld in 3 aparte projecten, met elk een eigen gitHub/SVN repositorie:
* `geoide-commons` https://github.com/IDgis/geoide-commons
* `geoide` repos.idgis.eu/cosurvey/geoide
* `geoide-vfp` repos.idgis.eu/cosurvey/geoide-vfp
 
De issues van deze drie projecten worden bijgehouden in een gezamenlijk waffle board:
https://waffle.io/idgis/geoide-commons

Voor (technische)Issues van de CRS2/CA applicatie worden verzameld in een GitHub repositorie:
https://github.com/IDgis/CRS2-develop

_**geoide-commons**_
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

De geoide-viewer module is bedoeld om nieuwe geoide-commons functionaliteit in een simpele viewer te kunnen testen. 
Om de viewer te kunnen starten moet er een geoide-server actief zijn. Voor het starten van de service is een gradle project gemaakt: `geoide-app `

Het commando “gradlew :geoide-app:run” start een geoide-service met de configuratie uit application.conf

In application.conf moet worden verwezen naar kaart- en layer- en servicesconfiguratie. Ofwel als een map op de harde schijf, ofwel als url verwijzigen naar een draaiende GeoideComposer instantie.

De viewer kan vervolgens gestart worden met:
> gradlew --continuous :geoide-viewer:runPlayBinary

### Geoide-admin (GeoideComposer)
Geoide-admin is gebouwd met meteorjs. Naast de geoide-admin GitHub repositorie is er een repositorie voor de deployment van geoide-admin.
* `GeoideComposer` https://github.com/IDgis/geoide-admin
* deployment https://github.com/IDgis/geoide-admin-deployment

De GeoideComposer issues worden bijgehouden in een waffle board:
https://waffle.io/IDgis/geoide-admin

## Builden en releasen
### Geoide5
Voor het builden van de Geoide5 projecten wordt gebruik gemaakt van gradle. Zie hiervoor
https://github.com/IDgis/CRS2-develop/wiki/Gradle-buildinstructies.

## Wrappen 

## Printen met Geoide5
