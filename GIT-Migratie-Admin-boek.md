Deze pagina is voor documentatie van de migratie voor de admins die de migratie uitvoeren.

## SVN -> GIT conversie

Op de svn-onderwijs machine loopt een automatische synchronisatie van SVN naar GIT. Dit is een script dat elke minuut draait en alle SVN commits op de juiste GIT projecten doorvoert. Het resultaat van dit script staat in de directory:

    /mnt/svn/git/git-conversie/target/conversie

Deze geconverteerde projecten kan je ook overzetten naar github.

## Overzetten project

Voer het script `migrate-project.sh` in de root home directory uit. Dit script vraagt naar welk project je wilt migreren, en of het project moet blijven syncen met SVN en om je username/password van github. 

Het script creëert het project op github, voegt het toe aan de juiste teams en voert de eerste synchronisatie uit. Daarna wordt het project toegevoegd aan de lijsten van gemigreerde projecten.

    [root@sensei ~]# ./migrate-project.sh 
    De lijst van nog niet geconverteerde projecten:
    
    12arte-schermen	5minping	alluris-schermen	atvo-mobile	atvo-ouders	atvo-rooster	based	basispoort
    bloemendal	brinwebservice	cursus	daft	dashboard-config	dumpmanager	eldlib	elferink
    facturatielib	freemarker	grimstad	heet	hoeve	htmlprintprogram	ibgverzuimloket	iris
    irisincidentkoppeling	iris-mobile	jasperservlet	jjdijkstra	kirchjunger	kneijnsberg	kool	kvgo
    leertaken	limburg	lovink	maverick	mobieletoetsing	mobielewebserviceskoppeling	not	onderwijsbrug
    openid4java	ottenhof	papegaaij	passepartout	pgn-scan	pgn-scan-conformiteit	pgn-scan-webservice-stub	presto-koppeling
    proeftuin	profit-webservices	prosco	prosco-reportal	requestlog-parser	roelofswaard	rummler	rvc
    schulenburg	somi-app	soundscape	steenbeeke	taalintensief	takeiteasy	thema2	tip
    tmverwijzer	topicus-parent	topicuswebsite	tripleapoc	twilight	unconverted	vandenbrink	veenstra
    vsv-webservices	wicket-calendar	wicket-jquery	wicket-openid	wicket-planning	wiquery	wsns	zienvo
    zorgplatform	zorgplatform-schermen	 
     
    Welke wil je overzetten? kvgo
    Wil je deze automatisch laten syncen? [leeg = ja] ja
    Wat is jouw github gebruikernaam? dashorst
    Wat is jouw github password? 

De bestanden die relevant zijn na het script gedraaid heeft:

 * `github-projects.txt` bestand met projecten die gesynced moeten worden
 * `github-unsynced.txt` bestand met projecten die **niet** gesynced moeten worden

## Autorisatie structuur

Er zijn een aantal teams gedefinieerd:

 * builds: voor jenkins (automatisch taggen) en de automatische sync
 * prutsers: de normale medewerkers die enkel *pull* en *push* nodig hebben
 * überprutsers: de medewerkers die dingen echt kapot kunnen maken, en projecten moeten beheren
 * afstudeerders: de jonge honden die liever niet overal bij moeten kunnen

In principe gaan we geen project gebaseerde toegang vereisen: elke medewerker moet op elk project kunnen werken.