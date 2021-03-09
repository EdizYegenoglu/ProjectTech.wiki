**Inhoud:**
* [Betekenis](https://github.com/EdizYegenoglu/ProjectTech/wiki/closure#betekenis)
* [Waarom](https://github.com/EdizYegenoglu/ProjectTech/wiki/closure#betekenis)
* [Bronnen](https://github.com/EdizYegenoglu/ProjectTech/wiki/closure#bronnen)

***
### Betekenis:
Closure is het combineren van een gesloten functie met referenties naar de omgeving (de lexical environment). Closure geeft je toegang tot de buitenste scope vanuit binnen. Door een closure te gebruiken hou je toegang tot een functie nadat de functie is afgespeeld.

```js 
function aClosure() {
    var longLivedVariable = "I'm here for a long time";
    var innerFunction = function inner() {
        return longLivedVariable;
    }
    return innerFunction;
}
var closure = aClosure(); // returns a reference to innerFunction
closure(); // returns "I'm here for a long time"
```
in dit voorbeeld geeft 'aClosure' niet 'longLivedVariable' maar de 'innerFunction'. Dit betekend dat de verwijzing rond de 'innerFunction' hangt. dat komt omdat de'innerFunction' een verwijzing naar 'longLivedVariable' heeft, die variable blijft bestaan.
Als je 'closure' aanroept, roep je eigenlijk 'innerFunction' aan (de herleide value van 'aClosure' ), deze geeft je uiteindelijk 'longLivedVariable'.

### Waarom
```js 
function cat(name) {
    return {
        sayName: function() {
            return name;
        }
    }
}

var fluffy = cat('Mr. Fluffy');
fluffy.name // returns undefined
fluffy.sayName() // returns 'Mr. Fluffy'

var whiskers = cat('Whiskers');
whiskers.sayName() // returns 'Whiskers'
```
Een manier om closure te gebruiken is om toegang te houden tot variable en steeds een nieuw object te maken met een eigen naam via de sayName method.

### samengevat
Een closure is een functie die variable opvangt van zijn lexical scope (omgeving). de closure onthoud de variabele van de plek waar het is defined. het maakt niet uit waar het word uitgevoerd.

Closures vangen variabelen in event handlers, callbacks. ze worden gebruikt om functioneel programmeren.

### Bronnen
* Closures - JavaScript | MDN. (2021, 19 februari). Geraadpleegd van https://developer.mozilla.org/en-US/docs/Web/JavaScript/Closures
* Elliott, E. (2020, 26 augustus). Master the JavaScript Interview: What is a Closure? Geraadpleegd van https://medium.com/javascript-scene/master-the-javascript-interview-what-is-a-closure-b2f0d2152b36
* Lucy | JS: what is a closure? (2014, 18 oktober). Geraadpleegd van https://lucybain.com/blog/2014/closures/
* Pavlutin, D. (2020, 20 augustus). A Simple Explanation of JavaScript Closures. Geraadpleegd van https://dmitripavlutin.com/simple-explanation-of-javascript-closures/
* Wikipedia-bijdragers. (2020, 23 juni). Closure. Geraadpleegd van https://nl.wikipedia.org/wiki/Closure#:%7E:text=In%20de%20informatica%20is%20een,omgeving%20van%20de%20closure%20genoemd.