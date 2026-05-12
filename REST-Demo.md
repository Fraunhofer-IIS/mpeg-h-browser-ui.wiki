# Fraunhofer IIS MPEG-H Browser UI Example Page (REST demo)

An HTML example page showing the usage and capabilities of the implemented RESTSceneRepository of the Fraunhofer IIS MPEG-H Browser UI.

The RESTSceneRepository enables two-way synchronization of the current audio scene interactivity using a JSON notation.

The implemented JSON format is a proposed JSON format for application standards (such as the TV 3.0 standard in Brazil) as described here: [mpegh-ui-translator/json_schema](https://github.com/Fraunhofer-IIS/mpegh-ui-translator/tree/main/json_schema).

A given `AudioSceneConfig` as described in [MPEG-H UI Manager XML format](https://github.com/Fraunhofer-IIS/mpeghdec/wiki/MPEG-H-UI-manager-XML-format) might be translated to JSON objects by using the [MPEG-H UI Translator](https://github.com/Fraunhofer-IIS/mpegh-ui-translator).

These JSON files then can be served in a REST API and the RESTSceneRepository can be used to connect the REST Endpoint to the MPEG-H Browser UI (bidirectional, GET and POST).
The (serving) REST server itself is out of scope for this project.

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

4. **REST endpoint configuration**

   In the index.js file specify the REST Url by setting

   ```
   const restApiUrl = "http://localhost:8080/endpoint";
   ```

5. **Custom labels** (optional)

   Update the [customLabels.json](https://github.com/Fraunhofer-IIS/mpeg-h-browser-ui/blob/main/apps/rest-demo/customLabels.json) file. you can include the labels for the UI elements in multiple languages. Example:

   ```
   "reset": {
        "en": "Reset",
        "de": "Zurücksetzen"
   }
   ```

   Depending on the UI renderer theme, the correct label will be used (default configuration: display the label in the most preferred language according to the browser language settings; if none matches, fallback to English).

6. **Custom style** (optional)

   Enable the import of customStyle.css in [index.html](https://github.com/Fraunhofer-IIS/mpeg-h-browser-ui/blob/main/apps/rest-demo/index.html). Customize the UI Style using the provided CSS variables in [customStyle.css](https://github.com/Fraunhofer-IIS/mpeg-h-browser-ui/blob/main/apps/rest-demo/customStyle.css).

# Serving the Application

Serve the root folder via an HTTP server of your choice. This is important because file loading will not work if accessed directly due to CORS limitations.

Now the UI can be used on the loaded audio scene, both with mouse and keyboard navigation.

# Default Remote Controls for Keyboard Navigation

- **Arrow Keys**: Navigate the current UI menu
- **'W' Key**: Select/OK action
- **'Q' Key**: Back action

The controls can be configured in the [index.js](https://github.com/Fraunhofer-IIS/mpeg-h-browser-ui/blob/main/apps/rest-demo/index.js) file:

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
