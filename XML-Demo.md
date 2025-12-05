
An HTML example page demonstrating the usage and capabilities of the MPEG-H Browser UI. The demo renders the MPEG-H Browser UI for the given `asi.xml` scene config. Both the basic UI renderer theme, the extended UI renderer theme and custom UI renderer themes are supported. An overview of the features of the themes can be found here: [UI Themes](./UI-Themes)

# Instructions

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
   ../../libs/renderer/dist/web/mpeg-h-browser-ui-extended.js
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
4. **Audio scene configuration**

   Place an `asi.xml` file in the xml-demo folder which contains a valid `AudioSceneConfig`. This file will be used for rendering the audio scene. An example AudioSceneConfig can be found here: [MPEG-H-UI-manager-XML-format](https://github.com/Fraunhofer-IIS/mpeghdec/wiki/MPEG-H-UI-manager-XML-format#example-2-1)
5. **Custom labels** (optional)

   Update the [customLabels.json](https://github.com/Fraunhofer-IIS/mpeg-h-browser-ui/blob/main/apps/xml-demo/customLabels.json) file. you can include the labels for the UI elements in multiple languages. Example:

   ```
   "reset": {
        "en": "Reset",
        "de": "Zurücksetzen"
   }
   ```

   Depending on the UI renderer theme, the correct label will be used (default configuration: display the label in the most preferred language according to the browser language settings; if none matches, fallback to English).
6. **Custom style** (optional)

   Enable the import of customStyle.css in [index.html](https://github.com/Fraunhofer-IIS/mpeg-h-browser-ui/blob/main/apps/xml-demo/index.html). Customize the UI Style using the provided CSS variables in [customStyle.css](https://github.com/Fraunhofer-IIS/mpeg-h-browser-ui/blob/main/apps/xml-demo/customStyle.css).

# Serving the Application

Serve the root folder via an HTTP server of your choice. This is important because file loading will not work if accessed directly due to CORS limitations.

Now the UI can be used on the loaded audio scene, both with mouse and keyboard navigation.

# Default Remote Controls for Keyboard Navigation

* **Arrow Keys**: Navigate the current UI menu
* **'W' Key**: Select/OK action
* **'Q' Key**: Back action

The controls can be configured in the [index.js](https://github.com/Fraunhofer-IIS/mpeg-h-browser-ui/blob/main/apps/xml-demo/index.js) file:

```
const keyActions = {
  "ArrowDown": () => navController.performAction("down"),
  "ArrowUp": () => navController.performAction("up"),
  "ArrowLeft": () => navController.performAction("left"),
  "ArrowRight": () => navController.performAction("right"),
  "w": () => navController.performAction("select"),
  "q": () => navController.performAction("back"),
};
```

# MPEG-H Interactivity

For each UI interaction an ActionEvent is logged to the console and to an interactivity script, which can be downloaded via the download button to test with the [MPEG-H UI manager](https://github.com/Fraunhofer-IIS/mpeghdec/wiki/MPEG-H-UI-manager-example) simulating real-time interactivity.

# Limitations

Since the `asi.xml` only hosts static content, there is no real-time interaction possible in this demo. The demo should only show the usage of the library, and serve as a starting point for integration with the MPEG-H UI manager.

For a real integration, the `AudioSceneConfig` should be provided and updated by a MPEG-H UI Manager instance, which should also receive the generated `ActionEvent XML message` directly, in order to update the scene for the MPEG-H decoder instance and the `asi.xml`.

An overview is as shown in the following diagram:

![MPEG-H Browser UI integration with the MPEG-H UI manager](dec_ui_overview_browser_ui_3x.png)