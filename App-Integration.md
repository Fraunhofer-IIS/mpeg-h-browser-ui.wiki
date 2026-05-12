
# Step-By-Step Guide: Integration of the MPEG-H Browser UI in an Android™ Application
This page outlines a practical step-by-step approach to embed the MPEG-H Browser UI in an Android™ application. It focuses on the WebView overlay and Java/Kotlin <-> JavaScript communication.
An overview of the integration is shown in the following diagram:

![MPEG-H Browser UI integration into Android™ application - overview.](WLApp_Integration.png)

## Preparing the MPEG-H Browser UI for Integration

1. Build the MPEG-H Browser UI package.
1. Create `index.js` + `index.html` based on the wlapp-demo example.
1. Copy the build output js files + the `index.html` \& `index.js` into the app assets folder.
1. Create a WebView overlay in your player activity.


## WebView overlay setup

* Use a root `FrameLayout` with the player view behind and a WebView overlay above it.
* Keep the overlay hidden when not needed and toggle visibility for interaction.
* Set the WebView background to transparent.


## Java/Kotlin <-> JavaScript communication

The JavaScript Example described in the following can be found in `apps/wlapp_demo/index.js`

### JavaScript functions in `index.js` 

Callback to forward MPEG-H ActionEvent XML messages to the Android™ application:
```
...
function onUiAction(action) {
  // call app callback here
  Android.sendCommand(action);
}
...
```

Dedicated key control function called from application to handle remote keys:
```
...
/**
 * Perform a navigation action.
 * @param {string} action "down", "up", "left", "right", "select" or "back"
 * @returns true if the action was handled by the navigation controller, false if not.
 */
function performKeyAction(action) {
  if (["down", "up", "left", "right", "select", "back"].includes(action)) {
    return navController?.performAction(action) ?? false;
  } else {
    return false;
  }
}
...
```

Function to receive MPEG-H AudioSceneConfig XML from application:

```
...
/**
 * Load the audio scene contents from a string or an ArrayBuffer.
 * @param {string | ArrayBuffer} asi audio scene to be loaded.
 */
async function loadAudioScene(asi) {
  repo.loadFromPayload(asi); // parse and render audio scene given from decoder
}
...
```

*NOTE: The full example for index.js + index.html prepared for integration into an Android™ application can be found in `apps/wlapp_demo.`*

### Android™ application side (Java/Kotlin)
Enable JavaScript in the WebSettings of the WebView:

```
...
WebSettings settings = webView.getSettings();
settings.setJavaScriptEnabled(true);
...
```

Receive MPEG-H ActionEvent XML messages from MPEG-H Browser UI:

```
..
/**
  * Define callback function for receiving MPEG-H ActionEvent XML messages
  * @param command String value containing the command
  */
@JavascriptInterface
public void sendCommand(String command) {
  // Send the received MPEG-H ActionEvent XML to MPEG-H UI manager instance
}
...
```

Register the JavaScript interface:

```
...
webView.addJavascriptInterface(this, "Android");
...
```

Send MPEG-H AudioSceneConfig XML to the WebView (MPEG-H Browser UI):

```
...
// receive MPEG-H AudioSceneConfig XML message
public void onMpeghASC(String asc_xml) {
  // pass to MPEG-H Browser UI 
  webView.loadUrl("javascript:loadAudioScene('" + asc_xml + "');");
}
```

Handle remote control key presses:

```
/**
  * This function handles the navigation with the remote control.
  * @param event KeyEvent
  * @return boolean Boolean value stating if the event could be handled
  */
private boolean handleKeyDownEvent(KeyEvent event) {
  int keyCode = event.getKeyCode();
  boolean handled = false;
  switch (keyCode) {
    case KeyEvent.KEYCODE_BUTTON_B:
    case KeyEvent.KEYCODE_BACK:
      webView.evaluateJavascript("(performKeyAction(\"back\")).toString()", value -> {
        if (value.equals("\"false\"")) {
          requireActivity().onBackPressed();
        }
      });
      handled = true;
      break;
    case KeyEvent.KEYCODE_DPAD_CENTER:
    case KeyEvent.KEYCODE_ENTER:
    case KeyEvent.KEYCODE_BUTTON_A:
      webView.loadUrl("javascript:performKeyAction(\"select\");");
      handled = true;
      break;
    case KeyEvent.KEYCODE_DPAD_DOWN:
      webView.loadUrl("javascript:performKeyAction(\"down\");");
      handled = true;
      break;
    case KeyEvent.KEYCODE_DPAD_UP:
      webView.loadUrl("javascript:performKeyAction(\"up\");");
      handled = true;
      break;
    case KeyEvent.KEYCODE_DPAD_LEFT:
      webView.loadUrl("javascript:performKeyAction(\"left\");");
      handled = true;
      break;
    case KeyEvent.KEYCODE_DPAD_RIGHT:
      webView.loadUrl("javascript:performKeyAction(\"right\");");
      handled = true;
      break;
    default:
      break;
  }
  return handled;
}
```
*NOTE: Full example implementation for communication between app Java code and MPEG-H Browser UI can be requested from Fraunhofer IIS.*

## Attributions
Android is a trademark of Google LLC.