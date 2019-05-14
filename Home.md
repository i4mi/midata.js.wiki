## Installation

**1.** Register your application in the midata developer backend (see [here](https://test.midata.coop/#/developer/guide "MIDATA Developer Guide")).

**Important**: Use `http://localhost/callback` as redirect URI.
***
**2.** Create your IONIC project using the command `ionic start %YOUR_PROJECTNAME% blank`

where `%YOUR_PROJECTNAME%` is the name of your IONIC project. 

**Note:** For IONIC 2 projects append `--v2` at the end of the command.
***
**3.** Install the library

### npm
`$ npm install https://github.com/i4mi/midata.js --save`
### bower
`$ bower install midata.js --save`

# USING IT WITH IONIC 4
Using the midataJS in Ionic 4 can cause problems (because low maintenance). Most of the time the problem is that installing the library also installs its `node_modules`. This breaks the build and throws following error message:
>  ERROR in node_modules/@angular/core/src/render3/ng_dev_mode.d.ts(9,11): error TS2451: Cannot redeclare block-scoped variable 'ngDevMode'.
node_modules/midata/node_modules/@angular/core/src/render3/ng_dev_mode.d.ts(9,11): error TS2451: Cannot redeclare block-scoped variable 'ngDevMode'.

You can now either try to prevent the installing of these `node_modules` by **googling** or **manually delete it ever time**.

**BUT WAIT**, there is a simple but not so beautiful workaround:
1. create a file named `before-build.js` (or how you like it `[FILENAME].js`) in your main directory (or inside any folder you want `[DIR]`).
2. Install the plugin `rimraf` by entering `npm i rimraf` in the console (of the project) and press enter.
3. Add following few lines of codes to it. _When the file is not created inside the main directory, you have to navigate out of the subfolder(s) (string in sync function call)_.
```javascript
module.exports = function() {
    var rimraf = require("rimraf");
    console.log('Now removing node_modules form midata library');
    rimraf.sync("./node_modules/midata/node_modules");
    console.log('Removed node_modules successfully');
}
```
4. Add following few lines inside the `ionic.config.json`
```json
"hooks": {
    "build:before": "./before-build.js"
  }
```
5. And finished

***



[<img align="right" width="100" height="100" src="https://image.flaticon.com/icons/svg/108/108324.svg">](https://github.com/i4mi/midata.js/wiki/1.-Initialize-(IONIC-2-&-3))
