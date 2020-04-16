### How to configure webpack

**Install file-loader**
```
npm install file-loader
```
**Configure `webpack.config.js`**
```js
import webpack from "webpack";
import webpack from "webpack";

module.exports = {
 // your existing config may go here
module: {
    rules: [
      {
        test: /\.(woff|woff2|eot|ttf|svg)(\?.*$|$)/,
        loader: 'file-loader?name=[name].[ext]?[hash]',
      }

    ]
},
  plugins: [
    new webpack.ProvidePlugin({
      Vue: ['vue/dist/vue.esm.js', 'default'],
      jQuery: 'jquery',
      $: 'jquery',
      'window.jQuery': 'jquery',
    }),
  ],
};
```

_webpack v3.x || v4.x_