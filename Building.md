### Technical Overview:
#### Building Moz-Ext-UltimaDark

This project now uses a build step for its popup and imageWorker components. Each has its own dependencies and build scripts managed through separate package.json files.
Prerequisites

    [Node.js](https://nodejs.org/) (v18 or newer recommended)
    [npm](https://www.npmjs.com/)

Steps
1. Clone the Repository

```bash

git clone https://github.com/ThomazPom/Moz-Ext-UltimaDark.git
cd Moz-Ext-UltimaDark

```
2. Install Main Dependencies

If you need libraries listed in the root package.json (for example, for development tooling or testing), run:

```bash

npm install

```
3. Build the popup Component

```bash

cd popup
npm install
npm run build
cd ..

```

Watch:
Same as build, but keeps running and rebundles automatically whenever you save source files.

```bash

npm run watch

```
This bundles popup.js into popup/bundle.js, along with required CSS and assets, using [esbuild](https://esbuild.github.io/).
4. Build the imageWorker Component

```bash

cd imageWorker
npm install
npm run concat
cd ..

```


This bundles image worker.

concat:watch:
Like concat, but keeps running and re-combines on changes.
```bash

npm run concat:watch
```

Notes

    Whenever you update JS, CSS, or other resources in the popup or imageWorker directories, rebuild using the steps above.
    For development, both directories provide a watch script  to automatically rebuild on file changes.
###  GitHub Repository:
UltimaDark's source code is hosted on GitHub here https://github.com/ThomazPom/Moz-Ext-UltimaDark/ . 


## Downloading the Built Extension

Pre-built packages of Moz-Ext-UltimaDark are available on the [Releases page](https://github.com/ThomazPom/Moz-Ext-UltimaDark/releases).  
You do not need to use GitHub Actions or search for workflow artifacts—simply download the latest `.zip` or release file directly from the Releases section.

### How to Get the Latest Build

1. Visit the [Releases](https://github.com/ThomazPom/Moz-Ext-UltimaDark/releases) page of this repository.
2. Find the most recent release at the top of the page.
3. Download the packaged extension file (typically a `.zip` or `.xpi` file).
4. Follow your browser’s instructions to load an unpacked extension on page about:debugging#/runtime/this-firefox

**Note:**  
If you want to build the extension yourself (for the absolute latest version, or for development), follow the manual build instructions above and tell me if they does not work.

---

