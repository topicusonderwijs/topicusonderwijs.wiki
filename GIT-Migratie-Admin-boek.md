Deze pagina is voor documentatie van de migratie voor de admins die de migratie uitvoeren.

## SVN -> GIT conversie

Op de svn-onderwijs machine loopt een automatische synchronisatie van SVN naar GIT. Dit is een script dat elke minuut draait en alle SVN commits op de juiste GIT projecten doorvoert. Het resultaat van dit script staat in de directory:

    /mnt/svn/git/git-conversie/target/conversie

Deze geconverteerde projecten kan je ook overzetten naar github.

## Overzetten project

De volgende stappen moeten doorgelopen worden:

 1. creëer een **private** project op github onder het [topicusonderwijs account](https://github.com/organizations/topicusonderwijs/repositories/new)
    Dit kan met het onderstaande commando (substitueer de parameters met jouw gegevens):

        curl -u "USERNAME:PASSWORD" -X POST "https://api.github.com/orgs/topicusonderwijs/repos" -d "{\"name\":\"PROJECTNAME\",\"public\":false,\"team_id\":110175}"

 2. ken het team **builds** toe aan dit project

        curl -u "USERNAME:PASSWORD" -X PUT "https://api.github.com/teams/109908/repos/topicusonderwijs/PROJECTNAME" -d ""

 3. voeg op `svn-onderwijs.topicus.local` in de file `/root/github-projects.txt` het te converteren project toe
 4. Start het script `/root/github-sync.sh` **[optioneel]**

Indien je stap 2 niet uitvoert kan de import niet plaatsvinden. Stap 4 is optioneel, aangezien het script automatisch elke 10 minuten wordt gedraaid.

## Autorisatie structuur

Er zijn een aantal teams gedefinieerd:

 * builds: voor jenkins (automatisch taggen) en de automatische sync
 * prutsers: de normale medewerkers die enkel *pull* en *push* nodig hebben
 * überprutsers: de medewerkers die dingen echt kapot kunnen maken, en projecten moeten beheren
 * afstudeerders: de jonge honden die liever niet overal bij moeten kunnen

In principe gaan we geen project gebaseerde toegang vereisen: elke medewerker moet op elk project kunnen werken.