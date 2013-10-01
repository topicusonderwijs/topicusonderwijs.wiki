GIT migratie handboek
=====================

0. Inlezen
1. Github account opzetten
2. Gravatar aanmaken
3. Algemene instellingen
4. Project toekenning
5. Tools (Git, Eclipse)

Inlezen
-------

Op de github website zijn hele aardige documenten te vinden voor het
installeren van Git tools, en het aanmaken van een github account. Deze zijn beschikbaar in de volgende smaken:

 * [OS X](http://help.github.com/mac-set-up-git/)
 * [Linux](http://help.github.com/linux-set-up-git)
 * [Windows](http://help.github.com/win-set-up-git) Bij stap-7, kies je 'Checkout-as-is, Commit-as-is', zie ook hier onder.

Lees deze gidsen door voor je verder gaat in dit document (je hoeft niet
alledrie de gidsen door te lezen, enkel de voor jou relevante).

Lees **dit document** voor je daadwerkelijk allerlei stappen onderneemt.

Github account
--------------

Maak een github account aan en zorg dat je volledige topicus email adres (voornaam.achternaam@topicus.nl) gekoppeld is, bij voorkeur door hem op te geven als primair adres. Hiermee worden de commits die je doet aan je account gekoppeld.

Kies als gebruikersnaam iets dat bestaat uit je eigen naam (voornaam, achternaam of combinatie). Dit is namelijk wat mensen zien als je commit. Houd er rekening mee dat je slechts 1 (één) account rename mogelijkheid hebt. Houdt het in ieder geval professioneel. De kans is groot dat er een relatie gelegd kan worden tussen je gebruikersnaam en Topicus Onderwijs.

Meld je account aan bij Emond of/en Martijn zodat die je kunnen toevoegen aan de Topicus Onderwijs organisatie.

Gravatar
--------

Maak een [gravatar](http://gravatar.com) aan om deze (automatisch) aan je
github account te linken. Een gravatar is een foto of andere afbeelding voor
je online accounts. Deze dienst werkt op veel sociale netwerken, zoals
github, ohloh, dzone, etc. Ook hier geldt: houdt het netjes.

Algemene instellingen
---------------------

Voor het correct gebruik van git zijn een aantal instellingen noodzakelijk:

### Algemeen ###

Het volgende commando zorgt dat een pull standaard een rebase doet, in plaats van een merge. Dit voorkomt de zogenaamde 'diamonds' in de history van een project en sluit beter aan bij de manier waarop wij met git werken:

    git config --global branch.autosetuprebase always

Deze instelling kun je in EGit vinden onder Preferences > Team > Git > Configuration > tab User Settings.
Voeg hier met New Entry... hier een key/value pair toe. Key: branch.autosetuprebase en value: always.

Heb je al projecten gecloned voordat je deze optie gezet hebt, dan staat 'merge' als standaard operatie bij pull. Dit kun je per branch corrigeren met het volgende commando, in de directory van de repository:

    git config branch.<branchnaam>.rebase true

In EGit kun je dit vinden in de Git repository view, onder properties. Hier kan je met New Entry het key/value pair branch.branchnaam.rebase / true toevoegen. Als je een branchnaam hebt met puntjes erin dan kun je dit niet via EGit doen (die accepteert maar twee puntjes in de property name) dus dan moet je het via de (GitBash) commandline doen.

### Windows ###

Voer de volgende commando uit, anders heb je kans dat deze opties verkeerd staan, waardoor EGit EOLs verkeerd commit.

    git config --system --unset core.autocrlf
    git config --global --unset core.autocrlf

Project toekenning
------------------

In principe krijgt iedereen schrijfrechten op alle projecten. Afstudeerders
worden wel beperkt in hun toegangsrechten. Een beperkte groep heeft ook
administratieve rechten, en een nog beperktere groep eigenaarschap van de
organisatie. 

Als er een nieuw project wordt gemaakt, dan dient deze aan de [teams
toegewezen](https://github.com/organizations/topicusonderwijs/teams) te
worden zodat er aan gewerkt kan worden.

Tools (Git, Eclipse)
--------------------

De echte diehards (met een vengeance) leven vrij en gaan hard dood, maar
gebruiken ook de commandline tools van git. Natuurlijk zijn die niet te
pruimen als je een windows fanaat bent, even goed kan je het toch proberen.
Github geeft een aantal goede tips voor het installeren van de tools.

 * [OS X](http://help.github.com/mac-set-up-git/)
 * [Linux](http://help.github.com/linux-set-up-git)
 * [Windows](http://help.github.com/win-set-up-git)

### Eclipse gebruikers (Linux, Mac, Windows, HP-UX, whatever) ###

Voor Eclipse gebruiker is er een online [handleiding voor
EGit](http://wiki.eclipse.org/EGit/User_Guide) beschikbaar. Uit ervaring is
gebleken dat de nightly versie van EGit beter is dan de stable 1.1. Rond 15-12
zou 1.2 uit moeten komen, wellicht dat hier dan verandering in komt. 

EGit nightly is te installeren door http://download.eclipse.org/egit/updates-nightly toe te voegen als software update locatie en daarna EGit te installeren/updaten (zowel team provider als jgit installeren / aanvinken).

Controleer in het preferences->General->Network Connections->SSH2 menu of je SSH "home" directory verwijst naar de directory die door de SSH van Git gebruikt wordt. Onder windows betekent dit meestal dat je de standaard 'ssh' in moet veranderen in '.ssh'.

Als je een 'Auth fail' foutmelding krijgt, controlleer dan of je private key bij de SSH2 configuratie staat. Soms kan het nodig zijn om de GIT_SSH env var te laten wijzen naar je ssh binary.

**Snel clonen van onze interne mirror**

Onze svn-onderwijs server is heringericht als mirror van GitHub, en is aanzienlijk sneller. Je kunt hier echter niet naartoe pushen, dus kun je het alleen gebruiken om initieel van te clonen. Om bijvoorbeeld EduArte te clonen vanaf svn-onderwijs voor je de volgende commando's uit:

    git clone git://svn-onderwijs/github/eduarte.git
    cd eduarte
    git remote set-url origin git@github.com:topicusonderwijs/eduarte.git
    git fetch origin

**EGit workflow**

Heb je EGit geinstalleerd ga je naar de github pagina van je project waarop je de git:// URL ziet van je project. Met de flash-button erachter kan je de locatie kopieren (klikken in het URL veld en Control-C werkt natuurlijk ook voor de techneuten hier). In Eclipse open je het "Git Repository Exploring" perspective en kies je "Clone a Git repository". De URL's worden dan automatisch in het dialoogvenster ingevuld. De username in dit dialoogvenster moet "git" zijn, zonder password; gebruik dus niet je github-credentials. Hoewel je specifieke branches kan overnemen kan je ook gewoon alle branches klonen.

Bij "Local destination" is het handig de lokale directory _in_ je workspace te kiezen (bv. /Users/pietje/workspace/projectnaam). De Eclipse mensen hebben hier iets op tegen maar hun redenering is vrij discutabel.
Als het goed is wordt de Github repository nu gekloond naar je laptop en wordt de "master" (vergelijkbaar met SVN trunk) branch als werkkopie beschikbaar.

Na het clonen dien je de 'branch.master.rebase' configuratie optie op true te zetten. Dit doe via de properties van de repository (rechter muisknop). (zie https://bugs.eclipse.org/bugs/show_bug.cgi?id=345536 voor de reden)

Voer eerst "mvn" uit zonder argumenten om dependencies op te halen.
Hierna kun je  "mvn eclipse:eclipse" uitvoeren op je vers uitgecheckte project.

Hierna kan je de subprojecten importeren door in Eclipse File->Import / Git->Projects from Git te kiezen. Kies je repository (is er maar 1 als je deze documentatie nodig hebt) en Import existing projects. Je krijgt nu je modules te zien waarna een druk op "Finish" je een werkend project zou moeten opleveren.

Als je ook de 'root' folder van je project in Eclipse wilt hebben om bij een multi-module project de root pom te kunnen bewerken, doe je het volgende: ga naar File->New->Project en in de wizard kies je General->Project. Als project name geef je de foldernaam op van de git clone. Je hebt nu een Eclipse project voor de root folder van je project, helaas is het geen git project. Om dit te koppelen, klik je rechts op het project en kies Team->Share project. Hier kies je Git en zet op de volgende pagina het vinkje bij 'Use or create repository in parent folder or project'.

### Mac OS X gebruikers ###

Voor Mac gebruikers zijn er ongeveer 4 fatsoenlijke clients:

 * [Git Tower](http://git-tower.com) kost €49 maar is wel de meest cleane client
 * [Source Tree](http://www.sourcetreeapp.com/) gratis, en kan mercurial, subversion en git aan
 * [Github](http://mac.github.com/) gratis, goede integratie met github, behoorlijk basic
 * [GitX](http://gitx.frim.nl/) gratis, WYPFIWYG (what you pay for is what you get)
 * [Gitbox] (http://gitboxapp.com/) kost geld maar ziet er goed uit

Voor zover bekend, wordt de aanschaf van software niet vergoed.

### Windows gebruikers ###

Gebruik EGit.
Er is ook [Tortoise Git](http://code.google.com/p/tortoisegit/). Geen idee of het werkt.

### Linux gebruikers ###

Gebruik de commandline of de egit Eclipse plugin. Voor de KDE gebruikers is er
QGit en voor de Gnome gebruiker gitg of giggle. Van deze lijken QGit en giggle de beste.

### Release bouwers ###

Bouw je releases, dan kan je niet zonder commandline tools, dus installeren
die hap!!
