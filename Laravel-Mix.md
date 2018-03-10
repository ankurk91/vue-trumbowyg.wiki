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
mix.autoload({
    'jquery': ['$', 'window.jQuery', 'jQuery'],
    'vue': ['Vue','window.Vue'],   
  })
```

**Import this package in your vue component**
```html
<!-- Example.vue -->
<template>
  <div>
    <trumbowyg v-model="content"></trumbowyg>
  </div>
</template>

<script>  
  // Import this component
  import trumbowyg from 'vue-trumbowyg';
  
  // Import editor css
  import 'trumbowyg/dist/ui/trumbowyg.css';
   
  export default {    
    data () {
      return {
        content: '',       
      }
    },
    components: {
      trumbowyg
    }
  }
</script>
```
**Build**
```
npm run dev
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
_Laravel Mix v1.x || v2.x_