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
### HTML
In the HTML we will create two blocks. One is the actual application and the other the block is the one displaying the json.

### JS
In the Javascript file we have to connect to the API so that's what we are doing first.

After that we will request the parameters we wanna use, in this case we want to return faceLandmarks (set it to true or otherwise nothing will show up) and attributes. In our case interesting attributes are age and glasses.

The next step is to create a working webcam which can take a snapshot.

When we are done with creating the webcam we want to create a function which will help people test their eyes. This function will have three different states: 
1. You can see fine.
2. This font size is not big enough, try again.
3. Have you tried wearing glasses? (sadly not working)

You have to read something to test your eyes, we will create an array with certain texts. Every time someone takes the test again they will get a new sentence (in this case about AI, since that's what it is about).

### CSS
If you want to get your code styled add the [css](https://github.com/Fr3akyBeakyLike/canYouRead/blob/master/Readable%20for%20elder/styles.css)