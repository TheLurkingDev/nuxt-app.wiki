# Dynamic Routes with Parameters
* Create a component with a leading underscore to indicate to nuxt that it expects a parameter
  * `_id.vue`

* Access the parameter within the file

``` html
<template>
    <div>
        <h1>A single blogpost: {{ $route.params.id }}</h1>
    </div>
</template>
```

Navigation with `<nuxt-link>`

``` html
<nuxt-link to="/blog">Blogs</nuxt-link>
```

You can also pass in an object that defines the route name and its parameters
``` html
<nuxt-link to="{ name: 'posts-id', params: { id: related.id }">
```


Using `router-push` to navigate to parameterized route

``` html
data() {
    return {
      bid: ''
    }
  },
  methods: {
    onClick() {
      this.$router.push('/blog/' + this.bid);
    }
  }
```

# Custom Layouts & Errors

Using a Custom `Layout.vue`
* Create new vue file within `layouts` directory
* Specify new file with pages by using `layouts` property

``` html
export default {
  name: 'home',  
  layout: 'blogs'
}
</script>
```

Specify Custom Error
* Place within `layouts` folder and name file `error.vue`

Nuxt will use this as the default error message. Test by hitting a route not defined within the application.


Global CSS

This is applied to _all_ pages and layouts.
* Place these styles in separate files
* Add the paths to these files in `nuxt.config.js` in the `CSS[]` array

``` javascript
/*
  ** Global CSS
  */
  css: [
    '~/assets/myFile.css'
  ],
```

Note that these can be scss files; nuxt will automatically guess the file type by its extension and use the appropriate pre-processor. You will have to install the necessary webpack loaders if you want to use this feature.

_Any time that you make changes to `nuxt.config.js`, you must restart the development server._
