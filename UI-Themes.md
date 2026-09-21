
Basic Theme |  Extended Theme
-------------------------|-------------------------
![](basic_example2.png)  |  ![](extended_example2_2.png)

Multiple UI Themes that can be customized in a large extent are provided. These themes support user interactivity with presets, audio element selections, prominence, azimuth and elevation control, and a reset button of the audio scene.

# Basic Theme
The Basic Theme displays all the currently available controls on one responsive and scrollable page.
Navigation and interaction is possible with the mouse or the keyboard in 4 directions + selection.

## UI Examples
Example Scene 1 | Example Scene 2 | Example Scene 3 | Example Scene 4
-------------------------|-------------------------|-------------------------|-------------------------
![](basic_example1.png) |![](basic_example2.png) |![](basic_example3.png) |![](basic_example4_2.png)

# Extended Theme

The Extended Theme also gives access to all available interactivity controls of the audio scene, utilizing a user friendly approach by making the following responsive multiple submenus available via a menu bar. keyboard navigation is possible in 4 directions + selection + back. Mouse navigation is also supported.

![](extended_example2_1_crop.png) 


**1. Experience**

The active preset can be changed using the leftmost button, which is displaying the currently active preset.
A selection of a preset resets that preset to its default state.
 
**2. Language / Commentary**

Controls of the most important switchable group for exclusive audio element selection (e.g. picking a language) are available in the second submenu ("Language" or "Commentary" selection, based on the audio scene content).
The menu will show language selection options, if the currently selected preset has switchable elements of content kinds
 - "2" (dialogue), 
 - "7" (voiceover), 
 - "8" (spokensubtitle), 
 - "9" (audiodescription/visually impaired) or
 - "11" (hearing impaired).

In language selection mode, by default the languages will be displayed as endonyms (e.g. "English", "Deutsch", "Português").

To display them in the current language of the user interface, call `viewManager.updateViewParam("useLanguageEndonyms", false)`.
The menu will show commentary selection options, if the currently selected preset has switchable elements of content kind "10" (commentary), 
and no switchable elements of content kinds 2, 7, 8, 9 or 11. In commentary mode, the labels of the elements will be used.

In both modes the last selected language via this submenu 2 will be made persistent between preset changes,
if the same language is not contained twice in the current selection.
If you wish to deactivate that language persistency, call `viewManager.updateViewParam("languagePersistency", false)`.

**3. Voice accessibility / Music mix**
Prominence controls for the most important audio elements (which are available for user interactivity) are rendered in this menu. In the first mode ("Voice Accessibility"), the controls will be available for all prominence controls of the current audio scene of the following content kinds:
 - "2" (dialogue), 
 - "7" (voiceover), 
 - "8" (spokensubtitle), 
 - "9" (audiodescription/visually impaired),
 - "10" (commentary) or
 - "11" (hearing impaired).

The second mode ("Music Mix") will be activated if the first mode would yield an empty menu. This mode displays all prominence controls for elements of content kind "3" (music) under the title "Music mix".

**4. Advanced menu**

All available selection, position and prominence controls are available via the Advanced menu using the advanced menu button.
This menu is available if the currently active preset has any interactivity.

**5. Reset button**

The reset button is directly available in the menu bar since release 2.3.0.
The rightmost button resets the whole audio scene to the default state.


## UI Examples
| Example Scene 1 
|-------------------------
|![](extended_example1_crop.png) 

<details>
  <summary>More Screenshots of the Extended Theme...</summary>

| Example Scene 2 | Example Scene 3 | Example Scene 4
|-------------------------|-------------------------|-------------------------
|![](extended_example2_1.png) |![](extended_example3_1.png) |![](extended_example4_1.png)
|![](extended_example2_2.png) |![](extended_example3_2.png) |![](extended_example4_2.png)
|![](extended_example2_3.png) |![](extended_example3_3.png) |
|![](extended_example2_4.png) |![](extended_example3_4.png) |![](extended_example4_3.png)
|![](extended_example2_5.png) |![](extended_example3_5.png) |![](extended_example4_4.png)

</details>

The currently active element is marked with a white dot.
The extended theme can be operated using a pointing device or via keyboard / remote navigation.
It is not recommended to use both pointer and keyboard / remote navigation at the same time.
The currently highlighted element by the key navigation is marked with a black background and a shadow.
The parent button of the currently opened menu is marked in dark grey.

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

## Language Settings & Internationalization (i18n)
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


The first label of the audio scene that has the best match with the language stack will be used in the UI.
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


## All Customization Options Available via the Viewmanager

### Basic & Extended Theme
```
// update preferred languages
// browserLangs: string[]
viewManager.updateViewParam("preferredLabelLanguages", browserLangs);
// update custom labels
// customLabels: Record<string, Record<string, string>>
viewManager.updateViewParam("updateCustomLabels", customLabels);
viewManager.updateViewParam("overrideCustomLabels", customLabels);
```
### Extended Theme
Whether to keep the language setting (using the second submenu) persistent, when switching presets:
```
// useLanguagePersistency: bool
viewManager.updateViewParam("languagePersistency", useLanguagePersistency);
```
When displaying language names based on language tags, display an endonym if possible (= Language name in the Language it represents).
```
// useEndonyms: bool
viewManager.updateViewParam("useLanguageEndonyms", useEndonyms);
```
Change the preferred Kinds of Audio Elements and Audio Element Selections that should be available in the second and third menu:
```
// kindFiltersElementSelections: [string,KindM[],KindM[]?][];
// kindFiltersProminence: [string,KindM[],KindM[]?][];
// Descending priority filters, matching specific content kinds.
// The first tuple yielding a match (see example below) will be used.
// structure of each tuple: 
// [0]: string - name
// [1]: KindM[] - Required array of kinds to search for. Search for audio elements of these kinds in the current preselection
// [2]: (optional) KindM[] - Optional array, append audio elements of these kinds to matches if some were found previously (not used in the following example)

// update preferred kinds for 2nd and 3rd submenu (selection and prominences)
kindFiltersElementSelections = [
  // first prio: language (displays languages)
  [
    "language",
    [
      new KindM("2", "mae_contentKind"), // dialogue
      new KindM("7", "mae_contentKind"), // voiceover
      new KindM("8", "mae_contentKind"), // spokensubtitle
      new KindM("9", "mae_contentKind"), // audiodescription/visually impaired
      new KindM("11", "mae_contentKind"), // hearing impaired
    ],
  ],
  // second prio: commentary (displays labels)
  [
    "commentary",
    [
      new KindM("10", "mae_contentKind"), // commentary
    ],
  ],
]
kindFiltersProminence = [
  // first prio: voice accessibility
  [
    "voice_accessibility",
    [
      new KindM("2", "mae_contentKind"), // dialogue
      new KindM("7", "mae_contentKind"), // voiceover
      new KindM("8", "mae_contentKind"), // spokensubtitle
      new KindM("9", "mae_contentKind"), // audiodescription/visually impaired
      new KindM("10", "mae_contentKind"), // commentary
      new KindM("11", "mae_contentKind"), // hearing impaired
    ],
  ],
  // second prio: music
  [
    "music",
    [
      new KindM("3", "mae_contentKind"), // music
    ],
  ],
]
viewManager.updateViewParam("kindFiltersElementSelections", preferredKindsStack);
viewManager.updateViewParam("kindFiltersProminence", preferredKindsStack);
```

The selection menu will display elements of content kinds 2,7,8,9 and 11 in language mode (show languages in menu). If none of these are found, it will display elements of content kind 10 in commentary mode (show labels in menu).
The prominence menu will display sliders of elements of content kinds 2,7,8,9,10 and 11 in voice accessibility mode. If none of these are found, it will display elements of kind 3 in music mode.