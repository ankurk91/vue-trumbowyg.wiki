## How to use `vue-trumbowyg` in Laravel Mix

Note: I assume that you have [Laravel Mix](https://github.com/JeffreyWay/laravel-mix) preinstalled.

**Configure `webpack.mix.js`**
```js
const webpack = require('webpack');
const path = require('path');

// You mix config may go here

mix.webpackConfig({
  resolve: {
    alias: {
      'jquery$': path.resolve(path.join(__dirname, 'node_modules', 'jquery')),
    }
  },
  plugins: [
    new webpack.ProvidePlugin({
      Vue: ['vue/dist/vue.esm.js', 'default'],
      jQuery: 'jquery',
      $: 'jquery',
      'window.jQuery': 'jquery',
    }),
  ],
});
```


### Missing icons?
* Try to disable image minification
```js
// webpack.mix.js
mix.options({
  imgLoaderOptions: {
    enabled: false
  },
});
```