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

TODO SCANNER TEMPLATE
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
