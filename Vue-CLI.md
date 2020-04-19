Hope you have a project running with [Vue CLI](https://cli.vuejs.org/) already.

Create a file named `vue.config.js` in your project root.
Paste this code :
```js
// vue.config.js
const webpack = require('webpack')
const jQueryPath = 'jquery/dist/jquery.js';

module.exports = {
  configureWebpack: {
    plugins: [
      new webpack.ProvidePlugin({
        Vue: ['vue/dist/vue.esm.js', 'default'],
        jQuery: jQueryPath,
        $: jQueryPath,
        'window.jQuery': jQueryPath,
      }),
    ],
  }
}
```
Restart your dev server with `npm run serve`