## How to use `vue-trumbowyg` in Laravel Mix

Note: I assume that you have [Laravel Mix](https://github.com/JeffreyWay/laravel-mix) preinstalled.

**Install this package**
```
# npm
npm install vue-trumbowyg --save

# Yarn
yarn add vue-trumbowyg
```
**Configure `webpack.mix.js`**
```js
const webpack = require('webpack');
const jQueryPath = 'jquery/dist/jquery.js';

// You mix config may go here

mix.webpackConfig({
  module: {
    resolve: {
      alias: {
        'jquery$': jQueryPath,
      }
    },
  },
  plugins: [
    new webpack.ProvidePlugin({
      Vue: ['vue/dist/vue.esm.js', 'default'],
      jQuery: jQueryPath,
      $: jQueryPath,
      'window.jQuery': jQueryPath,
    }),
  ],
});
```


### Missing icons
* Try to disable image minification
```js
// webpack.mix.js
mix.options({
  imgLoaderOptions: {
    enabled: false
  },
});
```