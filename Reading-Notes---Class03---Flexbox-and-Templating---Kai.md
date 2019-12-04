Handlebars is a templating engine that lets you avoid using javascript in your html. 
Here is how to port it into your project: 
<script src="https://cdnjs.cloudflare.com/ajax/libs/handlebars.js/2.0.0/handlebars.js"></script>
Here is an example: 
<script id="address-template" type="text/x-handlebars-template">
  <p>You can find me in {{city}}. My address is {{number}} {{street}}.</p>
</script>

Double handlebars inputs the data directly
Triple handlebars inputs the html
Using {{}} brackets will result in escaped HTML: <button> Hello </button>

Using {{{}}} will leave the context as it is: Hello


<!-- people is looked up on the global context, the one we pass to the compiled template -->

  {{#each people}}

    <!-- Here the context is each individual person. So we can access its properties directly: -->
    <p>{{firstName}} {{lastName}}</p>

FLEX IS AMAZING

Really cute game:
https://flexboxfroggy.com/