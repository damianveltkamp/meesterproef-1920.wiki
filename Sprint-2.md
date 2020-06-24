## Maandag
Vandaag hebben we een meeting met de opdrachtgever gehad en hebben onze eerste implementatie laten zien van tesseract.

### Tasks
* Refactored tesseract implementation
* Tesseract implementation inside the browser
* Removed redundant tesseract implementation on server

##

### Tesseract in de browser
In onze eerste implementatie stuurde we de base 64 string naar de server die vervolgens een image opsloeg in een temp folder, vervolgens werd de tesseract logica ook op de server afgehandeld en stuurde de server de uitkomst terug.
Deze aanpak is sloom en qua privacy niet gewenst omdat er afbeeldingen van gebruikers opgeslagen worden op de server. Daarom hebben we ervoor gekozen tesseract in de browser af te handelen zodat er geen data op de server zou staan.
In de onderstaande code zie je dat ik een tesseract worker initialiseer en een taal meegeef, vervolgens schrijf ik een try catch block die de recursie van de functie afhandelt.
In de functie zie je dat ik de base 64 string gelijk mee geef aan de worker, er hoeft dus niet eerst een image van gemaakt te worden en er wordt dus niks opgeslagen. De worker geeft vervolgens een array met woorden terug als output.
Uit de output extraheer ik vervolgens de rvg code.

<details>
<summary>Tesseract worker code</summary>

```javascript
async function recognizeRVG(tesseract_worker) {
  let result = undefined
  const base64_image= getBase64Image()
  await tesseract_worker.load()
  await tesseract_worker.loadLanguage('eng')
  await tesseract_worker.initialize('eng')

  try {
    result = await tesseract_worker.recognize(base64_image)

    if(result.data.text === '') throw 'No words detected'

    const rvg_index = result.data.words.findIndex(word => {
      return word.text.toLowerCase() === 'rvg'
    })

    // Check if RVG has been found inside word list
    if(rvg_index === -1) throw 'RVG not detected inside words list'

    // Check if RVG code is of correct format
    if(/^\d+$/.test(result.data.words[rvg_index+1].text) !== true) throw 'Suspected code is not of correct format'

    console.log(result.data.words[rvg_index+1])
    console.log(result.data.words)
  }
  catch(error) {
    console.log(error)
    recognizeRVG(tesseract_worker)
  }
}
```
</details>

-----

## Dinsdag
Vandaag hebben we een feedback ronde met onze coach Laurens en gaan aan de hand van zijn feedback verder met de opdracht.

### Tasks
* Code interview with Laurens
* Discussed a implementation of ai improvement with Leroy
* Visualised this implementation with a flow diagram

##

### Feedback Laurens
Tijdens het gesprek met Laurens hebben we verteld dat we meer de technische kant van het project wouden onderzoeken. We hebben mogelijkheden besproken om de OCR detectie te verbeteren en met een eigen AI implementatie te komen om aan de gebruiker
betere resultaten te kunnen geven. We kwamen op het idee om een ranking system te maken, het idee is om medicijnen te gaan ranken door middel van positieve resultaten die worden bevestigd door de gebruiker zodat we deze met vervolg zoek opdrachten kunnen vergelijken.

##

### Bespreken van het ranking systeem
Na het gesprek met Laurens zijn ik en Leroy verder gegaan met het bespreken van de mogelijke implementatie van een ranking systeem en kwamen tot de volgende opzet.

#### Buckets
In de buckets worden clusters van medicijnen gestopt die in een hogere bucket komen aan de hand van totaal bevestigde goeie resultaten, deze bevestigingen worden door de gebruiker gedaan.
Dit zorgt ervoor dat medicijnen die vaak goed gescand worden en dus ook bevestigd worden door de gebruiker in een hogere bucket komen te staan zodat we sneller door onze data kunnen zoeken door eerst in de hoogste bucket te zoeken
en vervolgens naar beneden te werken.

#### Clusters
Dit is een verzameling van medicijnen, je kan je voorstellen dat er veel varianten zijn van paracetamol, deze wil je bundelen. Dit doen wij door een cluster paracetamol te maken en in dit cluster de id's van elk paracetamol medicijn te stoppen.
Dit zorgt ervoor dat we niet door 20000 medicijnen hoeven te zoeken naar alle paracetamol maar alleen door alle clusters, dit zorgt voor een grote performance verbetering.

#### Medicijnen
Hier zitten de individuele medicijnen met al hun properties in, dit zijn dus alle records die de Voorhoede aan ons hebben gegeven middels hun api.

##

### Flow chart medicijn herkennen

<details>
<summary>Flow chart medicine recognition</summary>
Begin van de flow

![flow-chart-v1-flow-start](https://user-images.githubusercontent.com/19706066/83023546-54820100-a02d-11ea-81b4-aa99712fc7b8.jpg)

##

Herkennen medicijn naam flow

![flow-chart-v1-recognise-name-flow](https://user-images.githubusercontent.com/19706066/83023571-5cda3c00-a02d-11ea-9568-828ea07fc889.jpg)

##

Herkennen van de rvg code flow

![flow-chart-v1-recognise-rvg-flow](https://user-images.githubusercontent.com/19706066/83023595-64014a00-a02d-11ea-841e-e854756ca2ce.jpg)
</details>

-----

## Woensdag
Vandaag heb ik een interview met Koop over het design en gaan we aan de slag met Algolia voor super snelle zoek functionaliteit voor de api searches.

### Tasks
* Design interview with Koop
* Reading Algolia docs
* Reading Elasticsearch docs
* Algolia implementation for fast searching in api data
* Readme update

##

### Algolia implementatie
We hebben na gesproken te hebben met de Voorheode ervoor gekozen om Algolia te gebruiken als framework voor het doorzoeken van de api data. We konden kiezen uit 2 frameworks, Algilia en Elasticsearch maar na het lezen van beide hun documentatie
kwamen we tot de conclusie dat Algolia sneller was met doorzoeken van de data en een veel betere documentatie en manier van schrijven had.

Na het aanmaken van een account op Algolia heb ik het dashboard ingericht en de data geupload. Wat belangrijk was om in te stellen waren de velden waar op gezocht moest kunnen worden en onder welke api keys er verstuurd mocht worden naar Algolia.

In onderstaand stuk code kan je zien hoe een zoek opdracht werkt

```javascript
async function searchMedicine(suspected_code) {
  const client = algoliasearch('EJEEPP9XOK', 'efe676cfc1248e7b10441ffbc76920cc')
  const index = client.initIndex('dev_MEDICINE')
  console.log(suspected_code)
  index.search(suspected_code.code).then(({ hits }) => {
    console.log(hits);
  });
}
```

-----

## Donderdag
Vandaag heb ik de foto's die in de temp folder waren opgeslagen verwijdert en heb ik de overzicht kaarten functionaliteit geschreven voor de scanner pagina.

### Tasks
* Removed pictures of myself from the github repository
* Ajax implementation to fetch medicine cards according to the Algolia output
* Implemented overview cards inside the scan medicine route

### Overview kaarten implementatie
Nu het mogelijk was om medicijnen te zoeken moet ik de implementatie schrijven om deze data te verwerken in medicijn kaarten.
Dit heb ik gedaan door een post request te sturen naar de server meet daarin de gescande medicijnen, op de server werd vervolgens door middel van handlebars de partials gecompiled.

<details>
<summary>Overview kaarten code</summary>
Post request naar de server

```javascript
const medicine_cards = await fetch('/scan-medicine', {
        method: 'POST',
        headers: {
          'Content-Type': 'application/json',
        },
        body: JSON.stringify(suspected_medicines)
      })
        .then(response => response.json())

      const suspected_medicines_container = document.querySelector('.overview__cards')
      medicine_cards.forEach(card => {
        suspected_medicines_container.insertAdjacentHTML('beforeend', card)
      })
```

Compilen van de partials op de server

```javascript
exports.scannerPost = async (req, res) => {
  const partials = [],
    card_partial = compile(fs.readFileSync(path.resolve(__dirname, "../views/components/overview/partials/_card.hbs"), 'utf8'))

  req.body.forEach(medicine => {
    partials.push(card_partial(medicine))
  })

  res.send(partials)
}
```
</details>

-----

## Vrijdag
Vandaag heb ik een loading state voor de scanner pagina toegevoegd en hebben we ons bucket systeem nog een keer besproken met Laurens.

### Tasks
* Meeting with Laurens to discuss our bucket system
* Added loading state to scanner page
* Implemented scanned text feedback with confidence score
* Implemented loading state

### Feedback geven aan de gebruiker
Aangezien de scanner niet instant resultaten kan laten zien is het belangrijk om aan de gebruiker te laten weten dat de applicatie bezig is om resultaten te zoeken, dit doe ik door middel van een loading state.
Ook is het belangrijk om aan de gebruiker te laten zien wat de OCR heeft kunnen lezen uit de afbeelding zodat de gebruiker weet met welke informatie we zijn gaan zoeken naar een medicijn. Door de gebruiker deze
informatie te geven kan hij/zij beslissen om opnieuw te scannen als de output niet is wat hij/zij verwacht.

```javascript
function appendTesseractOutput(output) {
  const tesseract_output_container = document.getElementById('tesseract_output_container')
  tesseract_output_container.innerHTML = `Wij hebben de code: ${output.text} met een zekerheid van ${output.confidence.toFixed(2)} gescand`
}

function appendLoadingState(suspected_medicines_container) {
  suspected_medicines_container.innerHTML = '<img class="overview__cards__loading-state" src="/visuals/loading-state.gif" alt="Loading overview">'
}

function removeLoadingState(suspected_medicines_container) {
  suspected_medicines_container.innerHTML = ''
}
```
