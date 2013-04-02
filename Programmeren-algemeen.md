# Programmeren algemeen

* [bugs voorkomen, defensief programmeren, presentatie van Bert Huijgen](https://docs.google.com/file/d/0B0A5h5CgE5j7VzhNSDl0UkhuYXM/edit?usp=sharing)
* http://www.infoq.com/presentations/Simple-Made-Easy (presentatie van een uur over de voordelen van mooie code)
* boek 'Clean Code' (meerdere exemplaren zwerven rond op de afdeling) geeft een niet-zo-kort maar wel krachtig overzicht van het hoe en wat van schone OO-code.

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
