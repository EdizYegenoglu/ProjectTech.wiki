**Inhoud:**
* [Betekenis](https://github.com/EdizYegenoglu/ProjectTech/wiki/context#betekenis)
* [Context vs scope](https://github.com/EdizYegenoglu/ProjectTech/wiki/context#betekenis)
* [Bronnen](https://github.com/EdizYegenoglu/ProjectTech/wiki/context#bronnen)

***
### Betekenis:
Context is meestal bepaald door hoe een functie aangeroepen word. Wanneer een functie word aangeroepen als method van een object, 'this' word aangesteld tot het object waar de method van is aangeroepen. In andere woorden 'this' is het object waar de functie van is.

```js
var obj = {
    foo: function() {
        return this;   
    }
};

obj.foo() === obj; // true
```
var obj > object
foo: function() > method
'this' > var obj
In dit voorbeeld is de function() aangeroepen als method van de variabele obj (het object). 'this' is in dit geval de var obj.


'dit' is ingesteld op het object waarop de methode wordt aangeroepen:

### Context vs Scope:
context en scope zijn niet het zelfde. elke functie heeft zowel een scope als een context gerelateerd. 
scope is function-gebasseerd terwijl context juist object-gebasseerd is. 
Scope heeft met variabele toegang in een functie wanneer het is aangeroepen en is uniek. 
Context is altijd de value van het keyword 'this', dit refereert naar het object dat de huidige werkende code of functie  bezit.

### Bronnen
* Gupta, D. (2019, 26 december). Understanding Javascript ‘this’ keyword (Context) - Towards Data Science. Geraadpleegd van https://towardsdatascience.com/javascript-context-this-keyword-9a78a19d5786
* Understanding Scope and Context in JavaScript | Ryan Morr. (2013, 16 augustus). Geraadpleegd van http://ryanmorr.com/understanding-scope-and-context-in-javascript/
* What is the difference between scope and context in JavaScript. (2021, 10 februari). Geraadpleegd van https://blog.kevinchisholm.com/javascript/difference-between-scope-and-context/