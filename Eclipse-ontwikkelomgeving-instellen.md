# Cobra in Action heeft de canonieke beschrijving

Je kan beter de instructies volgen uit [Cobra in Action](http://cobra-in-action.topicusonderwijs.nl/#_software_installeren)

De instructies hieronder kan je volgen maar Cobra in Action is bedoeld voor 

## De oude stappen

De volgende stappen kun je te volgen om een werkende eclipse workspace te krijgen:

### 0. Zorg dat je Oracle JDK8 geïnstalleerd hebt
* Download van <http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html>

### 1. Download 'Eclipse IDE for Java Developers' (Luna)
Eclipse JEE blijkt trager te zijn dan de standaard editie. Echter met de standaard editie en enkele plug-ins kom je er ook.
* Bij vragen om restart altijd doen!
* Tip connect met een (nieuwe) lege workspace en switch naar je bestaande workspace na het installeren van alle plugins.
* Download van <https://www.eclipse.org/downloads/packages/eclipse-ide-java-developers/lunasr2>, aan de rechterkant kies je bovenaan jouw OS versie.

### 2. Pas je eclipse.ini aan
Pas de eclipse.ini aan zodat je voldoende geheugen hebt.
* Ga naar jouw eclipse.ini (in de eclipse directory, op OSX in Eclipse.app/Contents/MacOS)
* Open de file in een editor en vervang de -Xms en -Xmx parameters door:

`-XX:+AggressiveOpts -XX:+DoEscapeAnalysis -XX:+UseCompressedOops -XX:+UseBiasedLocking -XX:+OptimizeStringConcat -XX:-DontCompileHugeMethods -XX:+UnlockExperimentalVMOptions -XX:+UseFastAccessorMethods -XX:+UseG1GC -XX:MaxGCPauseMillis=100 -XX:-PrintGC -XX:-PrintGCDetails -XX:-PrintGCTimeStamps -XX:MaxPermSize=512m -XX:G1ReservePercent=25 -Xms2g -Xmx3g`

### 3. Start eclipse op en kies workspace locatie

### 4. Importeer plugins via profile
* Download het volgende bestand:
https://raw.githubusercontent.com/topicusonderwijs/topicusonderwijs/master/eclipse/eclipse-luna.p2f
* Ga naar File > Import > Install > Install Software Items From File.
* Kies voor All items en latest versions en Next Next Finish door de wizard.
* Herstart na het installeren.
Als je JRebel gebruikt (als je dit niet zeker weet dan gebruik je het niet!) moet je deze 3 stappen nogmaals herhalen met het volgende bestand:
https://raw.githubusercontent.com/topicusonderwijs/topicusonderwijs/master/eclipse/eclipse-luna-jrebel.p2f

### 5. Installeer unlimited strength security policy

* Download de policy files van http://www.oracle.com/technetwork/java/javase/downloads/jce8-download-2133166.html
* kopieer de twee files naar de JRE die Eclipse gebruikt, onder `jre/lib/security` (of zie de README van de policy files; NB als je later een nieuwe JDK downloadt, deze files hier ook heen kopiëren)

### 6. Fine-tunen validators
Validator zijn mooi, maar kunnen standaard tijdens de build uit staan.
**Als eclipse crasht tijdens het uitzetten van Validation:** gebruik de rechtermuisknop op het vinkje en klik op build i.p.v. het vinkje te togglen ([bug report](https://bugs.eclipse.org/bugs/show_bug.cgi?id=412826)).  
Ga naar Window > Preferences > Validation en vink de volgende validators uit (onder de Build kolom):
* Web (2.2-2.4) Validator
* WSDL Validator
* XML Schema Validator
* XML Validator
* XSL Validator
* Mogelijke optimalisatie: zet je automatische refresh en build even uit (Window > Preferences > General > Workspace : vink alles uit, zet het weer aan na stap7).

### 7. Importeer Maven project
* Haal het project van GitHub: git clone git@github.com:topicusonderwijs/{projectnaam}.git
* File > Import... > Maven > Existing Maven Projects
* Browse.. naar je geclonede project folder
* Next >
* Nu worden een aantal m2e connectors aangeboden, installeer deze zoals voorgesteld
* Mogelijk wordt gevraagd op Eclipse te restarten, doe dit nog niet
* Selecteer automatically bij Annotation Processing
* Start nu Eclipse opnieuw op.
* Bij het opstarten worden alle projecten eerst geupdate met de Maven plugin, dit kan even duren
* Daarna wordt de workspace gebuild, dit duurt ook weer even


### 8. Bij problemen
Als bovenstaand recept niet werkt, probeer eerst
'mvn install -DskipTests'

Als je errors krijgt met iets over @WebService dan kan je onder projecten (rechter muis) > Properties > Java Compiler > Annotation Processing het vinkje bij 'Enable annotation processing' uitzetten.

Als het dan nog niet werkt, pas dan na het werkend maken deze pagina aan, bedankt! En Happy coding!