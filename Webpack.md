### How to configure webpack

** Install file-loader**
```
npm install file-loader
```
**Configure `webpack.config.js`**
```js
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
      Vue: 'vue',
      jQuery: 'jquery',
      $: 'jquery',
      'window.jQuery': 'jquery',
    }),
  ],
};
```

_webpack 3.5_