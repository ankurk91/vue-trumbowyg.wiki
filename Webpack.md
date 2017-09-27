### How to configure webpack

**Configure `webpack.config.js`**
```js
module.exports = {
 // your existing config may go here
  plugins: [
    new webpack.ProvidePlugin({
      Vue: 'vue',
      jQuery: 'jquery',
      $: 'jquery',
      'window.jQuery': 'jquery',
    }),
  ],
};
```

_webpack 3.5_