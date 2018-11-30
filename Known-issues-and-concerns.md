## Vuetify
* It takes around 400 kb of space. 
* At some point try to use `a la carte Vuetify` to save space.

## Babel polyfill
* Because `babel polyfill` has been applied on `node_modules` folder, it takes extra around 80 kb of space.
* Try to figure out a way to use polyfills only for the required module.

## Axios
* IE 11 does not handle `header` tags in the request and throws an error.
* In future, if we have to add some custom header tag in the request, then we need to figure out a way for IE 11 to understand the `header` tags in the request.