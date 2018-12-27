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