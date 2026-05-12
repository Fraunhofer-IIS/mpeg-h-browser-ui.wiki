# Fraunhofer IIS MPEG-H Browser UI Example Page (WL-App demo)

An example showing how to use the Fraunhofer IIS MPEG-H Browser UI in e.g. the Android™ application [MPEG-H WL-App](https://mpegh.lze-innovation.de/#:~:text=Download%20now-,MPEG%2DH%20WL%2DApp,-The%20MPEG%2DH).

This can be achieved by remotely hosting the contents of this demo using a web server and linking to it in the MPEG-H WL-App, as described on this page. This enables quick and easy live testing during development of the user interface.

It is also possible to embed the contents of this demo directly into an application. For more information, refer to [App Integration](./App-Integration.md).

The XMLSceneRepository is used to parse the audio scene obtained from the application. This information is then taken to generate the UI accordingly. Whenever the user interacts with the UI, an UI action is forwarded to the application. 

## Usage

1. **Build the core and UI renderer libraries & UI renderer themes**

   Follow the [Build Instructions](./Home#build-process-instructions).

2. **Copy built files** (optional)

   This step can be omitted if you used the build:libs_to_apps command for building.

   Copy the following files to the `lib` folder:

   ```
   ../../libs/renderer/dist/web/mpeg-h-browser-ui-core.js
   ../../libs/renderer/dist/web/mpeg-h-browser-ui-renderer.js
   ```

   Additionally, copy the desired UI renderer theme file to the `lib` folder, for example:

   ```
   ../../libs/renderer/dist/web/mpeg-h-browser-ui-basic.js
   ```
3. **Ensure correct imports in demo page**

   Make sure that the libraries and the desired theme files are imported in the index.html file:

   ```
   <!-- libraries: -->
   <script type="text/javascript" src="lib/mpeg-h-browser-ui-core.js"></script>
   <script type="text/javascript" src="lib/mpeg-h-browser-ui-renderer.js"></script>
   <!-- theme basic: -->
   <script type="text/javascript" src="lib/mpeg-h-browser-ui-basic.js"></script>
   <!-- or theme extended: -->
   <script type="text/javascript" src="lib/mpeg-h-browser-ui-extended.js"></script>
   ```

4. **Custom labels** (optional)

   Update the [customLabels.json](https://github.com/Fraunhofer-IIS/mpeg-h-browser-ui/blob/main/apps/rest-demo/customLabels.json) file. you can include the labels for the UI elements in multiple languages. Example:

   ```
   "reset": {
        "en": "Reset",
        "de": "Zurücksetzen"
   }
   ```

   Depending on the UI renderer theme, the correct label will be used (default configuration: display the label in the most preferred language according to the browser language settings; if none matches, fallback to English).

5. **Custom style** (optional)

   Enable the import of customStyle.css in [index.html](https://github.com/Fraunhofer-IIS/mpeg-h-browser-ui/blob/main/apps/rest-demo/index.html). Customize the UI Style using the provided CSS variables in [customStyle.css](https://github.com/Fraunhofer-IIS/mpeg-h-browser-ui/blob/main/apps/rest-demo/customStyle.css).

## Serving the Application

Serve the root folder via an HTTP server of your choice. This is important because file loading will not work if accessed directly due to CORS limitations.

Connect the device running the WL-App to the same network as your device, and make sure that the port that yout HTTP server is running on is not blocked by a firewall.

In the WL-App:
Go to settings -> MPEG-H -> UI -> select WebView as UI mode.
Set up your device as a new WebView source in. 
the URL needs to point to index.html, e.g. ```http://1.2.3.4:5678/apps/wlapp-demo/index.html```. The Name can be chosen freely. User and password can be left blank in most cases.


Now the UI will be available in the WL-App, both with touch and remote control navigation.
The displayed language of UI and audio scene labels is selected using the preferred language set up in the WL-App.

## Developer Guide

[App Integration](App-Integration) provides detailed instructions of the integration of the MPEG-H Browser UI into an Android™ application such as the [MPEG-H WL-App](https://mpegh.lze-innovation.de/#:~:text=Download%20now-,MPEG%2DH%20WL%2DApp,-The%20MPEG%2DH).

## Attributions
Android is a trademark of Google LLC.