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
`<!DOCTYPE html>
<html>

<head>
  <title>Reading Check</title>
  <link rel="stylesheet" href="styles.css">
</head>

<body>

  <div id="blockOne">
    <h1>Start the webcam and take a screenshot while reading the words below</h1>
    <h3 id="answer"></h3>
    <!-- <label>Take a snapshot of a person</label> -->
    <video width=745em height=600em id="video" controls autoplay></video>
    <div id="buttons">
      <button onclick="startWebcam();">Start WebCam</button>
      <button id="takeSnap" disabled>Take Snapshot</button>
      <button onclick="stopWebcam();">Stop WebCam</button>
    </div>
  </div>

  <h2 id="one"></h2>

  <div>
    <p>Image:</p>
    <canvas id="sourceImage"></canvas>
    <img id="spinner" src="loading.gif" alt="loading" class="hidden">
    <pre id="responseArea"></pre>
  </div>
  <script type="text/javascript" src="javascript.js"></script>
</body>

</html>`

Don't forget to edit the JS and CSS src link if you named it differently.

4. In the JS we will add the following:
`   // **********************************************
    // *** Update or verify the following values. ***
    // **********************************************

    var subscriptionKey = "d94bae39057c4748b0131ad90e1f676d";
    var endpoint = "https://westeurope.api.cognitive.microsoft.com/";
    var uriBase = endpoint + "face/v1.0/detect";
    var webcamStream;

    // Request parameters.
    var params = {
      "returnFaceId": "true",
      "returnFaceLandmarks": "true",
      "returnFaceAttributes": "age,glasses,exposure"
    };

    // ***********************************************************************
    // *** function startWebcam                                           ***
    // *** ask permision from user and start webcam, then                 ***
    // *** enable the button to take a snapshot                           ***
    // ***********************************************************************
    function startWebcam() {
      var vid = document.querySelector('video');
      // request cam
      navigator.mediaDevices.getUserMedia({
          video: true
        })
        .then(stream => {
          // save stream to variable at top level so it can be stopped lateron
          webcamStream = stream;
          // show stream from the webcam on te video element
          vid.srcObject = stream;
          // returns a Promise to indicate if the video is playing
          return vid.play();
        })
        .then(() => {
          // enable the 'take a snap' button
          var btn = document.querySelector('#takeSnap');
          btn.disabled = false;
          // when clicked
          btn.onclick = e => {
            takeSnap()
              .then(blob => {
                analyseImage(blob, params, showResults);
              })
          };
        })
        .catch(e => console.log('error: ' + e));
    }

    // ***********************************************************************
    // *** function takeSnap                                              ***
    // *** show snapshotimage from webcam                                 ***
    // *** convert image to blob                                          ***
    // ***********************************************************************

    function takeSnap() {
      // get video element
      var vid = document.querySelector('video');
      // get canvas element
      var canvas = document.querySelector('canvas');
      // get its context
      var ctx = canvas.getContext('2d');
      // set its size to the one of the video
      canvas.width = vid.videoWidth;
      canvas.height = vid.videoHeight;
      // show snapshot on canvas
      ctx.drawImage(vid, 0, 0);
      // show spinner image below
      document.querySelector('#spinner').classList.remove('hidden');
      return new Promise((res, rej) => {
        // request a Blob from the canvas
        canvas.toBlob(res, 'image/jpeg');
      });
    }

    // ***********************************************************************
    // *** function stopWebcam                                             ***
    // *** stop webcam                                                     ***
    // *** disable snapshot button                                         ***
    // ***********************************************************************

    function stopWebcam() {
      var vid = document.querySelector('video');
      vid.srcObject.getTracks().forEach((track) => {
        track.stop();
      });
      // disable snapshot button
      document.querySelector('#takeSnap').disabled = true;
    }


    // *****************************************************************************
    // *** function analyseImage                                                 ***
    // *** analyse image using cognitive services of Microsoft                   ***
    // *** img - image to analyse                                                ***
    // *** params - object containing params to send                             ***
    // *** processingFunction - name of function to call to process the response ***
    // *****************************************************************************

    function analyseImage(image, params, proccessingFunction) {

      // create API url by adding params
      var paramString = Object.entries(params).map(([key, val]) => `${key}=${val}`).join('&');
      var urlWithParams = uriBase + "?" + paramString;

      // do API call
      fetch(urlWithParams, {
          method: "POST",
          headers: {
            "Content-Type": "application/octet-stream",
            "Ocp-Apim-Subscription-Key": subscriptionKey
          },
          processData: false,
          body: image,
        })
        // then turn response into json
        .then(response => response.json())
        // then go to processingFunction
        .then(json => proccessingFunction(json))
        // show alert window if something goes wrong
        .catch(error => alert(error.message));
    }

    // Function working with the json

    function showResults(json) {

      // hide spinner image onto the canvas
      document.querySelector('#spinner').classList.add('hidden');
      // show results in responseArea
      document.querySelector('#responseArea').textContent = JSON.stringify(json, null, 2);

      var el = document.getElementById("answer");

      // Eyes are fine
      if (json[0].faceLandmarks.eyeLeftBottom.y - json[0].faceLandmarks.eyeLeftTop.y <= 13) {
        document.getElementById("answer").innerHTML = ("The textsize is not correct, try again")
        document.getElementById('one').style.fontSize = "larger"
        console.log("The textsize is not correct, try again")
      }
      // Your eyes are not fine
      else if (json[0].faceLandmarks.eyeLeftBottom.y - json[0].faceLandmarks.eyeLeftTop.y >= 13) {
        document.getElementById("answer").innerHTML = ("Your eyes are fine")
        el.classList.add("answerCorrect");
        console.log("Your eyes are fine")
      }
      // Have you considered wearing glasses? Not working yet
      else if (json[0].faceAttributes.glasses == "NoGlasses" && json[0].faceAttributes.age <= 30 && json[0].faceLandmarks.eyeLeftBottom.y - json[0].faceLandmarks.eyeLeftTop.y <= 13) {
        document.getElementById("answer").innerHTML = ("Have you considered wearing glasses?")
        console.log("Have you considered wearing glasses?")
      }

    }

    // Texts to read while taking a screenshot

    var displayText;
    displayText = Math.floor(Math.random() * 4 + 1);
    console.log(displayText);

    var displayTextArray;

    displayTextArray = [
      "AI will take over the world.",
      "Google is the world\'s biggest databank.",
      "AI is neither good nor evil. It's a tool. It's a technology for us to use.",
      "Even a cat has things it can do that AI cannot."
    ];

    var displayTextHere;
    displayTextHere = displayTextArray[displayText - 1];

    console.log(displayTextHere);

    document.getElementById("one").innerHTML = displayTextHere;`

5. To give it a nice look we will add the following CSS:
`  body {
    font-family: sans-serif;
    font-weight: lighter;
    background: black;
    color: white;
  }

  #blockOne {
    margin-left: auto;
    margin-right: auto;
    width: 46.6em;
  }

  #buttons {
    display: flex;
    justify-content: space-between;
  }

  label {
    display: block;
  }

  input,
  button {
    padding: .5em;
    margin: .2em;
    border-radius: .3em;
    font-family: sans-serif;
  }

  input {
    display: block;
    font-size: 1em;
  }

  button {
    font-size: .8em;
    background: rgb(238, 53, 53);
    color: white;
    border: none;
  }

  button:disabled {
    background: hsl(0, 82%, 82%);
    color: hsl(200, 30%, 90%);
  }

  img {
    max-width: 100%;
    display: block;
  }

  canvas {
    max-width: 100%;
  }

  .hidden {
    display: none;
  }

  /* Test for reading */
  #one {
    /* Placement */
    margin-left: auto;
    margin-right: auto;
    width: 46.6em;
    text-align: center;

    /* Style */
    font-size: 1em;
    font-weight: normal;
  }

  h3 {
    color: rgb(238, 53, 53);
    margin-bottom: 0em;
  }

  .answerCorrect {
    color: greenyellow;
  }

  .answerWrong {
    color: rgb(238, 53, 53);
    margin-bottom: 0em;
  }

  h1 {
    margin: 0.5em 0 0 0;
  }`

## Walking through the code
