**Handmatige release procedure crs-geoide **

Let erop dat bij alle maven commando's Eclipse gesloten is!

**Geoide-commons (incl geoide-viewer):**

1 Maak een nieuwe branch tbv release

2 update het versie nummer in alle pom files in het hoofd project op de command line:
	mvn versions:set -DnewVersion=<versie nummer zonder SNAPSHOT>

3 Test of geoide-commons nog build dmv:
	mvn clean test
	
4 update (handmatig) de versie nummers van de geoide-commons modules in het geoide-viewer project
	project/Common.scala

5 run mvn deploy om de build weg te schrijven naar Nexus (releasen gaat nog niet via Teamcity)

6 tag de branch (lokaal), push de tag naar git 

7 run achtereenvolgens in het project geoide-viewer:

	activator clean

	activator publishLocal (update de lokale ivy repository)

	activator publishM2 (update de lokale maven repository)


	
_**Geoide-web:**_

1 update (handmatig) het versie nummer in de build.sbt van het geoide-web project

2 update (handmatig) de geoideCommonsVersion variabel in:
	project/Common.scala

3 run achtereenvolgens:

	activator clean

	activator publishLocal (update de lokale ivy repository)

	activator publishM2 (update de lokale maven repository)			

4 commit de wijzigingen naar svn

5 maak in SVN handmatig een tag aan (eventueel later op hoofdproject niveau samen met geoide-web-services)

_**geoide-web-service:**_


1 update het versie nummer in alle pom files in het hoofd project(=geoide)op de command line:
	mvn versions:set -DnewVersion=<versie nummer zonder SNAPSHOT>

2 update handmatig de geoide-commons-version in de pom.xml

3 Test of geoide-web-service nog build dmv op het hoofd project:
	mvn clean install

4 commit de wijzigingen naar svn (ook de pom van het hoofdproject!) 
(deployment naar Nexus gebeurd automatisch)

5 maak in SVN handmatig een tag aan



_**Crs-geoide:**_

1 update het versie nummer in alle pom files in het hoofd project(=crs)op de command line:
	mvn versions:set -DnewVersion=<versie nummer zonder SNAPSHOT>

2 update (handmatig) de property geoide-web.version in de pom van het hoofdproject (=crs)

3 Test of crs-geoide nog build dmv:
	mvn clean install
NB: Wacht hiermee totdat TC klaar is en artifacts van eerdere stappen weggeschreven zijn naar Nexusdmv:
controleer of de juiste versie van onderliggende projecten zijn opgenomen in de deliverable (zip) 

4 commit de versie wijzigingen naar SVN (TC zal het project vervolgens automatisch gaan builden en wegschrijven naar Nexus)

5 maak in SVN handmatig een tag aan

************************************************************************

_**Geoide-commons (incl geoide-viewer):**_

1 in de lokale branch: update het versie nummer in alle pom files in het hoofd project op de command line:
	mvn versions:set -DnewVersion=<nieuw versie nummer met SNAPSHOT> 

2 Test of geoide-commons nog build dmv:
	mvn clean test

3 update (handmatig) de versie nummers van de geoide-commons modules in het geoide-viewer project
	project/Common.scala

4 Schrijf de nieuwe snapshot versie van het geoide-commons project weg naar nexus in het hoofd project op de command line: mvn deploy	

5 run achtereenvolgens:

	activator clean

	activator publishLocal (update de lokale ivy repository)

	activator publishM2 (update de lokale maven repository)

6 commit en push de branch naar git

7 maak een in git een pull request en merge de nieuwe snapshot versie in de master

_**Geoide-web:**_

1 update (handmatig) het versie nummer in de build.sbt van het geoide-web project (nieuwe versie met SNAPSHOT)

2 update (handmatig) de geoideCommonsVersion variabel in:
	project/Common.scala

3 run achtereenvolgens:
	
	activator clean

	activator publishLocal (update de lokale ivy repository)

	activator publishM2 (update de lokale maven repository)			

4 commit de wijzigingen naar svn

_**geoide-web-service:**_


1 update het versie nummer in alle pom files in het hoofd project(=geoide)op de command line:
	mvn versions:set -DnewVersion=<versie nummer met SNAPSHOT>

2 update handmatig de geoide-commons-version in de pom.xml

3 Test of geoide-web-service nog build dmv op het hoofd project:
	mvn clean install

4 commit de wijzigingen naar svn (ook de pom van het hoofdproject!) 
(deployment naar Nexus gebeurd automatisch)


_**Crs-geoide:**_

1 update het versie nummer in alle pom files in het hoofd project(=crs)op de command line:
	mvn versions:set -DnewVersion=<nieuw versie nummer met SNAPSHOT>

2 update handmatig de property geoide-web.version in de pom van het hoofdproject (=crs)

3 Test of crs-geoide nog build dmv:
	mvn clean install
	controleer of de juiste versie van onderliggende projecten zijn opgenomen in de deliverable (zip)

4 commit de versie wijzigingen naar SVN (TC zal het project vervolgens automatisch gaan builden en wegschrijven naar Nexus)
