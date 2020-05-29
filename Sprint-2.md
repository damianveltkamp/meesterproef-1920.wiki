# Monday
* Refactored tesseract implementation
* Tesseract implementation inside the browser
* Removed redundant tesseract implementation on server

<details>
<summary>Tesseract inside browser</summary>

Previously we posted the image to the server and handled the character recognition there. This is way slower then just handeling it al in the browser. So i started reading about the possibility of implementing tesseract in the browser.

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

# Wednesday
* Design interview with Koop
* Reading Algolia docs
* Reading Elasticsearch docs
* Algolia implementation for fast searching in api data
* Readme update

# Thursday
* Removed pictures of myself from the github repository
* Ajax implementation to fetch medicine cards according to the Algolia output
* Implemented overview cards inside the scan medicine route
* Implemented scanned text feedback with confidence score
* Implemented loading state