## Maandag
Vandaag hadden we de eerste meeting met de Voorhoede, ze pitchte het project aan ons en gaven de informatie die we nodig hadden om een debriefing te schrijven.

### Tasks
* research tenserflow
* meeting with peers to discuss tenserflow and ai implementations
* helped with the debrief by discussing with Leroy
* discuss code conventions and best practises with Leroy
* setup boilerplate

##

#### Tenserflow
Gedurende het project wouden we de focus leggen op AI (artificial intelligence), na te zoeken op google naar libraries hiervoor kwamen we op Tenserflow.
Tenserflow is een open source platvorm dat vaak wordt gebruikt voor machine learning projecten omdat tenserflow veel tools, een grote community en een grote library heeft.
Echter kwamen we na een uur research erachter dat tenserflow zeer hoog gegrepen was voor het project, ook wisten we dat als we voor deze richting zouden kiezen we qua rubrics niet veel boxes zouden aan kunnen vinken en dus het project niet zouden halen.
We hebben onze bevindingen nog besproken met de overige teams die hetzelfde project deden en zijn tot de conclusie gekomen dat we beter voor een OCR (optical character recognition) implementatie konden gaan.

##

#### Code conventions
Voordat we zouden beginnen met het schrijven van code hebben ik en [Leroy](https://github.com/SqueezyDough) eerst wat afspraken gemaakt omtrent code conventions.
We hebben ervoor gekozen om de namen van variabelen doormiddel van snake_case te schrijven en de functie declaraties door middel van cammelCase, deze keuzen hebben we gemaakt zodat het duidelijk is wat een variabele is en wat een functie call is.
Constante variabelen waarvan de inhoud nooit veranders, denk aan een api url 'https://url.com' gingen we in volledige capitalen schrijven.

##

#### Boilerplate
Ik heb de eerste bare bone boilerplate opgezet terwijl ik samen met [Leroy](https://github.com/SqueezyDough) de debrief aan het bespreken waren.
De eerste opzet van de boilerplate maakte gebruik van de volgende technieken

* Express server
* EJS Templating engine
* Nodemon
* ESM (ECMAScript module loader)

De boilerplate was ook door middel van het MVC (Model view controller) model opgezet waarin het model de representatie van de informatie definieert, de view de userinterface elementen definieert en de controller events verwerkt.

Nadat ik klaar was met het opzetten van de boilerplate en we klaar waren met het schrijven van de boilerplate zei [Leroy](https://github.com/SqueezyDough) dat hij liever express handlebars wou gebruiken als templating engine,
hij had hier meer ervaring mee en zou dit de volgende dag implementeren in de biolerplate. Ook had hij meer ervaring met Gulp en zou dit ook implementeren aangezien ik alleen ervaring had met webpack.

-----

## Dinsdag
Vandaag moesten we een user scenario schrijven en een design maken voor de eerste versie van de UI (user interface). Ook kregen we feedback op onze debriefing en verwerkte de opmerkingen van de opdrachtgever.

### Tasks
* come up with a look and feel
* making wireflowish structure
* making the first version of the design

##

#### Design / wireframe
Vandaag begon ik met het werken aan een eerste wireframe/design zodat we konden gaan beginnen met bouwen en al iets konden laten zien qua ui tijdens de bespreken met de opdrachtgever aankomende maandag.
Een van de design keuzes die tijdens het gehele project gehanteerd is is de gestippelde achtergrond, we zijn hier op gekomen omdat op medicijnen doosjes altijd braille staat voor mensen die blind zijn en wij onze applicatie zo toegankelijk mogelijk wouden maken leek ons dit een goed idee.

<details>
<summary>Design images v1</summary>
Home

![home-v1](https://user-images.githubusercontent.com/19706066/83005373-05c66e00-a011-11ea-854c-cff687155954.png)

Overview
![overview-v1](https://user-images.githubusercontent.com/19706066/83005524-2ee6fe80-a011-11ea-9dff-b6774d0b8e12.png)

Detail
![detail-v1](https://user-images.githubusercontent.com/19706066/83250945-2295a980-a1a9-11ea-9af0-0e581eb77526.png)
</details>

-----

## Woensdag
Vandaag ben ik bezig gegaan met het schrijven van de html en het maken van scss componenten.

### Taks
* Build html template
* Build scss components

##

#### HTML
Ik begon met het maken van de home page zodat we deze konden laten zien tijdens de meeting die voor maandag op de planning stond, dit was niet al te veel werk en was best snel gefixt.
Het enige waar ik een beetje research naar heb moeten doen is hoe ik het best de gestippelde achtergrond kon gaan fixen. Na te hebben gezocht naar een oplossing voor dit probleem kwam ik erachter
dat je dit door middel van svg patronen kon oplossen, ik vond een handig [artikel op css tricks](https://css-tricks.com/snippets/svg/svg-patterns/) die precies uitlegt hoe dit werkt en hoe je dit zelf kan toepassen.

```
<div class="svg-background">
  <svg>
    <pattern id="pattern" class="svg-background__pattern" x="0" y="0" width="15" height="15" patternUnits="userSpaceOnUse" patternContentUnits="userSpaceOnUse">
    <circle cx="3" cy="1" r="1" fill= "#888888" />
    </pattern>
    <rect class="svg-background__rectangle" x="0" y="0" fill="url(#pattern)" />
  </svg>
</div >
```

##

#### SCSS
Na het schrijven van de html ben ik aan de slag gegaan met de basic scss implementatie, dan moet je denken aan het opzetten van variabelen en standaard element styling zodat dit consistent blijft over de gehele applicatie.
Ik heb geprobeerd alles zo modulair mogelijk te schrijven, dit omdat het dan heel duidelijk is welke scss bij welke pagina's en componenten hoort. Ook hebben we ervoor gekozen om de Bem notatie te gebruiken,
dit is de block, element en modifier notatie. Een block is een op zich staande entiteit die betekenis heeft van zichzelf, een element is onderdeel van een block maar heeft op zich geen betekenis en een modifier is een flag op een block of element dat de opmaak verandert.

Voorbeeld van hoe 
<details>
<summary>Voorbeeld van de bem notatie</summary>

```
.voorbeeld {
  // Block styling here
  &__header {
    // Element styling here

    &._redtext {
      // Modifier styling here
    }
  }
}
```
</details>

-----

## Donderdag
Vandaag ga ik mij meer verdiepen in de OCR techniek van tesseract en ga hier een eerste setup van maken.

### Tasks
* Reading tesseract documentation
* Testing tesseract ocr
* Reading documentation about taking snapshots from camera live feed
* First implementation of tesseract

##

#### Snapshots maken van live camera feed

<details>
<summary>Snapshot maken van live video</summary>

Om een snapshot te maken van de live camera heb ik gebruik gemaakt van het canvas element, met het canvas element kan je een tekening schetsen die een base 64 string terug stuurt van de afbeelding.
Nadat ik de base 64 encoded string had stuurde ik die doormiddel van een post naar de server die de string omzette naar een image en in een temp folder opsloeg.

```javascript
function createSnapshot(video) {
  const canvas = document.createElement('canvas'),
    context = canvas.getContext('2d')

  canvas.width = video.offsetWidth
  canvas.height = video.offsetHeight
  context.drawImage(video, 0 ,0, video.offsetWidth, video.offsetHeight)

  const image_base64 = canvas.toDataURL('image/jpeg')

  const form_data = new FormData()
  form_data.append('file', image_base64)

  fetch('/upload-snapshot', {
    method: 'POST',
    body: form_data
  })
}
```

Om de data te ontvangen op de server moest ik de package multer gebruiken, multer maakt het mogelijk om multipart form data te ontvangen op je server.
In  de functie hieronder kan je zien hoe ik de image in een temp folder opsla door gebruik te maken van node fs.

```javascript
exports.snapshot = function(req, res) {
  const base64_data = req.body.file.replace(/^data:image\/jpeg;base64,/, '');
  writeSnapshot(base64_data, './temp') 
  res.send('Snapshot created')
}

function  writeSnapshot(base64_data, directory) {
  if(!fs.existsSync(directory)) {
    fs.mkdirSync(directory)
  }

  fs.writeFile(`${directory}/out.jpg`, base64_data, 'base64', () => {
  })
}
```
</details>

##

#### Tesseract
Tijdens het zoeken naar een OCR library kwamen we terecht op node tesseract. We zijn begonnen met het lezen van de documentatie en zagen dat de implementatie van de OCR zelf niet echt heel lastig zou worden.

<details>
<summary>Implamentatie tesseract</summary>

```javascript
export default function recogniseText(image_path) {
    const config = {
        lang: "eng",
        oem: 1,
        psm: 3,
    }

    tesseract.recognize(image_path, config)
    .then(text => {
        console.log("Result:", text)
    })
    .catch(error => {
        console.log(error.message)
    })
}
```
</details>

-----

## Vrijdag
Vandaag ging ik aan de slag met het schrijven van de template voor de medicijn scanner pagina. Ook namen we vandaag de tijd om de implementatie van tesseract te finaliseren voor de meeting voor maandag.

### Tasks
* Templating for medicine scanner page
* Finalizing tesseract implementation for feedback on Monday

##

#### Express handlebars
Tijdens het schrijven van de template voor de medicijn scanner pagina moest ik voor het eerst aan de slag met express handlebars, daarom heb ik eerst de documentatie gelezen en heb ik de basics geleerd.
De syntax was 10x duidelijker dan de ejs syntax die ik gewend was te gebruiken dus ik had het vrijwel gelijk onder de knie.

##

#### Tesseract finaliseren
Aan het einde van de dag had ik het voor elkaar gekregen om via de ocr een rvg nummer te kunnen detecteren en die te kunnen loggen in de console.

<details>
<summary>Rvg nummer detectie</summary>

```javascript
if (/\S/.test(recognised_text)) {
  const recognised_text_array = recognised_text.replace(/\s+/g,' ').split(' ')
  const rvg_index = recognised_text_array.findIndex(string => {

  return string.toLowerCase() === 'rvg'
  })

  if(rvg_index !== -1) {
    // Found an instance of RVG
    const suspected_rvg_number = recognised_text_array[(rvg_index + 1)]
  }
}
```
</details>
