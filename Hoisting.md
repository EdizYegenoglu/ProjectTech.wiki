**Inhoud:**
* [Betekenis](https://github.com/EdizYegenoglu/ProjectTech/wiki/hoisting#betekenis)
* [Bronnen](https://github.com/EdizYegenoglu/ProjectTech/wiki/hoisting#bronnen)

***
### Betekenis:
hoisting was bedacht als een algemene manier van denken over hoe uitvoering contexts werken in Javascript.
hoisting suggereerd dat variabele en functie verklaringen aan de bovenkant van de code moeten staan, maar dit gebeurd in werkelijkheid niet, ze staan gewoon op de plek waar je ze hebt getypt in de code.

Een voordeel van dit is dat je een functie kan gebruiken voor je het aanstuurt. Dankzij hoisting kan in het volgende voorbeeld bij allebei de manieren de functie uitvoeren zonder problemen.

```js
function catName(name) {
  console.log("My cat's name is " + name);
}

catName("Tiger");

/*
The result of the code above is: "My cat's name is Tiger"
*/
```
```js
catName("Chloe");

function catName(name) {
  console.log("My cat's name is " + name);
}
/*
The result of the code above is: "My cat's name is Chloe"
*/
```

het maakt nu niet uit of catName boven of onder de functie staat.
JS hoist alleen declarations(iets nieuws toevoegen, bijv: var num), niet initializations (variable een value geven, bijv: num = 6). 


### Bronnen
* Hoisting - MDN Web Docs Glossary: Definitions of Web-related terms | MDN. (2021, 19 februari). Geraadpleegd van https://developer.mozilla.org/en-US/docs/Glossary/Hoisting
* JavaScript Hoisting. (z.d.). Geraadpleegd van https://www.w3schools.com/js/js_hoisting.asp
* Wakio, M. (2021, 25 februari). Understanding Hoisting in JavaScript. Geraadpleegd van https://www.digitalocean.com/community/tutorials/understanding-hoisting-in-javascript