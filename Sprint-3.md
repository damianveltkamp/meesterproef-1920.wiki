## Maandag
Vrije dag

## Dinsdag

### Taken
* Design medscan logo
* Designed favicon logo
* Designed manifest logo
* Manifest implementation
* Updated homepage content
* Researched possibility of making popup for camera accessing

##

### Logo design
Voor onze applicatie moest nog een logo ontworpen worden, hiermee ben ik aan de slag gegaan. Eerst ben ik gaan kijken wat typisch is voor scannen en hoe je dat het best
in een logo naar voren kan brengen. Ik moest gelijk denken aan de rode horizontale strepen die je kunt zien wanneer je een artikel in de supermarkt probeert te scannen, hiermee ben ik aan de slag gegaan.
Onze applicatie hebben we medscan genoemd en de naam ging ik in het logo verwerken.

In onderstaande afbeelding is te zien hoe ik het scanner effect in het woord medscan heb verwerkt echter voelt dit nog vrij kaal.

![logo-no-corners](https://user-images.githubusercontent.com/19706066/86114498-e7013e80-baca-11ea-8d1f-8a2b0296aa9e.png)

Ik heb er voor gekozen om het capturen van een afbeelding in het logo te verwerken door er een focus frame omheen te plaatsen.

![logo](https://user-images.githubusercontent.com/19706066/86114504-e9639880-baca-11ea-8352-7956e1067a3c.png)

#### Favicon
Voor de applicatie moest wel nog een favicon gemaakt worden, aangezien je voor een favicon niet veel plek beschikbaar hebt moest in het design voor onze favicon niet zo veel gebeuren.
Ik heb er dus voor gekozen om al het onnodige te verwijderen uit het logo en alleen de letter M te gebruiken en deze groot neer te zetten zodat het nog leesbaar is in de browser header.

![favicon](https://user-images.githubusercontent.com/19706066/86114490-e49ee480-baca-11ea-8205-2da0344c30fe.png)

##

### Manifest
Om onze applicatie extra meta data te kunnen geven en de mogelijkheid tot downloaden van de app op je telefoon te realiseren moest er een manifest.json aangemaakt worden.
Hiervoor hebben we een [tool](https://app-manifest.firebaseapp.com/) gebruikt die het logo in verschillende maten omzet en koppelt aan het manifest.

<details>
<summary>Manifest</summary>

```json
{
  "name": "Medscan",
  "display": "standalone",
  "Scope": "/",
  "start_url": "/",
  "icons": [
    {
      "src": "visuals/images/manifest-icons/icons/icon-72x72.png",
      "sizes": "72x72",
      "type": "image/png"
    },
    {
      "src": "visuals/images/manifest-icons/icon-96x96.png",
      "sizes": "96x96",
      "type": "image/png"
    },
    {
      "src": "visuals/images/manifest-icons/icon-128x128.png",
      "sizes": "128x128",
      "type": "image/png"
    },
    {
      "src": "visuals/images/manifest-icons/icon-144x144.png",
      "sizes": "144x144",
      "type": "image/png"
    },
    {
      "src": "visuals/images/manifest-icons/icon-152x152.png",
      "sizes": "152x152",
      "type": "image/png"
    },
    {
      "src": "visuals/images/manifest-icons/icon-192x192.png",
      "sizes": "192x192",
      "type": "image/png"
    },
    {
      "src": "visuals/images/manifest-icons/icon-384x384.png",
      "sizes": "384x384",
      "type": "image/png"
    },
    {
      "src": "visuals/images/manifest-icons/icon-512x512.png",
      "sizes": "512x512",
      "type": "image/png"
    }
  ],
  "splash_pages": null
}
```
</details>

##

### Home page content update
Op de huidige home page wordt er niet genoeg uitgelegd over de applicatie aan de gebruiker, dit was ook een van de opmerkingen van de opdracht gever aan ons om dit te verbeteren.
Omdat we het design nog gingen omgooien hebben we ervoor gekozen om een quick fix te schrijven zodat er in ieder geval al content op de home page zou staan maar het nog niet definitief was
aangezien het design en de layout van de homepage nog zou veranderen.

#### Medicijn scannen
Door het scannen van het registratie nummer of de naam van uw medicijn kan u snel informatie over het medicijn ophalen. Probeer het medicijn
zo goed mogelijk te scannen om ervoor te zorgen dat u de juiste informatie krijgt te zien.

#### Medicijn zoeken
Toch liever uw medicijn opzoeken zonder de camera van uw laptop of telefoon te gebruiken?, zoek dan uw medicijn door het invullen van registratie nummer
of naam van uw medicijn.

##

### Camera acces pop-up
Wanneer de gebruiker navigeert naar de scanner pagina word er aan de gebruiker gevraagd of we de camera mogen aan zetten, deze pop-up is een standaard pop-up zonder styling.
Het zou mooi zijn als we deze pop-up zouden kunnen aanpassen naar de huisstijl van medscan en nog extra content zouden kunnen toevoegen aan de pop-up, dus ik ben gaan zoeken naar mogelijkheden om
dit te kunnen doen.

Helaas moest ik na een half uur zoeken naar een oplossing concluderen dat dit niet mogelijk is en heb ik er voor gekozen om verder te gaan met het werken aan het design.

-----

## Woensdag

### Taken
* Code review
* ALgolia functionality in the backend
* Offline page styling
* Reset scanner functionality

##

### Code review
Vandaag was er weer de mogelijkheid om een code review te doen, hiervoor heb ik mij ingeschreven ook al had ik geen vragen omtrent het project of mijn code.
Tijdens de code review heb ik zoveel mogelijk geprobeerd de medestudent te helpen komen tot een oplossing voor hun probleem.

##

### Algolia op de server
Eerst draaide we de algolia search functionaliteit code vanuit de browser, hierdoor waren de api keys en application id te zien voor iedereen die in de source code zou kijken.
Dit is niet iets wat je wilt dus ging ik aan de slag met het overzetten van de algolia functionaliteit op de server.

<details>
<summary>Algolia op de server</summary>

Door de code op de server te draaien kan ik gebruik maken van de environment variabelen en kan ik dus de api keys en de application id verstoppen zodat niemand er misbruik van zou kunnen maken.
Onderstaande code is qua functionaliteit niet aangepast alleen zijn de .env variables toegepast.

```javascript
import algoliasearch from 'algoliasearch'
import dotenv from 'dotenv'
dotenv.config()

const client = algoliasearch(process.env.ALGOLIA_APPLICATION_ID, process.env.ALGOLIA_KEY)
const index = client.initIndex('dev_MEDICINE')

exports.tesseractSearch = async (req, res) => {
  const suspected_medicines = await index.search(req.body.code).then(({ hits }) => {
    return hits
  });

  res.send(suspected_medicines)
}
```
</details>

##

### Offline pagina
Wanneer een gebruiker de applicatie zou gebruiken en geen internet connectie zou hebben moet dit worden vermeld door een offline pagina.
Wanneer je dit niet doet zal de applicatie crashen en geen feedback tonen aan de gebruiker. De offline pagina wordt gecashed door onze service worker en wordt getoond wanneer de gebruiker geen internet connectie heeft
en een pagina opvraagt die de service worker niet heeft gecashed.

<details>
<summary>Offline pagina</summary>

![offline-page](https://user-images.githubusercontent.com/19706066/86114464-db157c80-baca-11ea-8fc2-7f485110f790.png)
</details>

##

### Scanner reset functionaliteit
Mocht een gebruiker niet de gewenste resultaten trug krijgen van de OCR dan moet er een mogelijkheid zijn om opnieuw te scannen, hiervoor heb ik een reset button geschreven.

In onderstaande stuk code voeg ik een click event toe aan de reset button en trigger de tesseractReset functie.
```javascript
document.getElementById('tesseract_output_incorrect').addEventListener('click', event => {
  tesseractReset(tesseract_output_container,document.querySelector('.overview__cards'))
})
```

In de tesseractReset functie worden alle output elementen van de OCR output geleegd als deze er zijn en wordt de introductie informatie terug gezet door middel van de scannerIntroductionToggle functie.
Er wordt vervolgens een niewe worker gemaakt en de recursieve functie recognizeRVG wordt gestart met de nieuwe tesseract worker en het process begint opnieuw.
```javascript
function tesseractReset(tesseract_output_container = undefined, overview_cards_container = undefined) {
  if(tesseract_output_container !== undefined && overview_cards_container !== undefined) {
    tesseract_output_container.innerHTML = ''
    overview_cards_container.innerHTML = ''
  }
  scannerIntroductionToggle()
  const tesseract_worker = Tesseract.createWorker({
  })

  recognizeRVG(tesseract_worker)
}
```

In onderstaande code is te zien hoe de scanner introductie tekst wordt gehide en geshowd aan de hand van een if else statement.
```javascript
function scannerIntroductionToggle() {
  const scanner__introduction = document.querySelector('.scanner__introduction')
  if(scanner__introduction.classList.contains('_hide')) scanner__introduction.classList.remove('_hide')
  else {
    scanner__introduction.classList.add('_hide')
  }
}
```

-----

## Donderdag

### Taken
* Fixed overview page search functionality

##

### Overview search
Als fallback voor mensen die niet de scanner kunnen gebruiken implementeren we een manual search die aan de hand van een text invoer medicijnen opzoekt.
De gebruiker kan medicijnen opzoeken op de volgende 3 manieren

* RVG 06566
* 06566
* Strepsils citroen

Er kan dus op 2 verschillende manieren op code gezocht worden en op naam.
Omdat het hier gaat om een manual search doormiddel van een text invoer moet er goed nagedacht worden over hoe mensen het vel kunnen invullen en moet er gedaan worden aan string sanitizing.

In onderstaand stuk code kan je zien dat ik eerst de string normalize naar lowercase en alle whitespace aan de voor en achterkant van de string er af haal.
Deze normalized string geef ik gelijk mee aan de getSearchValue functie die bepaalt of er gezocht moet worden op naam of rvg code.
```javascript
exports.overviewSearch = async (req, res, next) => {
  const search_value = await getSearchValue(req.body.multi_search.toLowerCase().trim())

  if(typeof search_value === 'object') {
    req.error = search_value.error_message
    return next()
  }

  const suspected_medicines = await index.search(search_value).then(({ hits }) => {
    return hits
  })

  req.medicines = suspected_medicines
  return next()
}
```

#### Registratie nummer check
In de getSearchValue functie kan je zien dat ik eerst check of er een medicijn registratie nummer prefix is gebruikt (rvg, rvh of eu), wanneer dit het geval is split ik de string op de prefix en pak de text achter de prefix.
Vervolgens haal ik alle whitespace weg uit de tekst na de prefix en check ik doormiddel van een prefix of de code bestaat uit alleen maar cijfers. Wanneer de code alleen uit cijfers bestaat stuur ik deze terug.

Maar het kan dus ook zijn dat alleen het nummer en niet de prefix wordt meegegeven door de gebruiker, hiervoor gebruik ik dezelfde ragex om te kijken of de gebruiker alleen cijfers heeft ingevuld en return ik de string.

#### Medicijn naam check
Wanneer de gebruiker zoekt op medicijn naam hoeft er niet veel gechecked te worden aangezien we al bepaald hebben of de invoer bestaat uit alleen maar getallen, wanneer dit dus niet het geval is kan ik er vanuit gaan dat
de gebruiker op naam wilt zoeken. Het enige wat ik nog doe is het verwijderen van whitespace's en return ik de string.
```javascript
function getSearchValue(multi_search) {
  try {
    // Search contains RVG/RVH/EU prefix and numbers
    if(multi_search.includes('rvg') || multi_search.includes('rvh') || multi_search.includes('eu')) {
      const code = multi_search.split('rvg')[1] || multi_search.split('rvh')[1] || multi_search.split('eu')[1]
      const trimmed_code = code.trim().replace(/\s/g,'')

      // When trimmed code does not only contain numbers throw error invalid registration number
      if(/^\d+$/.test(trimmed_code) === false) throw 'Valid prefix but no valid registration number'
      return trimmed_code
    }

    // Check if search value contains whitespace
    if(/\s/.test(multi_search)) {
      // If search value contains whitespace remove the whitespace
      const trimmed_value = multi_search.replace(/\s/g,'')

      // Check if the trimmed value only contains numbers and return the trimmed value
      if(/^\d+$/.test(trimmed_value) === true) {
        return trimmed_value
      }

      // If trimmed value is not only numbers we asume its words so just return the value
      return multi_search
    }

    return multi_search
  } 
  catch(error) {
    return {error_message: error}
  }
}
```
-----

## Vrijdag

### Taken
* Showcasing current product to Frank
* Writing name recognition script

##

### Meeting met Frank
Vandaag hebben we weer onze applicatie laten zien aan Frank, hij was zeer onder de indruk van hoe ver we zijn gekomen sinds de laatste keer en had niet iets op of aan te merken
wat we zouden kunnen verbeteren. We hebben aan Frank uitgelegd wat we als vervolg stappen zouden nemen en waar de focus voor sprint 4 zou liggen.

##

### Scanner medicijn naam herkennen
De scanner kon nu alleen nog het registratie nummer van een medicijn scannen, maar we wouden ook nog de mogelijkheid bieden
tot het scannen van de naam van een medicijn. Met deze functionaliteit ben ik vandaag aan de slag gegaan.

In de onderstaande functie is te zien hoe de eerste implementatie van het naam detectie script gedaan wordt.
Er wordt eerst gekeken naar woorden waarvan de OCR een confidence rating van 85 en hoger heeft, deze woorden kan de OCR met een hoge zekerheid lezen en is dus redelijk betrouwbaar.
Deze woorden gooi ik vervolgens door een ragex die alle rare tekens uit de woorden verwijdert en vervolgens hou ik een array met hoog scorende schone woorden over.

Mocht het script geen hoog scorende woorden vinden wordt de scanner opnieuw uitgevoerd en begint het proces opnieuw.
```javascript
function nameDetectionHandler(result) {
  const confident_words = result.data.words.filter(word => {
    if(word.confidence >= 85) {
      const cleaned_string = word.text.replace(/[^\/\-a-zA-Z0-9 ]/g, "")

      if(cleaned_string !== '' && cleaned_string.length > 3) {
        return word
      }
    }
  })

  if(confident_words.length === 0) throw 'Not able to detect words above 85% confidence'

  const cleaned_confident_words = confident_words.map(words => {
    return {text: words.text, confidence: words.confidence}
  })

  const response = fetch('/database-search', {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json'
    },
    body: JSON.stringify(cleaned_confident_words)
  })
    .then(response => {
      return response.json()
    })
    .then(json => {
      const highest_rated_cluster = getHighestRatedCluser(json)
      if(!highest_rated_cluster.rating >= 0.85) throw 'No high rated cluster has been found'
      if(highest_rated_cluster.rating >= 0.85) {
      } else {
        throw 'No high rated cluster found'
      }
    })
    .catch(error => {
      console.log(error)
      tesseractReset()
    })
}
```

In onderstaande stuk code is te zien hoe ik de database search functionaliteit op de server afhandel. Eerst worden alle clusters opgehaald en schoon ik het object op door alleen de identifier terug te sturen.
Vervolgens zoek ik de best matchende woorden en clusters door middel van het pakketje string similarity en haal ik het cluster dat het beste overeenkomt met een van de hoog scorende woorden op en stuur deze terug naar de client.
```javascript
exports.databaseSearch = async (req, res) => {
  const all_clusters = await clusters_controller.all()
  const all_cluster_strings = all_clusters.map(cluster => {
    return cluster.identifier
  })

  const all_best_matches = await req.body.map(entry => {
    const {text, confidence} = entry
    const matches = string_similarity.findBestMatch(text, all_cluster_strings)

    return matches.bestMatch
  })

  const most_likely_clusters = await all_best_matches.map(async match => {
    const most_likely_cluster = await clusters_controller.findByIdentifier(match.target)
    return { rating: match.rating, cluster: most_likely_cluster}
  })

  Promise.all(most_likely_clusters)
    .then(clusters => {
      console.log(clusters[0].cluster)
      res.send(clusters)
    })
}
```
