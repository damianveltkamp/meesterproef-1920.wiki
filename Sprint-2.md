# Monday
* Refactored tesseract implementation
* Tesseract implementation inside the browser
* Removed redundant tesseract implementation on server

<details>
<summary>Tesseract inside browser</summary>

Previously we posted the image to the server and handled the character recognition there. This is way slower then just handeling it al in the browser. So i started reading about the possibility of implementing tesseract in the browser. In the code below you see that i initialise the tesseract worker and i set its language to english. I then write a try catch block that will handle the recursiveness of this function.

I feed the base 64 string to the worker and the worker gives me an array of words as output. I do several checks on this wordlist to determine if a code has been successfully recognised, if thats not the case i throw an error and the function calls itself.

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

# Tuesday
* Code interview with Laurens
* Discussed a implementation of ai improvement with Leroy
* Visualised this implementation with a flow diagram

In order to make this project a little bit more challenging we decided to implement a ranking system for recognition of medicine names, we do this by calculating positive findings confirmed by the user
and comparing these with future searches.

<details>
<summary>Flow chart medicine recognition</summary>
Recognition flow start

![flow-chart-v1-flow-start](https://user-images.githubusercontent.com/19706066/83023546-54820100-a02d-11ea-81b4-aa99712fc7b8.jpg)

------

Recognizing medicine name flow

![flow-chart-v1-recognise-name-flow](https://user-images.githubusercontent.com/19706066/83023571-5cda3c00-a02d-11ea-9568-828ea07fc889.jpg)

------

Recognizing RVG code flow

![flow-chart-v1-recognise-rvg-flow](https://user-images.githubusercontent.com/19706066/83023595-64014a00-a02d-11ea-841e-e854756ca2ce.jpg)
</details>

# Wednesday
* Design interview with Koop
* Reading Algolia docs
* Reading Elasticsearch docs
* Algolia implementation for fast searching in api data
* Readme update

<details>
<summary>Algolia implementation</summary>

We decided to use the Algolia packages to search in our api data, we chose Algolia over Elasticsearch because the documentation was more clear and Algolia seems to give a faster response when you fire a search query.

In the algolia dashboard you can upload a json file with all your data and specify which fields you want to have searchable. You can also push new entries into your index using their api.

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
</details>

# Thursday
* Removed pictures of myself from the github repository
* Ajax implementation to fetch medicine cards according to the Algolia output
* Implemented overview cards inside the scan medicine route

# Friday
* Meeting with Laurens to discuss our bucket system
* Added loading state to scanner page
* Implemented scanned text feedback with confidence score
* Implemented loading state
