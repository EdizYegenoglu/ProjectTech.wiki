Inhoud:
* [Betekenis](https://github.com/EdizYegenoglu/ProjectTech/wiki/Week-1:-Progressive-Enhancement-Findings#betekenis)
* [Waarom](https://github.com/EdizYegenoglu/ProjectTech/wiki/Week-1:-Progressive-Enhancement-Findings#waarom)
* [Bronnen](https://github.com/EdizYegenoglu/ProjectTech/wiki/Week-1:-Progressive-Enhancement-Findings#bronnen)
* [Samenvattingen H4, 13 & 14](https://github.com/EdizYegenoglu/ProjectTech/wiki/Week-1:-Progressive-Enhancement-Findings#Samenvatting)


***
### Betekenis:
Progressive enhancement is het starten met een steen vaste fundering en het toevoegen van verbeteringen wanneer je weet dat bepaalde bezoekende user agents de verbeterde versie aan kunnen.

### Waarom:
Bij het maken van een web applicatie wil je er normaal gesproken zeker van zijn dat de applicatie door zo veel mogelijk gebruikers mogelijk gebruikt kunnen worden.

Progressive enhancement helpt je om de applicatie te voor te bereiden als een functioneel systeem met de content als prioriteit, om ervoor te zorgen dat je een stabiele applicatie hebt die op elk apparaat en browser beschikbaar is.


### Bronnen
* Abati, A. (2019, October 11). A quick introduction to progressive enhancement. LogRocket Blog. https://blog.logrocket.com/a-quick-introduction-to-progressive-enhancement/
* Progressive Enhancement: What It Is, And How To Use It? (2009, April 22). Smashing Magazine. https://www.smashingmagazine.com/2009/04/progressive-enhancement-what-it-is-and-how-to-use-it/


### Samenvatting
**Hoofdstuk 4 Data Structures: Objects and Arrays**

Data structures bestaan uit: Numbers, Booleans, en Strings
_Objects_ zorgen ervoor dat je de benodigheden van data structuren kan groeperen om complexere structuren te maken.

Arrays: een data type dat opeenvolgende values opslaat. Het word geschreven als een lijst met values tussen haakjes en uit elkaar gehaald door komma's : [1, 2, 3] . De eerste index van een array is 0, niet 1. 
Om hier de 1 uit de lijst te halen gebruik je listOfNumbers[0].

bijna alle JS values hebben properties, null en undefined zijn uitzonderingen. Een property bij een van deze waarde geeft een error. 
de 2 technieken om toegang tot een property te krijgen zijn een . (dot) en vierkante haakjes [] 
Value.x en value[x] 
de punt geeft de echte naam weer 
de haakjes gebruik je om een waarde uit een array te halen, zoals de listofnumber[0] 1 is.

Properties die functies bevatten zijn in het algemeen ook wel methods van de value waar ze bij horen. 
2 methods om arrays te manipuleren: 
Push voegt een value toe aan het einde van de array
Pop doe het tegenovergestelde. 
voorbeeld:
let sequence = [1, 2, 3] 
sequence.push(5)
Console.log(sequence);
= [1, 2, 3, 4, 5]
Dit zijn ook traditionele termen voor operaties in een stack,
Een stack is dus een data structuur waarin je waarde kan pushen(toevoegen aan het eind) of poppen(weghalen aan het eind)

Om een object te maken gebruik je { }
properties waarvan de naam geen valide naam is moet tussen quotes “..”


**Hoofdstuk 13 JavaScript and the Browser**
Een network protocol beschrijft een stijl van communicatie over een netwerk. 
Bijvoorbeeld http is een protocol voor het ontvangen van benaamde bronnen, zoals een web pagina.
De meeste protocols zijn gebouwd op andere protocols.

Transmission control protocol (TCP) is een protocol om een probleem te adresseren . Een tcp connectie werkt zo: een computer is aan het wachten of aan het luisteren zodat de andere computer kan praten.
Een andere computer kan verbinding maken via het correcte port nummer. Zo een connectie is route waar bits doorheen kunnen gaan van de ene naar de andere computer.

Het web:
the world wide web is een set van protocols en formats die ons toestaan een website te bezoeken.
Elk document op het web is benoemd door een URL. Het eerste deel geeft het http protocol, daarna volgt de server, en als laatste de path dat het soort document doorgeeft.
Machines die dor het internet verbinden krijgen een IP address, die bestaan uit een reeks getallen. Maar ze gebruiken ook een domain name om een specifiek adres, dit is makkelijker op te zoeken.
Als je een url in de browser zoekt gaat de browser proberen het op te halen en te laten zien.

HTML:
Hypertext markup language, het document format dat door web pages gebruikt word. Het bevat tekst en tags om strucuur te geven aan de tekst, zoals links, paragraphs en headings.
De tags zien er zo uit <p> paragraph </P>
niet elke tag hoeft gesloten te worden.

Het document begint met <!doctype html> om de browser te vertellen dat het een moderne html is.
HTML documenten hebben een head en body.
Head: informatie OVER het document
Body: Het document zelf (wat zichtbaar is voor iedereen) 

**The document object model**


De data structuur die een browser gebruikt om een document te laten zien heeft de volgende vorm.
voor elke box is een object.  Dit word het DOM genoemd.
We noemen een data structure ook wel een boom. Met gebruik van JS kan je de dom beinvloeden. 
elke node heeft een parentNode property, die verwijst naar de node waar het deel van is, en ook een childNode property, die verwijst naar een array achtig object met de children.

om te navigeren kan je preperties zoals firstChild en lastChild gebruiken.
Finding elements:
Elke element node heeft een getElemtbytagname methode. Die pakt alle elementen met die tag name. Hij weergeeft ze als een array achtig object.

om een specifieke node te vinden kan je een ID of Class gebruiken.

Het document aanpassen:
Om een child node aan een element toe te voegen kan je AppendChild gebruiken, dievoegt het toe aan het eind van de lijst met children. instertBefore doet het zelfde maar dan als eerst.
Een node kan maar op 1 plek in het document bestaan.

De replaceChild methode is gebruikt om een node te vervangen voor een andere, hier heb je 2 nodes voor nodig.

Hoe een document gezien word kan worden beinvloed door styling, door het toevoegen van styles aan nodes en het samenvoegen van bepaalde nodes. Voorbeelden van style properties zijn color en display. JS kan elementen ook aan een style veranderen.










