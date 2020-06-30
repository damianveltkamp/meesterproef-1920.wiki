## Maandag

### Task
* Name recognition script binding with clusters in database

### Clusters ophalen met gescande woorden
In onderstaande stuk code is te zien hoe ik de database search functionaliteit op de server afhandel. Eerst worden alle clusters opgehaald en schoon ik het object op door alleen de identifier terug te sturen.
Nu moet er gekeken worden welke woorden uit de OCR overeen komen met de clusters die we hebben in de database, dit doen we door middel van een pakketje genaamd string similarity.

#### String similarity
Dit paketje kan 2 strings vergelijken met elkaar en koppeld daar een score aan, deze score zit tussen de 0 en de 1. Met dit paketje kunnen we dus kijken of er woorden uit de OCR overeen komen
met clusters en kunnen door middel van de score bepalen welk cluster het best matched en dus waarschijnlijk het juiste medicijn zal bevatten.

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
-----

## Dinsdag

### Taken
* Templating update
* Flow chart refactor

##

### Templating
Vandaag heb ik kleine aanpassingen gedaan aan de template, het viel mij op dat de header niet helemaal lekker responsive was en dat de svg background voor een horizontal scroll bar zorgde.
Dit kwam doordat de svg een width van 100vw had en niet mee geschaald werd wanneer de browser kleiner gemaakt werd, dit gebeurde pas bij een reload van de website. Dit probleem heb ik verholpen
door een width van 100% er op te zetten en wat styling weg te halen dat niet meer nodig was.

Ook heb ik vandaag de styling van de scanner gefixt en heb ik de introductie tekst opgemaakt samen met de output van de ocr.

<details>
<summary>Scanner template</summary>

![scanner-templating](https://user-images.githubusercontent.com/19706066/86118421-0dc27380-bad1-11ea-8a6b-986c54cdf7c4.png)
</details>

##

### Flow chart refactor
Naarmate het project complexer is geworden voldeed de oude flow chart niet meer, de oude flow chart was niet volledig in de naam detecteren flow en deze heb ik dus aangepast
om voor de opdrachtgever een beter beeld van de functionaliteit te geven.

<details>
<summary>Flow start</summary>

##
![flowchart-starting-point](https://user-images.githubusercontent.com/19706066/84509505-168b0b00-acc4-11ea-845d-e329c5fa652c.jpg)
</details>

<details>
<summary>Medicijn naam herkennen flow</summary>

##
![recognise-medicin-name](https://user-images.githubusercontent.com/19706066/84509479-0d01a300-acc4-11ea-867a-c1793f124f07.jpg)

![find-matching-clusers](https://user-images.githubusercontent.com/19706066/84509492-1428b100-acc4-11ea-86d2-410d7b439ed6.jpg)
</details>

<details>
<summary>Registratie nummer herkennen flow</summary>

##
![recognize-registration-nmbr](https://user-images.githubusercontent.com/19706066/84509482-0f63fd00-acc4-11ea-9c58-63412d3bb25f.jpg)
</details>

-----

## Woensdag

### Taken
* Name recognition script retrieving medicine's
* Name recognition script additional words filtering for better results

### Additionele woorden filter
Momenteel wordt er alleen op 1 hoofd woord uit de OCR gezocht, dit zijn de woorden met een hoge confidence score en die met string similarity een hoge rating krijgen.
Echter kan er met de wat lager scorende woorden ook nog wat gedaan worden om de output naar de gebruiker te verbeteren.

In onderstaande code is te zien dat de medicijnen de we gevonden hebben uit het cluster dat het meest overeen komt met de OCR output nogmaals gefilterd word, maar dit keer op de additionele woorden.
Het kan namelijk zijn dat de OCR strepsils met een zekerheid van 90% heeft gescaned maar het woord honing met een zekerheid van 45%. Het woord honing komt dan niet door onze filter heen en wordt niet toegepast
in de eerste filter terwijl honing wel het resultaat kan verbeteren.

Er word hier ook door middel van string similarity gekeken of er woorden met elkaar overeen komen en het medicijn met de hoogste score wordt terug gestuurd naar de gebruiker.
```javascript
function additionalWordsFilter(medicines, additional_words) {
  const medicines_and_matched_rating = medicines.map(medicine => {
    if(additional_words.length > 1) {
      const matches = string_similarity.findBestMatch(medicine.title, additional_words)
      return {medicine: medicine, match: matches.bestMatch}
    } else {
      const matches = string_similarity.compareTwoStrings(medicine.title, additional_words[0])
      return {medicine: medicine, match: matches}
    }
  })

  const highest_rated_medicine = medicines_and_matched_rating.reduce(function(prev, current) {
    return (prev.match.rating > current.match.rating) ? prev : current
  })
  
  return {match: highest_rated_medicine.medicine, matched_on_additional: highest_rated_medicine.match.target}
}
```

## Donderdag

### Taken
* Additionele woorden output laten zien aan gebruiker

### Additionele woorden output
Nu de functionaliteit voor het extra filteren door middel van additionele woorden geschreven is moet de gebruiker te zien krijgen op welke woorden nou precies gezocht is en welk woord het hoofd woord
en welk woord het additionele woord is.

We hebben ervoor gekozen om het hoofd woord een groene background te geven en het additionele woord een grijze achtergrond om de importance aan de hand van de kleur duidelijk te maken aan de gebruiker.

<details>
<summary>OCR output additionele woorden</summary>

![additionele-woorden-output](https://user-images.githubusercontent.com/19706066/86118336-ec618780-bad0-11ea-9eeb-3929d8969e16.png)
</details>
