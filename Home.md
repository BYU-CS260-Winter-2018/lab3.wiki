# Lab 3 Tutorial

This tutorial will walk you through Lab 3, which builds a website for browsing the [xkcd comic](https://xkcd.com/).

## Loading data from an API

The first step is to load data from the XKCD API. We've done this with jQuery before, but this time we're going to use the JavaScript [fetch API](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API). This is relatively new (about 2015), and offers similar features as jQuery, so we don't have to load an additional library. I recommend this [blog article by David Walsh](https://davidwalsh.name/fetch) for an introduction on how it works.

One complication is that the [official XKCD API](https://xkcd.com/json.html) does not use CORS, so this will result in a CORS error. To avoid this, we'll use an [unofficial, but CORS-enabled XKCD API](https://github.com/mrmartineau/xkcd-api).

The first step is to modify `script.js` to setup our Vue instance and fetch the latest XKCD comic:

```
var app = new Vue({
  el: '#app',
  data: {
    number: '',
    current: {},
  },
  created: function() {
    this.xkcd();
  },
  methods: {
    xkcd: function() {
      fetch('https://xkcd.now.sh/' + this.number).then(response => {
	return response.json();
      }).then(json => {
	this.current = json;
      }).catch(err => {
      });
    },
  }
});
```

Most of this you should be familiar with from the [Vue.js guide](https://vuejs.org/v2/guide/). We create an instance of Vue, tell it to control the DOM inside the tag with the `#app` CSS id, and setup some variables.

We also create a method, called `xkcd` to fetch the comic. This method uses the fetch API, JavaScript promises, and the new function syntax in ES6. To learn about promises, see this post on [asynchronous JavaScript](https://www.toptal.com/javascript/asynchronous-javascript-async-await-tutorial), up to and including the section on JavaScript promises. To learn about the new function syntax, see this [ES6 tutorial](https://codeburst.io/es6-tutorial-for-beginners-5f3c4e7960be).

The important thing to know here...