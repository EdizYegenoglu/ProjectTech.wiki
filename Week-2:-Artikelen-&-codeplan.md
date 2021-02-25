## Chapter 15: Handling events


### event handler

polling: wanneer je de knop indrukt en het programma het event opmerkt zal de software even unresponsive zijn. meeste mensen vermijden dit.

event handler: een method die luistert naar een evenlistener. Als de eventlistener word aangezet dan zal de handler te werk gaan.


### Event objects

event handler functions worden een argument doorgegeven : the event object. dit object bevat informatie over het event. 

### propagation

hoe specifieker de handler, hoe eerder die gebruikt word. 
als er een button in een ander klikbaar iets zit kan je met stopPropagation ervoor zorgen dat als je de button klikt het gene waar het in zit niet gaat werken.

### default actions
veel events hebben een default action die meewerkt, bijvoorbeeld een link die je naar het doel brengt.

Javascript event handlers worden aangeroepen voor de default werkt. de default action is te voorkomen door preventDefault method op het event object te zetten.
Het word afgeraden dit te doen.


## Chapter 18: HTTP and forms

### the protocol 
de informatie die de client stuurt is een request van een server. meestal bevat de request de method GET en een path die de bron identificeerd.

### browser and http
een browser stuurt een request als je een url in de zoekbalk intypt. alle bestanden die de HTML bevat worden ook opgehaald. 

### security
https voorkomt dat andere mensen kunnen doen alsof ze een website zijn die jij wilt bezoeken.

### fetch
de interface waar javascript een http request kan maken heet fetch

### forms
Formulieren hebben verschillende soorten velden. bij het versturen van een form gaat de browser navigeren in de pagina door middel van GET of POST request 


## Codeplan
![Codeplan](https://github.com/EdizYegenoglu/ProjectTech/blob/main/myapp/static/images/codeplan.png)
