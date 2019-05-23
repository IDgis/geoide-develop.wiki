### Geoide 
1. [Algemeen](#algemeen)
1. [Architectuur](#Architectuur)
1. [Onderdelen](#Onderdelen)
    1. [Geoide5](https://github.com/IDgis/geoide5)
        1. [geoide-commons](https://github.com/IDgis/geoide-commons)
        1. [geoide](#geoide)
    1. [geoide-vfp](https://github.com/IDgis/geoide-vfp)
    1. [Geoide-composer](https://github.com/IDgis/geoide-composer)
    1. [CA-CRS-app](https://github.com/IDgis/gca-crs-app)
    1. [CA-FeatureInfo-service](https://github.com/IDgis/CA-featureInfo-service)
1. [Installeren]()
    1. [Docker]()
        1. [proxy-rijssen](https://github.com/IDgis/proxy-rijssen)
    1. [Windows]()
        1. [geoide-composer](https://github.com/IDgis/geoide-composer-deployment/wiki)
        1. [geoide-vfp](https://github.com/IDgis/geoide-vfp-deployment/wiki)
        1. [Ca-featureInfo-service](https://github.com/IDgis/CA-featureInfo-service-deployment/wiki)
    1. [[Windows test server]]
    1. [Docker test server](https://github.com/IDgis/proxy-rijssen)

# Architectuur
In het (verouderde) plaatje P:/Geoide5/ProjectInrichting/overzicht projecten.graphml staat een overzicht van de verschillende projecten in de oorspronkelijke opzet. De onderste laag in dit plaatje (CRS) is nooit gerealiseerd, bovendien zijn verschillende delen van de applicatie uit elkaar getrokken om de buildtijden in de hand te kunnen houden en om dependency-conflicten tussen play en deegree te omzeilen. Dit heeft tot gevolg gehad dat veel communicatie over een ingewikkeld Akka kanaal loopt. Om het ontwikkelen te vereenvoudigen is er een facade gebouwd geoide-remote genaamd. Zie voor een plaatje van de architectuur van deze oplossing: P:/Geoide5/remote api architecture.graphml

Het oorspronkelijk idee van Geoide5 was om onderdelen zoveel mogelijk herbruikbaar te maken. Het idee was om functionaliteit te ontwikkelen als onafhankelijke pijlers. Voorbeelden van pijlers zijn bijv. Search, Identify, Legend of Printen. Afhankelijk van de applicatie eisen konden de verschillende pijlers al dan niet worden meegenomen in een uitrol.  Dit pijler mechanisme heeft in sommige gevallen geleid tot ingewikkelde constructies. Zo wordt op een aantal plekken gebruik gemaakt van het java Traits mechanisme "Traits give you the ability to compose and share behaviour in a clean and reusable way." Zie verder https://opencredo.com/traits-java-8-default-methods/

In Github staat beschreven wat er nog verbetert zou kunnen worden tav geoide-commons
https://github.com/IDgis/CRS2-develop/wiki/Verbeterpunten-Geoide-commons. Met name punt 3 maakt het gehele project waarschijnlijk (weer) een stuk eenvoudiger.

Alle ontwerp documenten, plaatjes, en schattingen die in de loop van de tijd voor dit project gemaakt zijn te vinden in de map P:\Geoide5.
