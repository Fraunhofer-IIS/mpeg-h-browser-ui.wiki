
# Introduction

The Fraunhofer IIS MPEG-H Browser UI (**mpeg-h-browser-ui**) is a software component for rendering advanced user interfaces for the MPEG-H Audio standard as defined in [ISO/IEC 23008-3:2022](https://www.iso.org/standard/83525.html). Multiple customizable UI themes are provided, making the personalization features of MPEG-H Audio experienceable in modern browser environments.

For an overview of the complete MPEG-H Audio receiver ecosystem, see the [MPEG-H Audio Wiki](https://github.com/Fraunhofer-IIS/mpeg-h-audio/wiki).

# Quick Start
This repository contains a starting point in how to integrate the **mpeg-h-browser-ui** with the MPEG-H UI Manager, see [XML-Demo](XML-Demo),
and a integration guide for integration into an Android™ application, see [App-Integration](App-Integration).

Please visit [www.mpegh.com](https://mpegh.com) to learn more about MPEG-H Audio.

Example generated UI (Basic Theme) | MPEG-H Browser UI, UI manager & Decoder
-------------------------|-------------------------
![](basic_example2_crop.png)  |  ![](dec_ui_overview_browser_ui_3x.png)

# Supported architectures
The **mpeg-h-browser-ui** is based on modern web technologies and will therefore run on nearly any architecture, which supports today's web technologies (HTML5, JavaScript, CSS).

Integration support can be requested directly from [Fraunhofer IIS](https://www.iis.fraunhofer.de/en/ff/amm/broadcast-streaming/mpegh.html).

# Requirements

You need to have [git](https://git-scm.com/), [Node.js](https://nodejs.org/) (version \>= 20) and [pnpm](https://pnpm.io/) (version \>= 8) installed on your system. Also, for running the Demos, you need to have installed a HTTP server, e.g. npm [http-server](https://www.npmjs.com/package/http-server).

**mpeg-h-browser-ui** uses [pnpm](https://pnpm.io/) with [webpack](https://webpack.js.org/) (version \>= 5.90.1), to bundle the code together with style and vector graphics in compact .js files. Webpack and other dependencies will be automatically installed during the build process. For a list of all dependencies, please consult the package.json file(s).

# Build Process Instructions

1. Clone the project.

   ```
   $ git clone https://github.com/Fraunhofer-IIS/mpeg-h-browser-ui.git
   $ cd mpeg-h-browser-ui
   ```
2. (optional, if not done already) Install pnpm.

   Follow one installation method from [https://pnpm.io/installation](https://pnpm.io/installation)
   e.g. 
   ```
   $ npm install -g pnpm
   ```
3. Install dependencies.

   ```
   $ pnpm install
   ```
4. Build the project.

   ```
   $ pnpm build:all
   ```

Afterwards, the generated .js files can be found in ./ui-renderer/dist/web/

The command

```
$ pnpm build:libs_to_apps
```

can be used, to automatically copy all updated built code to the lib folders of all example demo pages.

# Examples

This repository provides the following demo example pages as an example integration of the **mpeg-h-browser-ui**:

**Fraunhofer IIS MPEG-H Browser UI XML Demo** - For further details, see [XML-Demo](XML-Demo).

**Fraunhofer IIS MPEG-H Browser UI REST Demo** - For further details, see [REST-Demo](REST-Demo).

**Fraunhofer IIS MPEG-H Browser UI WL-App Demo** - For further details, see [WL-App-Demo](WL-App-Demo).

# Integration Guide

For a detailed guide on how to integrate the MPEG-H Browser UI into an Android™ application, see [App-Integration](App-Integration).

# Structure of the MPEG-H Browser UI Codebase

In order to customize the MPEG-H Browser UI, an overview of its codebase structure is given in the following.
The MPEG-H Browser UI consists of the MPEG-H Browser UI Core Library and the MPEG-H Browser UI Renderer to render a given audio scene configuration using a specific rendering theme. 

The implementation follows an MVVM pattern (Model-View-ViewModel). 

**Class diagram** visualizing the structure (not fully complete):

![Class diagram of the MPEG-H Browser UI](classdiagram_mpeghbrowserui.png)

All Models are contained in the core library, all ViewModels and Views are contained in the ui renderer library.

The Core library provides...

* Model classes (Data Domain, composite structure), 
* SceneRepository (Connection layer e.g. XmlSceneRepository to the MPEG-H UI manager)
* Utility classes, e.g. conversion of ISO639 / BCP47 language tags.


The UI Renderer library provides...

* The ViewModel implementation (similar composite structure to the Model classes, provides concrete methods for use in Views and propagates Events);
* An abstract definition of a View (base for developing a theme)
* concrete View implementations:
* "Basic" Theme, providing a basic UI with no submenus
* "Extended" Theme, providing a UI with a "menu-bar" that has shortcuts to the most relevant settings.


The code is structured in folders as shown in the following diagram:

![Structure of the MPEG-H Browser UI code base](codebase_structure.png)

# Contributing

Contributions may be done through a pull request to the upstream repository.

- Create a fork based on the latest master branch.
- Apply changes to the fork.
- Add the author names to [AUTHORS.md](https://github.com/Fraunhofer-IIS/mpeg-h-browser-ui/blob/main/AUTHORS.md).
- Create a pull request to the upstream repository. The request must contain a detailed description of its purpose.

# Links

- [www.mpegh.com](https://mpegh.com)
- [Fraunhofer IIS MPEG-H Audio](https://www.iis.fraunhofer.de/en/ff/amm/broadcast-streaming/mpegh.html)

# Attributions
Android is a trademark of Google LLC.

# License

Please see the [LICENSE.txt](https://github.com/Fraunhofer-IIS/mpeg-h-browser-ui/blob/main/LICENSE.txt) file for the terms of use that apply to the software in this repository.

Fraunhofer supports the development of MPEG-H products and services by offering additional software, documentation, and technical advice. In addition, it operates the MPEG-H Trademark Program to ease interoperability testing of end-products. Please visit [www.mpegh.com](https://mpegh.com) for more information.

For more information, please contact amm-info@iis.fraunhofer.de