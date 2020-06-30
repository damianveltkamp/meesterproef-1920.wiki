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
|JSON data kan, minimaal met de methodes: map, filter en reduce worden gemanipuleerd.|Gedurende dit project heb ik veel gebruik gemaakt van map, filter en een enkele reduce om de lijst van medicijnen te kunnen aanpassen/filteren.|Om data te op te schonen en manipulatie op arrays van objecten te kunnen doen.|
|Routing & states kunnen, al dan niet met een micro library, worden gemanaged.|Express routing.|Standaard eis van de opdracht om de applicatie op te delen in meerdere paginas|
|De user flow is visueel gemaakt.|Door aan de hand van een flow chart te laten zien hoe de interactie met de app werkt.|Om goed in kaart te brengen wat de applicatie nou precies doet zonder dat je de hele code base hoeft te doorspitten|
|De interface bevat feedback naar de gebruiker op het moment dat er gewacht moet worden op het laden van data.|Tonen van een loading state wanneer er data bij Algolia wordt opgevraagd.|Om aan de gebruiker duidelijk maken dat er iets geladen wordt en dat de applicatie dit aan het verwerken is.|

## Web design
| Wat        | Hoe           | Waarom  |
| ------------- |-------------| -----|
|User needs begrijpen en gebruiken in je ontwerp.|Door meerdere iteraties te maken op het ontwerp en te testen wat werkt en wat niet werkt. Voorafgaande een plan van eisen opgesteld en vanuit daar gaan nadenken over de belangrijkste dingen.|Om een zo goed mogelijke user experience te geven aan de gebruiker.|

## PWA
| Wat        | Hoe           | Waarom  |
| ------------- |-------------| -----|
|Clientside en serverside rendering.|Door gebruik te maken van express handlebars worden de pagina's op de server gerendered, ook renderen we kleine stukken op de client bijvoorbeeld bij de scanner wanneer een rvg code gescand wordt.|Door niet alles op de client te renderen zorg je ervoor dat mensen zonder javascript ook je website kan gebruiken.|
|Critical render path.|Door resource non blocking in te laden zorgen we ervoor er sneller met de pagina ge√Ønteracteerd kan worden.|Om performance van de website te verbeteren.|
|Manifest.json toegevoegd.|Door een json bestand met meta data over de website toe te voegen.|Om ervoor te zorgen dat de web applicatie toegevoegd kan worden op een homescreen van een mobiel.|

## RTW
| Wat        | Hoe           | Waarom  |
| ------------- |-------------| -----|
|Realtime scannen van medicijn doosje.|Door gebruik te maken van een video stream en die om te zetten naar een base64 string kan er realtime data opgehaalt worden over een medicijn.|Zodat de gebruiker niet elke keer opnieuw een plaatje hoeft te uploaden maar gewoon het doosje voor de camera kan houden.|

## Browser tech
| Wat        | Hoe           | Waarom  |
| ------------- |-------------| -----|
|Student kan de core functionaliteit van een use case doorgronden.|Door samen goed te overleggen wat de app in zijn minst uitgewerkte vorm moet kunnen om nuttig te zijn voor de gebruiker, en om te kijken naar hoe we dit voor iedereen toegankelijk krijgen.|Om voor iedereen minstens de core functionaliteit werkend te krijgen is de app voor iedereen nuttig.|
|Toegankelijkheid voor iedereen met een goede experience.|Door eerst de app uit te werken in een bare bone constructie waarin het werkt zonder clientside javascript en vervolgens enhancements toe te voegen.|Zodat iedereen de app kan gebruiken.|
|Progressive enhancements.|Door de gebruiker medicijnen te laten scannen wanneer javascript aan staat, de gebruiker hoeft dan niet meer de normale input te gebruiken maar heeft nu keuze uit de 2 manieren.|Om de ervaring te verbeteren.|
