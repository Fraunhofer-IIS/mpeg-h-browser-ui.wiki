
# Introduction

The Fraunhofer IIS MPEG-H Browser UI (**mpeg-h-browser-ui**) is a software component for rendering advanced user interfaces for the MPEG-H Audio standard as defined in [ISO/IEC 23008-3:2022](https://www.iso.org/standard/83525.html). Multiple customizable UI themes are provided, making the personalization features of MPEG-H Audio experienceable in modern browser environments.

This repository contains a starting point in how to integrate the **mpeg-h-browser-ui** with the MPEG-H UI Manager. Details: [XML-Demo](XML-Demo)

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

# Build process instructions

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

After the initial build, the command

```
$ pnpm build:libs_to_apps
```

can be used, to automatically copy all updated built code to the lib folders of all example demo pages.

# Example page

This repository provides the following demo example page as an example integration of the **mpeg-h-browser-ui**:

**Fraunhofer IIS MPEG-H Browser UI XML Demo** - For further details, see [XML-Demo](XML-Demo).

# Contributing

Contributions may be done through a pull request to the upstream repository.

- Create a fork based on the latest master branch.
- Apply changes to the fork.
- Add the author names to [AUTHORS.md](https://github.com/Fraunhofer-IIS/mpeg-h-browser-ui/blob/main/AUTHORS.md).
- Create a pull request to the upstream repository. The request must contain a detailed description of its purpose.

# Links

- [www.mpegh.com](https://mpegh.com)
- [Fraunhofer IIS MPEG-H Audio](https://www.iis.fraunhofer.de/en/ff/amm/broadcast-streaming/mpegh.html)

# License

Please see the [license.txt](https://github.com/Fraunhofer-IIS/mpeg-h-browser-ui/blob/main/license.txt) file for the terms of use that apply to the software in this repository.

Fraunhofer supports the development of MPEG-H products and services by offering additional software, documentation, and technical advice. In addition, it operates the MPEG-H Trademark Program to ease interoperability testing of end-products. Please visit [www.mpegh.com](https://mpegh.com) for more information.

For more information, please contact amm-info@iis.fraunhofer.de