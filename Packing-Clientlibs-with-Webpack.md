## Introduction
To ensure the compatibility of our components in a defined set of browsers, we decided to transpile our ES6 JavaScript code so it can be interpreted by older browsers. 

For defining a set of browsers we use [browserslist](https://github.com/browserslist/browserslist) and the list is defined in `ui.apps/package.json`. Our current browserslist query looks like this:
```
> 0.05%,
not dead,
not android 4.1,
not android 4.2,
not android 4.4,
not android 4.4.3,
not chrome 29,
not chrome 43,
not chrome 49,
not chrome 54,
not firefox 47,
not firefox 48,
not firefox 51,
not firefox 52,
not ios 8.1,
not ios 9.3,
not safari 5.1,
not safari 9.1
```
You can try it out [here](https://browserl.ist/) to see the resulting list of supported browsers.

The actual transpiling is taken care of by [babel](https://babeljs.io/) which is invoked by [webpack](https://webpack.js.org/). You can find the configuration in `ui.apps/webpack.config.js`. Using `webpack` also allows us to use [JavaScript modules](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Modules). 

## Clientlib Structure
To simplify and unify our webpack configuration, all clientlibs should be structured in the same way. Please follow the following structure:

| Folder | Contents |
| ------ | -------- |
| `/css` | CSS styles |
| `/js`  | Un-transpiled JavaScript |
| `/lib` | External JavaScript libraries, that should be embedded, but not transpiled |
| `/dist`| Transpiled JavaScript created by webpack |

## How To Use It
Each component brings its own clientlib. In `ui.apps` call `npm install` to install all runtime and development dependencies. To generate the clientlibs, run `npm run webpack:build`. This will transpile the JavaScript files in the `/js` folders and generate an `index.js` including source maps in the `/dist` folders. In the clientlib definitions `js.txt` only reference files from `/dist` and `/lib` folders.

Both operations are also executed as part of `mvn clean install`.

The generated clientlibs of the components are not included and loaded directly. It is recommended to use a container clientlib and embed the component clientlib parts. Projects generated with the archetype already include this.