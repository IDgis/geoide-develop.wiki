## Geoide5 voor CRS2 en CA

## Algemeen
`Geoide5` is in eerste instantie opgezet als een viewer platform met een gelaagde structuur. De basis wordt gevormd door een generiek deel (geoide-commons) dat herbruikerbaar is bij het bouwen van verschillende viewer applicaties. In geoide-commons vindt je bijv model klassen voor kaart en lagen, services voor printen etc. De volgende laag is meer applicatie specifiek (geoide-web): bijvoorbeeld programmatuur voor verschillende knoppen in de viewer met bijbehorende functionaliteit. In eerste instantie was er nog een laag voorzien, die met name bedoeld was voor het stylen van de viewer. Deze laag is nooit gerealiseerd. De architectuur voorziet in een server- en een client kant. Waarbij de server gebouwd is met java en de client met js/html.
Bij de ontwikkeling van Geoide5 wordt gebruik gemaakt van het Play framework. 

Geoide5 wordt momenteel alleen gebruikt voor de `CRS2 en CA3` applicaties van Meulenkamp. De geoide-crs viewer draait binnen een VisualFoxpro desktop applicatie in een browser (IE9) die is geïntegreerd in een formulier. Het verkeer van en naar de CRS2/CA3 formulieren verloopt via een speciaal daarvoor ontwikkelde API.

Voor de geoide-crs viewer wordt gebruik gemaakt van lagen en featuretypes uit een aangepaste deegree installatie. 

Voor het configureren van kaarten voor de viewer is een meteor applicatie `GeoideComposer` (geoide-admin) ontwikkeld. Deze GeoideComposer wordt door CRS2 klanten gebruikt. Voor CA3 wordt kaartconfiguratie in de vorm van json files in de installatieset meegeleverd.

> Bestaande CRS2 klanten zijn: Landschapen van Limburg, Brabant, Zeeland, Gelderland, Friesland en Groningen

> Bestaande CA3 klanten zijn: diverse rentmeesters kantoren


## Architectuur

## Ontwikkel omgeving 

## Builden en releasen

## Wrappen 

## Printen met Geoide5
