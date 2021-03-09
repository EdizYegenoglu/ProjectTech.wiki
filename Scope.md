**Inhoud:**
* [Betekenis](https://github.com/EdizYegenoglu/ProjectTech/wiki/scope#betekenis)
* [Bronnen](https://github.com/EdizYegenoglu/ProjectTech/wiki/scope#bronnen)

***
### Betekenis:
De _Scope_ bepaald de toegankelijkheid van variable in JS.

Er zijn 2 type scopes:
* [Global scope](https://github.com/EdizYegenoglu/ProjectTech/wiki/scope#global-scope)
* [Local scope](https://github.com/EdizYegenoglu/ProjectTech/wiki/scope#local-scope)

### Global scope:
Als een variable buiten alle functies of brackets verklaard is dan is het een global scope. Een variable in de global scope kan overal worden aangeroepen, ook binnen functies en brackets.
In mijn project heb ik een rij van const (var) boven aan staan, die staan los van alle functies etc. waardoor het een global scope is.

![GlobalScope](https://github.com/EdizYegenoglu/ProjectTech/blob/main/wiki/GS.png)
voorbeeld uit app.js

![GlobalScope](https://github.com/EdizYegenoglu/ProjectTech/blob/main/wiki/GS2.png)
voorbeeld uit script.js

Het nadeel van variable in de global scope verklaren is dat er kans is op dubbele benamingen, als dit gebeurd bij een _const_ of _let_ krijg je een error. Als je 2 dezelfde benamingen hebt bij een _var_ overschrijft tweede de andere. Daarom zijn local variable gewenster dan global.

![GlobalScope](https://github.com/EdizYegenoglu/ProjectTech/blob/main/wiki/GS3.png)
voorbeeld uit css-tricks.com


### local scope:
Een variable in de local scope is niet buiten de functie of brackets waar het zich in bevind te gebruiken, die zijn dus voor een specifiek deel in je code.

er zijn 2 soorten local scopes:
* function scope
* block scope

**Function scope**
Als je een variable in een functie verklaard, kan je het alleen gebruiken binnen de functie. De variable kan er niet uit.
de functie kan wel worden aangeroepen, de var die er in zit niet.

![GlobalScope](https://github.com/EdizYegenoglu/ProjectTech/blob/main/wiki/GS4.png)
voorbeeld uit css-tricks.com

**Block scope**
als een variable met 'const' of 'let' binnen brackets word verklaard, kunnen ze alleen binnen deze brackets gebruikt worden.

![GlobalScope](https://github.com/EdizYegenoglu/ProjectTech/blob/main/wiki/GS5.png)
voorbeeld uit css-tricks.com

de block scope is een subset van een function scope die binnen brackets verklaard moet worden.

### Lexical scope (nested scope)
als een functie in een andere functie zit, heeft de binnenste functie toegang tot de buitenste functie, andersom werkt het niet. Dus de binnenste functie kan wel alles buiten pakken, maar buiten kan niet naar binnen.


### Bronnen
* Liew, Z. (2019, 17 januari). JavaScript Scope and Closures. Geraadpleegd van https://css-tricks.com/javascript-scope-closures/
* Pavlutin, D. (2020, 24 april). A Simple Explanation of Scope in JavaScript. Geraadpleegd van https://dmitripavlutin.com/javascript-scope/#7-lexical-scope
* Rascia, T. (2021, 3 maart). Understanding Variables, Scope, and Hoisting in JavaScript. Geraadpleegd van https://www.digitalocean.com/community/tutorials/understanding-variables-scope-hoisting-in-javascript#variable-scope