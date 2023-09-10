## Component Property Attributes (CPA)

Most components will need to provide a way for the parent code to interact with the component. When you deal with an `<img>` tag your code can set the `src` attribute or the `src` property. Your custom components will need this same level of interoperability.

This is done by allowing your component to interact to changes made to attributes and properties. In Evo we create these connections to attributes and properties by adding Component Property Attributes or CPAs. You add CPAs to your component by adding attributes into the `<component>` tag that start with a colon (__`:`__). These attributes will be transpiled into properties of the component class as well as attributes that are monitored by the component's `observedAttributes` callback.

CPAs are what Evo uses to be able to bind values into your DOM template. It is recommended that you **do not attempt to make changes directly to elements in the template.** Instead use CPAs to bind values into DOM properties and attributes or to conditionally show or hide parts of your template.

### Example:

``` xml
<component tag="special-thing" :message>
  <template>
    <p :text="message"></p>
  </template>
</component>
```

In the above example, the attribute `:message` in the `<component>` tag is a CPA and it will be transpiled into a public property called `message` in the component class. At the same time the component will observe changes made to the `message` attribute. If your code makes changes to the `message` attribute the class code will direct those changes to the component `message` property.

When you create a CPA you can also define the data type of the generated property as well as an optional default value.

The variable type names that can be used are `'arr'`/`'array'`, `'bool'`/`'boolean'`, `'date'`, `'int'`, `'num'`/`'number'`, `'obj'`/`'object'`, and `'str'`/`'string'` with the default type being `'string'`.

### Example

``` xml
<component tag="special-thing" :age="int:10" :name="str" :enable="bool:false">
  <template>
    <p>Hello <span :text="name"></span>.</p>
    <p>You are <span :text="age"></span> years old.</p>
  </template>
</component>
```

In the example above the CPA `age` will be a number value and will have a default value of `10`. Any value passed into `component.age` will be converted into a number. So `component.age = '33'` will store a numeric value of `33` and not a string of `"33"`. The CPA `enable` will be a boolean value with a default of `false`. Any value passed into `component.enable` will be converted into a boolean.

You can use HTML encoding in your default values. If you want to add a double quote in the default value it needs to be written as an HTML encoded value of `&quot;`. So, instead of writing the CPA like this: `:animals="arr:["cats","dogs"]"` which is invalid you would write it like this: `:animals="arr:[&quot;cats&quot;,&quot;dogs&quot;]"`.

### Example

``` xml
<component tag="special-list" :animals="arr:[&quot;cats&quot;,&quot;dogs&quot;,&quot;fish&quot;]">
  <template></template>
</component>
```

---

Below is an example component that has a CPA called `message`. This CPA is bound to the `textContent` of the `<h1>` tag in the `<tamplete>`. Each time your code changes the `message` attribute on this component the `message` property then the `textContent` of the `<h1>` tag will be set to that value.

### Example:

Your component definition:

```xml
<component tag="my-message" :message>
  <template>
    <h1 :text="message"></h1>
  </template>
</component>
```

Your HTML file that uses the component:

```html
<html>
<body>
  <my-message message="Initial Message"></my-message>
  <button onclick="changeMessage()">Change message</button>
  <script>
    const target = document.querySelector('my-message');
    function changeMessage() {
      target.message = "Second Message";
    }
  </script>
</body>
</html>
```

When the page first loads the message attribute for the `<my-message>` component will be set to `"Initial Message"`. When the user clicks on the button the code in the `changeMessage` function will set the value for `target.message` to `"Second Message"`. This, in turn, will change the `textContent` of the `<h1>` tag inside the component.

## Private CPAs

You can create private CPAs that are not accessible outside the component and are not settable by changing an attribute. These propertied are defined with a `#` like this `:#propName` These properties can not be set outside of the generated class. The component code can call the private getter and setter for these properties like this `const a = this.#propName;` or `this.#propName = 'something';`


### Updating your component's attributes

Many built in HTML elements have attributes and properties that affect each other. Some elements have attributes that set the property but the properties do not affect the attribute. For example, the `value` attribute of an `<input>` element is used to set the default value of the element. As the user types the `value` property changes but the attribute does not. When a `<form>` is reset then all `<input>` values are set back to the default value stored in the `value` attribute.

By default Evo generated properties do not change the attributes on the component. But changing the attribute will also change the property. This is exactly how the `<input>` element works.

Sometimes you may want a component property to set the attribute on your component. This is a common need for CSS. If you want your component's property to also set the attribute then your CPA needs to to include a `+` like this `:+show`. This tells Evo that as the property changes it also needs to set the associate attribute on the component. With the CPA `:+show`, when you set the component's `show` property it will also set the component's attribute `show`.