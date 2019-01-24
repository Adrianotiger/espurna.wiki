The web app is in the [App folder](../tree/dev/code/app)

You can modify it and it works immediately if you want try it on your computer.

## Web App structure
There are some JavaScript files in the JS folder, some StyleSheets in the css folder and the index.html file. As it must be packed to a single file, all images must be converted to base64-strings, if you want use some. But it would be better if you don't use images at all, to have a compact code.

You can add other js and other css but not more. The icon and the App manifest (so it can be started as app on Android and iOS) is already encoded as base64 string inside the index.html file.

## 'Compile' the web app
Inside the app directory, you will find a page called combine.html, open this page to compress everything. It is a simple html with a script that will do this for your:
- search all js and css used in your index.html
- integrate all js and css inside your index.html
- compress a little bit the file, removing comments and white spaces
- compress the file with gzip (with pako library)
- create a hex-array
- write the hex-array as Arduino-variable inside a textbox

Once the text with the array was created, you can copy it and replace the content in the 'app.h801.html.gz.h' file in the [static folder](../tree/dev/code/espurna/static).

Now you just need to compile again your Arduino-project and the new app will be copied inside the flash.