# Programmeren algemeen

* [bugs voorkomen, defensief programmeren, presentatie van Bert Huijgen](https://docs.google.com/file/d/0B0A5h5CgE5j7TmJHS3dCVERkeUE/edit?usp=sharing)
* http://www.infoq.com/presentations/Simple-Made-Easy (presentatie van een uur over de voordelen van mooie code)
* boek 'Clean Code' (meerdere exemplaren zwerven rond op de afdeling) geeft een niet-zo-kort maar wel krachtig overzicht van het hoe en wat van schone OO-code.

## coding rules (samevatting van presentatie 'bugs voorkomen, defensief programmeren')
Fix af en toe wat potentiele bugs, zie [Jenkins findbugs](http://batman/job/SOM%20-%20master%20(findbugs)/) .

Schrijf geen gigantische oneliners, voorkomt hoofdpijn bij degenen die het niet zelf geschreven hebben.

Een class met 1 generic type (een generic class dus) is goed, 2 is ok, meer dan 2 is ongewenst. Dit is zelden nodig en de complexiteit van de class schiet de lucht in.

Een method doet maar 1 ding, maak methods niet onnodig lang.

Maak methods alleen public als dat ook de bedoeling is.

Als je code commit, zet er dan een zinnige omschrijving bij (dus geen 'fixes 12345', of 'bugfix').

Elke class, dus ook elke entity, moet een beschrijving hebben wat dat ding voorstelt.

Elke niet getter/setter public method moet een beschrijving hebben.

Als een method meer dan 1 boolean paramter heeft gebruik dan geen booleans maar enums.

Initialieer collections en maps gelijk bij de declaratie, dus oook als dit een class property is.

Als een parameter niet null mag zijn, geef hem dan de @Nonnull annotatie. 
Dit hoeft niet bij een collectie of map parameter want die mogen nooit null zijn (zie vorige regel).

Als een paramter de @Nonnull annotatie heeft, zorg er dan voor dat als je die method aanroepd dat die paramter nooit null is.

Als een method bepaalde dingen verwacht van parameters, check dit als eerste in de method, gebruik de Cobra Asserts methods (notEmpty(), notNull()).

Probeer er naar te streven dat entity properties niet null mogen zijn (nullable = false).

Probeer er naar te streven dat een method nooit null kan returnen.
Als een method een collectie of map returnt, mag deze nooit null zijn.
Alse een method een string returnt kan je bijna altijd beter een lege string dan null returnen.

Als een method null kan returnen geef de method dan de @CheckForNull annotatie.

Als een method de @CheckForNull annotatie heeft, check dan ook op null als je die method aanroept.

Doe niet:
If (getIets() != null)
	getIets().doeWat();
Maar wel:
Iets iets = getIets()
If (iets != null)
	iets.doeWat();

Voorkom invalid state: initialiseer alle class properties die niet null mogen zijn in de constructor.

Programmeer goed OO: laat een class geen property collection of map returnen, gebruik @RestrictedAccess(hasGetter = false).
Als het niet anders kan, dan bij voorkeur immutable.

Voorkom duplicate code: geen business logica in de view laag.
We streven naar een mooie business laag met een beperkt aantal manager classes. Welke dit zijn moet nog bepaald worden. 

## schone code

### commentaar
Op de volgende plaatsen is commentaar essentieel:
*    bij interfaces 
     wat moeten functies doen?
     hoe gaan ze om met bijzondere waarden?
*    bij code waar je diep/lang over hebt nagedacht 
     waarom moest dit zo? 
     waar moet iemand aan denken bij het wijzigen?
*    bij functies die langer zijn dan (ca) 30 regels 
     wat is de flow van wat er in die functie gebeurt?

### naamgeving
Een goede functie/klassenaam maakt duidelijk welke functionaliteit een functie/klasse heeft - zonder meer of minder functionaliteit te suggereren dan de functie/klasse daadwerkelijk heeft.
Als er geen naam is die die functionaliteit op die manier omschrijft, kun je door commentaar toe te voegen toch aangeven wat de functie/klasse doet.
Als je ontdekt dat een functie of klasse een slechte naam heeft (meestal doordat hij niet doet wat je verwacht), schroom dan niet om de naam te wijzigen of commentaar toe te voegen.

### organisatie code
De beste plaats voor functionaliteit is vaak in een bijbehorend object. Voor de meeste soorten standaardfunctionaliteit wordt er een duidelijke organisatie van objecten gebruikt (die ook wordt weerspiegeld in de klassenaam):
<table>
<tr><td>entiteiten</td><td>bijbehorende (Hibernate)DataAccessHelper & ZoekFilter</td></tr>
<tr><td>pagina's</td><td>Page (of)Panel<br>
- CustomDataPanel voor inhoud (tabel)<br>
- ZoekFilterPanel voor bijbehorend zoekfilter<br>
- (anders een eigen panel)<br>
</td></tr>
<tr><td>langere taken (qua code / tijd)<br>
- met meerdere entiteiten<br>
- met een enkele entiteit<br></td>
<td>in een Job en Jobrun<br>
in een aparte klasse (niet op de pagina)</td></tr>
<tr><td>controle van waarden</td><td>in een validator (als nested of aparte klasse)</td></tr>
</table>