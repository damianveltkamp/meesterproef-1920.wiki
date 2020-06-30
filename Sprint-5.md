## Maandag

### Tasks
* Error melding wanneer scanner te lang duurt
* Fix serviceworker bug omtrent cdns

### Error handling
Wanneer de scanner er 10 recursies over doet om een juiste medicijn te vinden moet de gebruiker feedback krijgen dat het langer duurt dan normaal om zijn/haar medicijn te scannen.
De gebruiker wordt verwezen naar de introductie tekst onder de scanner met tips om het proces sneller te laten verlopen.

De gebruiker kan de volgende dingen doen:
* Zorg dat de naam of registratienummer goed in beeld is.
* Zorg voor goede verlichting.
* Zorg ervoor dat andere text zo min mogelijk in beeld is.
* Probeer zo min mogelijk te bewegen.

<details>
<summary>Error feedback aan gebruiker</summary>

TODO ERRO IMAGE
</details>

##

### Serviceworker
In de console kregen we telkens een error over cdns die niet geladen konden worden, al snel kwamen we erachter dat dit te maken  moest hebben met de service worker.
In eerste instantie konden we niet direct achterhalen wat er precies in de serviceworker niet werkte waardoor we deze error kregen, maar na even overlegd te hebben met Leroy
kwamen we erachter dat we 1 file waren vergeten te negeren wanneer we onze caching aan het toepassen waren.


We hebben het opgelost door een extra file toe te voegen aan  onze negeer lijst.

```javascript
const file_type = e.request.destination
  const IGNORE = [
    'https://unpkg.com/tesseract.js@v2.1.0/dist/tesseract.min.js',
    'https://cdn.jsdelivr.net/npm/algoliasearch@4/dist/algoliasearch.umd.ejs',
    'https://unpkg.com/tesseract.js@v2.1.0/dist/worker.min.js',
    'https://unpkg.com/tesseract.js-core@v2.2.0/tesseract-core.wasm.js'
  ] 

  // ignore these files
  if (IGNORE.includes(e.request.url)) return false
```

## Dinsdag

### Taken
* Lighhouse optimalisatie
* Design rationale schrijven

##

### Lighthouse optimalisatie
Nu we de laatste puntjes op de I aan het zetten waren voor dit project ging ik aan de slag met het verbeteren van onze lighthouse score.

#### SEO
Voor de seo moest alleen nog een description in de html meta tags toegevoegd worden, dit was binnen een paar seconden aangepast en kregen we op seo een score van 100%.

```html
<meta name="description" content="Zoek makkelijk en snel de informatie van uw medicijn met Medscan.">
```

#### Performance
Voor de performance wordt aangeraden om afbeeldingen onder de fold te lazy loaden, hiervoor heb ik een script gedownload die ervoor zorgt dat de afbeeldingen gelazy load worden. Wanneer de gebruiker
geen javascript aan heeft staan is deze functionaliteit niet mogelijk en zal er op de normale manier images ingeladen woorden zonder lazy loading.

```html
<picture>
  <source class="lazyload" scrset="/visuals/images/mockups/mockup-scanner.webp">
  <img src="./visuals/images/mockups/mockup-scanner.jpg" alt="Scan medicijnen met je camera of webcam">
</picture>
```

#### Accessibility
Voor de accessibility werd aangeraden om een default font te zetten voor wanneer custom fonts nog niet geladen waren, dit heb ik gedaan door font-display swap in te stellen voor onze fonts.

```css
@font-face {
  font-family: AvenirNext;
  src: url('/fonts/AvenirNextLTPro-Regular.otf') format("opentype");
  font-display: swap;
}

@font-face {
  font-family: AvenirNextBold;
  font-weight: bold;
  src: url('/fonts/AvenirNextLTPro-Bold.otf') format("opentype");
  font-display: swap;
}
```

-----

## Woensdag

### Taken
* Maken van videos voor de eindpresentatie
* Design rationale schrijven

##

### Eindpresentatie voorbereiding
Voor de eindpresentatie hebben we ervoor gekozen om van te voren video's te maken van het eindproduct omdat wij merkten dat tijdens het delen van ons scherm de OCR er een stuk langer over deed om tekst te herkennen.
Hoe dit nou komt wisten we niet zeker maar we denken dat het met framerate's te maken heeft.

-----

## Donderdag
* Design rationale schrijven

-----

## Vrijdag
* Design rationale aanpassing
