
Basic Theme |  Extended Theme
-------------------------|-------------------------
![](basic_example2.png)  |  ![](extended_example2_2.png)

Multiple UI Themes that can be customized in a large extent are provided. These themes support user interactivity with presets, audio element selections, prominence, azimuth and elevation control.

# Basic Theme
The Basic Theme displays all the currently available controls on one responsive and scrollable page.
Navigation and interaction is possible with the mouse or the keyboard in 4 directions (default: arrow keys).

## UI Examples
Example Scene 1 | Example Scene 2 | Example Scene 3 | Example Scene 4
-------------------------|-------------------------|-------------------------|-------------------------
![](basic_example1.png) |![](basic_example2.png) |![](basic_example3.png) |![](basic_example4_2.png)

# Extended Theme

The Extended Theme also gives access to all available interactivity controls of the audio scene, utilizing a user friendly approach by making the following responsive multiple submenus available via a menu bar. keyboard navigation is possible in 4 directions + selection + back. Mouse navigation is also supported.

![](extended_example2_1_crop.png) 


**1. Experience**

The active preset can be changed using the leftmost button, which is displaying the currently active preset.
 
**2. Language / Commentary**

Controls of the most important switchable group for exclusive audio element selection (e.g. picking a language) are available in the second submenu ("Language" or "Commentary" selection, based on the audio scene content).

**3. Voice accessibility / Music mix**

Prominence controls for the most important audio elements are made available in the third submenu ("Voice accessibility" or "Music mix").

**4. Advanced menu**

All selection, position and prominence controls and a reset button are available via the Advanced menu using the rightmost button.


## UI Examples
| Example Scene 1 
|-------------------------
|![](extended_example1_crop.png) 

<details>
  <summary>More Screenshots of the Extended Theme...</summary>

| Example Scene 2 | Example Scene 3 | Example Scene 4
|-------------------------|-------------------------|-------------------------
|![](extended_example2_1.png) |![](extended_example3_1.png) |![](extended_example4_1.png)
|![](extended_example2_3.png) |![](extended_example3_2.png) |![](extended_example4_2.png)
|![](extended_example2_2.png) |![](extended_example3_3.png) |
|![](extended_example2_4.png) |![](extended_example3_4.png) |![](extended_example4_3.png)
|![](extended_example2_5.png) |![](extended_example3_5.png) |![](extended_example4_4.png)

</details>
The currently active element is marked with a white dot.
The extended theme can be operated via a pointing device or via key navigation.
The currently highlighted element (in case of key navigation) is marked with a black background and a white shadow.

# Customization
The themes are highly customizable, both in CSS style, language and in their logical layout. 
apps/xml-demo/index.js shows the general initialization process of the Themes and some customization already applied. 

## CSS Style
The easiest method to customize the themes, is to override the default values of the used CSS variables.
An example custom stylesheet is available in apps/xml-demo/customStyles.css.

| Normal | Custom
|-------------------------------------------------|-------------------------------------------------
|![](basic_example2.png)|![](basic_example2_custom.png)
|![](extended_example2_4.png)|![](extended_example2_4_custom.png)

## Language Settings & i18n
To setup preferred languages, which are used for both UI themes, the following example shows how to grab the preferred languages from the browser settings and apply them to the currently active Theme of the MPEG-H Browser UI. 
```
let browserLangs = navigator.languages;
browserLangs = IIS_WMT.toBCP47Array(browserLangs);
// remove duplicates
browserLangs = [...new Set(browserLangs)];
viewManager.updateViewParam("preferredLabelLanguages", browserLangs);
```
The function viewManager.updateViewParam("preferredLabelLanguages", browserLangs);
overrides the current preferred language stack of the MPEG-H Browser UI, and supports an array of BCP47 primary tags as input (e.g. ["en", "fr"] would mean - first preference: English, second preference: French).


The first label of the Audio Scene that has the best match with the language stack will be used in the UI.
Also, Theme UI Labels can also be customized. 


This can be done by calling 
`
viewManager.updateViewParam("updateCustomLabels", customLabels)
`
(updating using the customLabels dictionary) or
`
viewManager.updateViewParam("overrideCustomLabels", customLabels)
`
(overriding with the customLabels dictionary).

customLabels must be a dictionary, each key corresponds to a specific UI Label, and each value is a dictionary of keys: language tags and values: translations. E.g.
```
{
  "commentary": {
    "en": "commentary",
    "es": "comentario",
    "fr": "commentaire",
    "pt": "comentário",
    "de": "Kommentar"
  },
  "advanced": { ... }
  ...
}
```
An example is included in apps/xml-demo/customLabels.json.


## All customization options available via the viewmanager

### Basic & Extended Theme
```
// update preferred languages
browserLangs: string[]
viewManager.updateViewParam("preferredLabelLanguages", browserLangs)
// update preferred languages
customLabels:
viewManager.updateViewParam("updateCustomLabels", customLabels)
viewManager.updateViewParam("overrideCustomLabels", customLabels)
```
### Extended Theme
When displaying language names based on language tags, display an endonym if possible (= Language name in the Language it represents).
```
useEndonyms: bool
viewManager.updateViewParam("useLanguageEndonyms", useEndonyms);
```
Change the preferred Kinds of Audio Elements and Audio Element Selections that should be available in the second and third menu:
```
preferredKindsStack: [string,KindM[],KindM[]?][];
// update preferred kinds for 2nd and 3rd submenu
viewManager.updateViewParam("kindFiltersElementSelections", preferredKindsStack)
viewManager.updateViewParam("kindFiltersProminence", preferredKindsStack)#
```