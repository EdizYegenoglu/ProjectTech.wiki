Inhoud:
* [Code Editor](https://github.com/EdizYegenoglu/ProjectTech/wiki/Week-3:-Editor-&-Linting#Code-Editor)
* [Development tooling](https://github.com/EdizYegenoglu/ProjectTech/wiki/Week-3:-Editor-&-Linting#Development-tooling)
* [Linters & formatters](https://github.com/EdizYegenoglu/ProjectTech/wiki/Week-3:-Editor-&-Linting#Linters-&-formatters)
* [Build](https://github.com/EdizYegenoglu/ProjectTech/wiki/Week-3:-Editor-&-Linting#Build)
* [Bronnen](https://github.com/EdizYegenoglu/ProjectTech/wiki/Week-3:-Editor-&-Linting#bronnen)

***
### Code Editor
Voor dit project werk ik in Visual Studio Code. VS Code is een fijne editor om in te werken dankzij de vele opties. Je kan het een beetje eigen maken door het thema te veranderen. Je kan in een scherm het hele overzicht hebben voor dit project. Ik kan makkelijk in de mappen structuur werken, meerdere bestanden naast elkaar open hebben wat handig is voor templating en ook meerdere terminals tegelijk gebruiken, zo kan ik de server draaien en tussendoor in een andere terminal nog wat dingen toevoegen.


### Development tooling
**Text editor themes**

Binnen VS Code heb je al een lijst aan themes beschikbaar, een paar zijn licht en een paar donker. Naast de standaar themes kan je zelf ook andere importeren. Dit is allemaal te vinden bij **File / Preferences /Color Theme**

Ik gebruik zelf 'Dark+ (Default Dark)'. Ik vind dit fijn werken omdat er geen gekke kleuren gebruikt worden en er niet zoveel licht van mijn scherm hoeft te komen. Vooral nu zit ik heel veel naar schermen te kijken en heb ik liever wat rustige kleuren en een donkere achtergrond.

**Text editor settings**

Ik heb niet heel veel aan de settings veranderd, aangezien sommige programma's wel eens crashen heb ik altijd autosave aanstaan, ondanks dat je constant bestanden opslaat voor de veranderingen. Tussendoor upload ik zelf veel op github om een verlies te vermijden.

**Text Editors Extensions**

In VS Code kan je makkelijk extensions downloaden en ze aan of uit zetten. De beste extension is Emmet, die zorgt ervoor dat je niet alles zelf hoeft te schrijven. als je bijvoorbeeld een paragraaf wilt schrijven hoef je maar 'p' en 'enter' te drukken en het zet ``<p> </p>`` voor je neer. om mijn code netjes te houden heb ik prettier en ESlint. Voor dit project heb ik ook een EJS language extension gedownload zodat de VS Code ejs herkend.

**CLI's and configurations**

Command Line Interface, Je terminal is zo een interface. Hiermee kan je opdrachten naar je computer sturen.
Binnen dit project maak ik constant gebruik van de CLI, met commando's zoals ``cd /..`` verplaats ik me door mappen. Ik heb in mijn package.json node app.js als start neergezet zodat ik in de CLI alleen maar ``npm start`` hoef te typen om mijn server te starten.

### Linters & formatters
Linters analyseren je code om te zoeken naar errors. ESLint is een linter die problemen zoekt en ze automatisch probeert op te lossen. Het voordeel van ESLint is dat je de linter zelf kan aanpassen met instellingen zodat jij het voor het zeggen hebt.

Met behulp van formatters kan je makkelijk structuur aan je code brengen. Prettier is een veelgebruikte formatter, dit is handig je zo ook makkelijker met andere mensen hun code kan werken omdat die hoog waarschijnlijk dezeflde structuur hebben.

### Build
Ik heb voor mijn individuele deel geen gebruik gemaakt van Sass, maar nadat ik dat bij het teamonderdeel wel heb gedaan denk ik dat ik hier standaard mee wil gaan werken. Het is overzichtelijker en werkt fijner.

### bronnen
* The Coding Train. (2018, 13 maart). Linting with ESLint. Geraadpleegd van https://www.youtube.com/watch?v=clzTwZgMlqE&ab_channel=TheCodingTrain
* Wes Bos. (2019, 12 maart). ESLint + Prettier + VS Code — The Perfect Setup. Geraadpleegd van https://www.youtube.com/watch?v=lHAeK8t94as
