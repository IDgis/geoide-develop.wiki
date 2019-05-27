Het Geoide applicatie landschap bevat een aantal repositories. Dit zijn:

- [Geoide5](#Geoide5)
    - [Geoide-commons](#Geoide5)
    - [Geoide-vfp](#Geoide-vfp)
- [Geoide-composer](#Geoide-composer)
- [Geoide-viewer](#Geoide-viewer) (nu nog ca-crs-app)
- [Ca-featureInfo-service](#Ca-featureInfo-service)


## Geoide5
Geoide5 is in eerste instantie opgezet als een viewer platform met een gelaagde structuur. De basis wordt gevormd door een generiek deel (geoide-commons) dat herbruikerbaar is bij het bouwen van verschillende viewer applicaties. In geoide-commons vindt je bijv model klassen voor kaart en lagen, services voor printen etc. De volgende laag is meer applicatie specifiek (geoide-web): bijvoorbeeld programmatuur voor verschillende knoppen in de viewer met bijbehorende functionaliteit. In eerste instantie was er nog een laag voorzien, die met name bedoeld was voor een viewer stijl (look and feel). Deze laag is nooit gerealiseerd. De architectuur voorziet in een server- en een client kant. Waarbij de server gebouwd is met java en de client met js/html. 
Bij de ontwikkeling van Geoide5 wordt gebruik gemaakt van het Play framework. 

### Geoide-vfp
Geoide-vfp is een 'wrapper' project om de Geoide5-viewer te laten werken binnen de de `CRS2` en `CA3` applicaties van Meulenkamp. De geoide-crs viewer draait binnen de VisualFoxPro desktop CRS2/CA3 applicatie in een browser (IE9) die is geïntegreerd in een formulier. Het verkeer van en naar de CRS2/CA3 formulieren verloopt via een speciaal daarvoor ontwikkelde JavaScript API.

Voor de geoide-vfp viewer wordt gebruik gemaakt van lagen en featuretypes uit een deegree installatie. 

Daarnaast voorziet Geoide-vfp ook in het aanmaken van een windows-service zodat en de viewer en deegree worden gestart.

Als laatste staat in deze repository ook de default configuratie voor deegree, de viewer en (bij gebrek aan een composer bij ca3) geoide-composer json output configuratie bestanden. 

> Bestaande CRS2 klanten zijn: Landschappen van Limburg, Brabant, Zeeland, Gelderland, Friesland en Groningen en Kroonddomeinen en Het Twickel

> Bestaande CA3 klanten zijn: diverse rentmeesters kantoren


## Geoide-composer
Geoide-Composer is een web applicatie waar kaarten voor viewers mee kunnen worden samengesteld. Het is dus een applicatie om de kaartinhoud van viewers te configureren. Deze kaarten bestaan uit lagen uit verschillende bestaande wms-services. Aan lagen kunnen ook wfs-featureTypes gekoppeld worden voor bijvoorbeeld zoeken of featureInfo aanvragen. De resulterende configuratie wordt door middel van een rest-api als json aangeboden.
Geoide-composer wordt door CRS2 klanten gebruikt en voor de Geoide-viewer (CA-webapp). Voor CA3 klanten wordt kaartconfiguratie in de vorm van json files in de installatieset meegeleverd.

## Geoide-viewer
De Geoide-viewer (repositorynaam is nu nog ca-crs-app) is ontwikkeld om de kaartlagen die beschikbaar zijn bij de CA3-gebruikers te ontsluiten op een tablet voor in het veld. De viewer maakt gebruik van de geoide-composer en leest daar zijn kaart configuratie uit. De viewer is daarom generiek en kan ook voor andere kaartlagen dan de CA/CRS kaartlagen gebruikt worden. Daarbij kun je denken aan het gebruik door omgevingsdiensten en gemeenten.
De viewer heeft een plugin structuur om extra functionaliteit toe te voegen. Een van deze plugins is de ca-featureInfo-service.

## Ca-featureInfo-service
Dit is een applicatie (web-service) die gebruikt wordt bij CA3 klanten om gegevens uit hun database beschikbaar te stellen via een api. De api levert de data in json formaat op. Deze json bevat ook opmaak, zodat een viewer weet hoe de data gepresenteerd moet worden.