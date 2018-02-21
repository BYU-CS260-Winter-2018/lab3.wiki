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
	return true;
      }).catch(err => {
      });
    },
  }
});
```

Most of this you should be familiar with from the [Vue.js guide](https://vuejs.org/v2/guide/). We create an instance of Vue, tell it to control the DOM inside the tag with the `#app` CSS id, and setup some variables.

We also create a method, called `xkcd` to fetch the comic. This method uses the fetch API, JavaScript promises, and the new function syntax in ES6. To learn about promises, see this post on [asynchronous JavaScript](https://www.toptal.com/javascript/asynchronous-javascript-async-await-tutorial), up to and including the section on JavaScript promises. To learn about the new function syntax, see this [ES6 tutorial](https://codeburst.io/es6-tutorial-for-beginners-5f3c4e7960be).

The important thing to know here is that `fetch` returns a Promise, which gets resolved when the fetch completes. When it does, the code you place in `then` gets executed. This is what it means to have your JavaScript execute asynchronously. Anything placed after the `fetch` statement (after the final semicolon) is executed immediately after the call to `fetch`. The code inside `then` is executed only after the resource is actually fetched.

Once the `fetch` returns, we execute a function inside of `then`. This function takes one argument, `response`, and calls `response.json()` to convert it to JSON. Functions in a Promise chain must always return. The value that is returned is the parameters for the next `then` statement. Notice the second `then` also calls a function, which takes one argument, `json`, and uses this to update the value of `current`. This is called [Promise chaining](https://javascript.info/promise-chaining).

Here's an example of what the JSON looks like that is returned from the API:

```
{"month":"2","num":1958,"link":"","year":"2018","news":"","safe_title":"Self-Driving Issues","transcript":"","alt":"If most people turn into muderers all of a sudden, we'll need to push out a firmware update or something.","img":"https://imgs.xkcd.com/comics/self_driving_issues.png","title":"Self-Driving Issues","day":"21","imgRetina":"https://imgs.xkcd.com/comics/self_driving_issues_2x.png"}
```

To use this fetched data, modify `index.html` to insert the following after the `h1` tag:

```
      <img v-bind:src="current.img" v-bind:alt="current.alt">
```

This will bind the `src` and `alt` attributes to the appropriate pieces of the JSON that was returned.

## Waiting to load content

When you load data asynchronously, it is a good idea to display a message to the user in case this takes a long time. IN this step, we'll modify the code to do this.

First, in `script.js`, add a new `loading` variable to the data in the Vue instance. It should look like this:

```
  data: {
    number: '',
    current: {},
    loading: true,
  },
```

Second, modify the `xkcd` function to set and clear this variable:

```
    xkcd: function() {
      this.loading = true;
      fetch('https://xkcd.now.sh/' + this.number).then(response => {
	return response.json();
      }).then(json => {
	this.current = json;
	this.loading = false;
	return true;
      }).catch(err => {
      });
    },
```

Finally, modify `index.html` so that it uses this variable to show and hide a message:

```
      <div v-if="loading">
	<p>Loading...</p>
      </div>
      <div v-else>
	<img v-bind:src="current.img" v-bind:alt="current.alt">
      </div>
```

You should now be able to (briefly) see the loading message as the comic is loaded.

## Additional information about the comic

We should show some additional information about the comic. We can do this just inside of `index.html`:

```
	<h2>{{ current.safe_title}}</h2>
	<img v-bind:src="current.img" v-bind:alt="current.alt">
	<p><i># {{number}}, drawn on {{current.day}} {{month}} {{current.year}}</i></p>
```

We're also going to make a small change to the `xkcd` method in `script.js`, to keep track of the current comic number:

```
    xkcd: function() {
      this.loading = true;
      fetch('https://xkcd.now.sh/' + this.number).then(response => {
	return response.json();
      }).then(json => {
	this.current = json;
	this.loading = false;
	this.number = json.num;
	return true;
      }).catch(err => {
      });
```

Since we start with `number` being an empty string, this lets us set `number` to the current comic number once it is known.

We also want to compute a the name of the current month, since it is only given to us in numeric form. For this, we can use a computed property in `script.js`:

```
  computed: {
    month: function() {
      var month = new Array;
      if (this.current.month === undefined)
	return '';
      month[0] = "January";
      month[1] = "February";
      month[2] = "March";
      month[3] = "April";
      month[4] = "May";
      month[5] = "June";
      month[6] = "July";
      month[7] = "August";
      month[8] = "September";
      month[9] = "October";
      month[10] = "November";
      month[11] = "December";
      return month[this.current.month - 1];
    }
  },
```
This property simply translates the numeric representation of the month to a string representation.

Your code should now show the comic title, number, and date.

## 