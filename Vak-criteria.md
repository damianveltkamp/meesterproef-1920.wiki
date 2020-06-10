CSS
* The student understands the broader scope of css
* The student understand the progressive enhancement parts of css
* The students understands the interactive parts of css

Web app from scratch
* App structuur en code kwaliteit
    * Geen syntaxfocuten
    * Correcte scope van code opgedeeld in modules
* Data ophalen, manipuleren en tonen
* States en routes
    * Routing en states worden gemanaged met een library
    * Flow is gevisualiseerd
    * Interface bevat feedback naar de gebruiker

Web design
* User needs begrijpen en gebruiken in je ontwerp

PWA
* Clientside en serverside rendering
* Critical render path
* Manifest.json

RTW
* Realtime scanner met instant resultaten
* Single source of truth

Browser tech
* Kan de core functionaliteit van een use case doorgronden
* Toegankelijkheid voor iedereen met een goede experience
* Progressive enhancements
* Feature detection

## Vak criteria
CSS
| Wat        | Hoe           | Waarom  |
| ------------- |-------------| -----|
|You show an understanding of enhancing different types of interaction through css.|Toevoegen van interactie door middel van hover en focus states op elementen.|Duidelijkheid scheppen met welke elementen ge√Ønteracteerd kan worden en welke elementen statisch zijn.|
|You can show that you can use the cascade, inheritance and specifitiy in your project.|We hebben voor dit project de css opgedeeld in componenten en geprobeerd om de css op een dusdanige manier te schrijven zodat de code herbruikbaar is. Samen met Leroy hebben we ervoor gekozen om de BEM conventie te gebruiken (Block, Element & Modifier).|Wij hebben hiervoor gekozen omdat dit het meest overzichtelijk is en je door goeie benaming gelijk weet waar je moet zoeken naar bepaalde styling voor een element.|

WAFS
| Wat        | Hoe           | Waarom  |
| ------------- |-------------| -----|
|De code bevat geen syntaxfouten en is netjes opgemaakt.|Voorafgaande aan het project hebben Leroy en ik duidelijke afspraken gemaakt over benaming van variabelen en functies.|Code goed leesbaar houden.|
|Code correct gescoped en opgedeeld in modules.|Door de code op te delen in modules en controllers en het gebruik maken van het MVC patroon.|Code base goed begrijpbaar te houden en minder bugs door het opdelen van je code in kleine stukken die individuele kleine taken afhandelen.|
|Data ophalen, manipuleren en tonen.|Door gebruik te maken van Algolia service waar onze data staat gehost kunnen we snel medicijnen ophalen en vervolgens tonen aan de gebruiker.|Het gebruiken van Algolia verbeterd de performance aanzienlijk.|
|Json data kan met een asynchrone request worden opgehaald uit een API.|Door een async request te versturen naar Algolia worden onze medicijnen opgehaald wanneer een rvg code gescand wordt.|Zodat code die niet van elkaar afhankelijk zijn alvast afgehandeld kunnen worden en code die belangrijk is voor de rest van het proces geawait kan worden.|
|JSON data kan, al dan niet met een micro library, client side in de HTML worden gerenderd.|Bij de scanner wordt de gescande tekst clientside gerendered in een output container.|Dit is sneller om op de client te renderen en niet nog een post naar de server te maken.|
|JSON data kan, minimaal met de methodes: map, filter en reduce worden gemanipuleerd.|.....|Om data te op te schonen en manipulatie op arrays van objecten te kunnen doen.|
|Routing & states kunnen, al dan niet met een micro library, worden gemanaged.|Express routing.|Standaard eis van de opdracht om de applicatie op te delen in meerdere paginas|
|De user flow is visueel gemaakt.|Door aan de hand van een flow chart te laten zien hoe de interactie met de app werkt.|Om goed in kaart te brengen wat de applicatie nou precies doet zonder dat je de hele code base hoeft te doorspitten|
|De interface bevat feedback naar de gebruiker op het moment dat er gewacht moet worden op het laden van data.|Tonen van een loading state wanneer er data bij Algolia wordt opgevraagd.|Om aan de gebruiker duidelijk maken dat er iets geladen wordt en dat de applicatie dit aan het verwerken is.|



