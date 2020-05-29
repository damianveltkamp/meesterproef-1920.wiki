# Monday
Today we had a meeting with voorhoede, they pitched the project and gave us the information we needed in order to write a debriefing. 

## Tasks
* research tenserflow
* meeting with peers to discuss tenserflow and ai implementations
* helped with the debrief by discussing with Leroy
* discuss code conventions and best practises with Leroy
* setup boilerplate

# Tuesday
Today we needed to make a user scenario a design and add gulp to the boilerplate. We also got feedback on our debrief so we had to make a few changes.

## Tasks
* come up with a look and feel
* making wireflowish structure
* making the first version of the design

<details>
<summary>
Design images v1
</summary>
Home

![home-v1](https://user-images.githubusercontent.com/19706066/83005373-05c66e00-a011-11ea-854c-cff687155954.png)

Overview
![overview-v1](https://user-images.githubusercontent.com/19706066/83005524-2ee6fe80-a011-11ea-9dff-b6774d0b8e12.png)

Detail
![detail-v1](https://user-images.githubusercontent.com/19706066/83250945-2295a980-a1a9-11ea-9af0-0e581eb77526.png)
</details>

# Wednesday
* Build html template
* Build css components

# Thursday
* Reading tesseract documentation
* Testing tesseract ocr
* Reading documentation about taking snapshots from camera live feed
* First implementation of tesseract

<details>
<summary>Creating snapshots from video</summary>

To create a snapshot i used canvas to draw an image that returns a base 64 encoded string.
After getting the base 64 encoded string i posted it to the server, on the server it saved the image in a temp folder.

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

In order to receive the data on the server i needed to use the package multer, multer lets you send multipart form data to the server. In the function below you can see that i save the image in the temp folder using node fs.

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

# Friday
* Templating for medicine scanner page
* Finalizing tesseract implementation for feedback on Monday

In previous projects i started using ejs templating engine for express server, but this project we decided to make use of express handlebars. This is new for me so i had to learn the syntax and best practises for this templating engine.