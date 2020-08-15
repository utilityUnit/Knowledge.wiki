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