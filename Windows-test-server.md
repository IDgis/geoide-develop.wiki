Op de test server zijn de volgende omgevingen ingericht:

> crs-geoide-limburg:9000:2552:2553:8081:LIMBURG

Omgeving bedoeld voor geoide-crs2 demo/test door Meulenkamp

> crs-geoide-test:9001:2568:2569:8090:variabel

Omgeving bedoeld voor geoide test door IDgis

> geoide-ca-demo:9081:2775:2576:8092:CA3DEMO

Omgeving bedoeld voor geoide-ca demo/test door Meulenkamp

> geoide-web:9003:2572:2573:nvt:nvt

Omgeving bedoeld voor geoide demo door IDgis (niet VFP versie)

*)app naam :http poort:play Akka poort:service Akka poort:deegree poort:dbnaam

limburg omgeving werkt met een GeoideComposer op localhost:3030

test omgeving werkt met een Geoide-Composer op localhost:3050

ca omgeving werkt met configuratie uit de map C:/geoide-ca-demo-config

geoide-web omgeving werkt met een Geoide-Composer op localhost:3060

De geoide web omgeving is van buiten te benaderen met http://viewer-demo.geoide.nl/geoide/demo-ozhz-publiek-ev (laatste deel url is de kaartnaam) en http://composer-demo.geoide.nl/

Voor de Geoide-composer omgevingen is op de test server een speciale gebruiker (ComposerMeteor) aangemaakt waarbinnen meteor en mongo-db zijn geïnstalleerd en een drietal composer instanties.

