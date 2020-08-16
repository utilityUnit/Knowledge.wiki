### one way data binding:
v-bind:value  =>shorthand=> :value 

### Two way data binding
v-model="email"

### Method and event handling

Note that we add an argument to the v-on directive, which will be the name of the event we want to handle (in this case, click).
Tip: the v-on directive has a convenient shorthand @ that can be used instead of v-on: like this: <button @click="clickHandler"></button>.

### Event modifiers
A common pattern in JavaScript apps is to handle a form submit manually rather than using the native functionality. To do this, you need to use the native preventDefault method of the submit event before running your form handling code, otherwise the page will be redirected before it has a chance to complete.

formHandler (event) {
  event.preventDefault();
  // form handling logic
}
Rather than doing this manually in your handler, Vue offers an event modifier to do this directly from the template. Note the modifier is added after the . in the directive:

<form @submit.prevent="formHandler"></form>

### v-cloak
Before Vue mount into the page, you can see the unparsed {{tags}} for a fraction of a second.
v-cloak is a attribute that you can add to a element you want to hide, while Vue is mounting.
Soon as Vue is ready, this attribute is removed. [v-cloak] {display: none}

### v-if v-else v-show
The main difference between the two is that, v-if - Only renders the element to the DOM if the expression passes. v-show - Renders all elements to the DOM and then uses the CSS display property to hide elements if the expression fails. v-show - Does not support v-else, v-else-if.

### Hook
they are a platform in Vue used to re-use logic between components


Each Vue instance goes through a series of initialization steps when it’s created - for example, it needs to set up data observation, compile the template, mount the instance to the DOM, and update the DOM when data changes. Along the way, it also runs functions called lifecycle hooks, giving users the opportunity to add their own code at specific stages.

For example, the created hook can be used to run code after an instance is created:

new Vue({
  data: {
    a: 1
  },
  created: function () {
    // `this` points to the vm instance
    console.log('a is: ' + this.a)
  }
})
// => "a is: 1"
There are also other hooks which will be called at different stages of the instance’s lifecycle, such as mounted, updated, and destroyed. All lifecycle hooks are called with their this context pointing to the Vue instance invoking it.

### Vue.js devtools

Install the extension and Allow access to file URLs

### Axios js to make ajax request

Axios is a promise-based HTTP client for the browser and Node. js. Axios makes it easy to send asynchronous HTTP requests to REST endpoints and perform CRUD operations. It can be used in plain JavaScript or with a library such as Vue or React.

### console.cl
It wont work if the preserve log option be on the chrome