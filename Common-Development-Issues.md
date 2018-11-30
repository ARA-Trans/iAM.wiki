# Issue in running app in IE 11
* To run the app in IE 11, we are using Babel for transpilation.
* By default Vue-Cli 3 does not transpile Vuetify code present in node_module. This causes Application to fail in IE 11
* To fix this, in `Babel.config.js` file, add `{
  "presets": [
    [
      "@vue/app", 
      {
        "useBuiltIns": "entry"
      }
    ]
  ]
}`
and import `import '@babel/polyfill'` in main.ts or main.js file.
* The above mentioned steps tells Babel to compile the ES6 code present in node_modules folder.
- Note: Because we are using Vue-Cli 3, we did not install `babel-polyfill` (It comes with Vue-Cli 3)
- For any older version of Vue-Cli first install `npm install babel-polyfill --save` and then configure `babel.config.js` and main.ts/main/js file