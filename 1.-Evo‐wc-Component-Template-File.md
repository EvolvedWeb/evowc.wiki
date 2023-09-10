## Component Template File

The component template file is the source file for Evo component. It is based on XML. _We recommend using the `.html` file extension since editors handle color coding better._ Your component is defined using a `<component>` element. You must include the `tag="component-name"` attribute in the `<component>` element.

```html
<component tag="my-element">
</component>
```

Evo-wc transpiles the component template file into a standards based custom element using a JavaScript class placed into a `.js` file.  

## Child tags

Inside the `<component>` element Evo-wc supports four inner tags. They are:

* `<template>` - The HTML for this component.
* `<style>` - The CSS for this component.
* `<script>` - Custom JavaScript for this component.
* `<import>` - List needed imports at the top of the generated JavaScript file.

> There are two versions of the `<script>` tag. `<script>` is for the member code of the generated class. And `<script root>` is for code placed outside of the class. `import`, `export` or non-class related code goes in here.

The minimal component is made up by using both the `<component>` and `<template>` tags like this:

``` xml
<component tag="my-tag">
  <template>Hi</template>
</component>
```

Here is an example HTML file that uses your generated component:
``` html
<html>
<body>
  <h1>Example file</h1>
  <my-tag></my-tag>
  <script type="module">
    import './js/components/MyTagElement.js';
  </script>
</body>
</html>
```