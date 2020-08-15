### one way data binding:
v-bind:value  =>shorthand=> :value 

### Two way data binding
v-model="email"

### Method and event handling

v-on:click="process" <br>
var vm = new Vue({ <br>
  el: '#app', <br>
  data: { <br>
  } <br>
  methods: { <br>
    process: function(){ <br>
      alert(''); <br>
    } <br>
}