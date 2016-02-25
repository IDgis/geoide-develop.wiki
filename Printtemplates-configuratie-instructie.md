## Werkwijze

1) op de test-server inloggen:

test.crs2.nl

 De testversies van crs zijn vervolgens te openen via het bureaublad "Testversies CRS2" 

2) Aanpassingen aan de printtemplate files doen. (Op de server zijn Notepad++ en Paintnet (voor beeldbewerking) geïnstalleerd).

3) Service herstarten: service restarten via windows services geoide-crs-{naam Landschap}. 

4) Een 'afdeling' selecteren via de linker kant(kaart zoomt automatisch naar de betreffende selectie) en vervolgens de template printen. Als de afdeling eenmaal geselecteerd is hoeft bij een volgende controle slag (na herstart services) alleen de print vernieuwd te worden. 


## **Printemplate files en locatie**
Een printtemplate bestaat uit een mapje met de naam van het template, in dit mapje staan tenminste twee files 
* report.html en 
* report.less. 

Dit mapje staat op het in geoide geconfigureerde pad naar de printtemplates, bijvoorbeeld 

C:/geoide-crs-config-{naamlandschap}/templates/{templatenaam}. 

In de map templates moet zich ook een file grid.less bevinden die css oplevert ten behoeve van de grid lay-out van een template. De file report.html bevat de template html (grid lay-out) en report.less bevat specifieke template styling.

## **Report.html**
Voor de lay-out van printemplates wordt een zgn grid-layout gebruikt. 
De printpagina is hiervoor onderverdeeld in vakken van 12 rijen en 12 kolommen.


##**Lay-out aanpassen**

Een van de bestaande templates kan als basis dienen om de gewenste aanpassingen te doen. 

Dit is verder gewone html en css. Een deel van de inhoud zal echter ook velden bevatten die worden gevuld via de programmatuur. Dit kan als volgt worden gedaan:

### De kaart tonen

\<div class="block map outline1" data-scale-fixed=true data-border-width="0.3mm" data-viewerstate-id="main">\</div>


### Variabelen:
\<div class="block text" id="contractnr">Hier kan tekst \</div>

Het resultaat zal zijn "Hier kan tekst "en daarachter de bijbehorende waarde van het betreffende veld (in dit geval "contractnr")

Andere te gebruiken variabelen:

* Afdelings nummer printen:

\<div class="block text" id="objectnaam">Hier kan tekst \</div>

* Datum printen:

\<div class="block text" id="datum">Hier kan tekst \</div>

* Schaal printen:
\<div class="block text scale" id="main-scale-text" data-viewerstate-id="main">Hier kan tekst  \</div>

(lijst aanvullen)

## Verwijzing naar afbeeldingen

Plaatjes kunnen worden toegevoegd door gebruik te maken van relatieve paden. Om het hergebruik van de templates te vergemakkelijken hebben sommige plaatjes een generieke naam, waarbij de inhoud dus wel "landschap" specifiek kan zijn.

Dit zijn (in  ..\templates\)

* logo.png
* noordpijl.png


## Layout met stempel overlay
Om bijvoorbeeld een stempel over een kaart te kunnen tonen is de volgende werkwijze mogelijk:
* Zet de kaart in een grid layout met 12 rijen en 12 kolommen
* Maak een hierbuiten een grid layout voor het stempel (met bijv 4 rijen en 4 kolommen) en geef deze een aparte css class (bijv. overlay) mee in de col div
* Geef deze css class een negatieve margin-top en een positieve margin-left en een z-index van 5 mee zodat de stempel op de juiste plek bovenop de kaart wordt getoond.  