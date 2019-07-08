## Introduction
To ensure compatibility of our components in a defined set of browsers, we decided to transpile our ES6 JavaScript code so it can be interpreted by older browsers. For defining a set of browsers we use `browserslist` and the list is defined in `ui.apps/package.json`. The actual transpiling is taken care of by `babel` which is invoked by `webpack`. You can find the configuration in `ui.apps/webpack.config.js`. Using `webpack` also allows us to use [JavaScript modules](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Modules). 

## Clientlib Structure
To simplify and unify our webpack configuration, all clientlibs should be structured in the same way. Please follow the following structure:

| Folder | Contents |
| ------ | -------- |
| `/css` | CSS styles |
| `/js`  | Un-transpiled JavaScript |
| `/lib` | External JavaScript libraries, that should be embedded, but not transpiled |
| `/dist`| Transpiled JavaScript created by webpack |

## How To Use It
In `ui.apps` call `npm install` to install all runtime and development dependencies. To generate the clientlibs, run `npm run webpack:build`. This will transpile the JavaScript files in the `/js` folders and generate an `index.js` including source maps in the `/dist` folders. In the clientlib definitions `js.txt` only reference files from `/dist` and `/lib` folders.

Both operations are also executed as part of `mvn clean install`.