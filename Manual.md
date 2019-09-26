## Installation
Cloning the project `git clone https://github.com/Fr3akyBeakyLike/Project-Tech.git`

installing node modules `npm install`

Enter your subscription key `var subscriptionKey = "YourSubscriptionKeyHere";`

## Introduction
If you want to learn how to make what I've made follow these steps:
1. Get your key
2. Starting guide
3. Walking through the code

## Get your key
Before you start you need to get a key to use the face API, you can buy one [here](https://azure.microsoft.com/en-us/pricing/details/cognitive-services/face-api/) or use the limited time free trial.

## Starting guide
The application is made with JS, json, HTMl and CSS. We will focus on these languages and nothing more.
1. Create a folder to put your work in. 
2. Create an HTML, CSS and JS file (for example: canYouRead.html, styles.css and scripts.js)
3. In the HTML we want to add the following:
[canYouRead.html](https://github.com/Fr3akyBeakyLike/canYouRead/blob/master/Readable%20for%20elder/CanYouRead.html) 
4. In the JS file we want to add the following:
[javascript.js](https://github.com/Fr3akyBeakyLike/canYouRead/blob/master/Readable%20for%20elder/javascript.js)
5. To make it look nice we will add some basic css:
[styles.css](https://github.com/Fr3akyBeakyLike/canYouRead/blob/master/Readable%20for%20elder/styles.css)

## Walking through the code
In the HTML we will create two blocks. One is the actual application and the other the block is the one displaying the json.

### Block 1
`<div id="blockOne">
    <h1>Start the webcam and take a screenshot while reading the words below</h1>
    <h3 id="answer"></h3>
    <!-- <label>Take a snapshot of a person</label> -->
    <video width=745em height=600em id="video" controls autoplay></video>
    <div id="buttons">
      <button onclick="startWebcam();">Start WebCam</button>
      <button id="takeSnap" disabled>Take Snapshot</button>
      <button onclick="stopWebcam();">Stop WebCam</button>
    </div>
  </div>`

### Block 2
`<div>
    <p>Image:</p>
    <canvas id="sourceImage"></canvas>
    <img id="spinner" src="loading.gif" alt="loading" class="hidden">
    <pre id="responseArea"></pre>
  </div>`

In the JS file we will start by updating your values, change your key to the one you have.
`var subscriptionKey = "YourKeyHere";`

We will request the following parameters:
`     var params = {
      "returnFaceId": "true",
      "returnFaceLandmarks": "true",
      "returnFaceAttributes": "age,glasses,exposure"
    };`