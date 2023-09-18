# Evo-wc - Evolved Web Components

> Write only what you need to write and use the components everywhere.

## Introduction to Evo-wc

I am pleased to announce the initial release of [Evo-wc](https://www.evowc.com/home), where web development becomes an art of simplicity and efficiency. If you are a developer weary of complex frameworks, endless boilerplate code, large footprints, and debugging hassles, Evo might just be the game-changer you've been waiting for.

Evo-wc, also called Evo and short for Evolved Web Components, is not just another JavaScript framework. It's a build-time compiler that transforms straightforward XML files, that look a lot like HTML files, into native custom element web components that can be used everywhere, including your favorite front-end framework.

Because Evo generated components are based on the [Web Components](https://www.w3.org/wiki/WebComponents/) standard

## Evo's Key Advantages

Evo emerged from a pursuit of simplifying the development and debugging journey by stripping away the complex layers that often accompany traditional frameworks. By conducting the bulk of its intricate operations during the build phase, Evo ensures that its runtime components remain as streamlined and fast as possible. Below are some of the compelling reasons why Evo is a must-have in your toolkit:

* **Minimal Boilerplate:** With Evo, the mantra is "Write only what you need." Say goodbye to mountains of boilerplate code. Evo automates the tedious parts, allowing you to focus on the essence of your components.

* **Web Standards:** Evo harnesses the power of web standards. While you will need to learn Evo's rules, they're designed to be simple and intuitive, especially if you are familiar with web standards and other web frameworks. Evo doesn't reinvent the wheel; it streamlines it.

* **Efficiency:** Evo's build-time approach means that your components are optimized for performance right from the start. Say farewell to runtime complexities, and hello to a lean, efficient codebase.

* **Debugging Made Easy:** With Evo, debugging becomes a breeze. Errors surface directly in your code, saving you from the deep, convoluted layers of complex frameworks.

* **Guaranteed Consistency:** Evo ensures that your components function consistently across all scenarios. No more unexpected behavior or framework-specific quirks.

## The Evo Source File: Crafting Your Web Component

At the heart of Evo's simplicity and power lies the Evo source file. This XML, almost HTML, document is where you define the structure, behavior, and appearance of your web component. It's your canvas for creating custom elements that seamlessly integrate with your web application.

### Anatomy of an Evo Source File

An Evo source file contains the source code for one Web Component. At the top-most level you specify the name of your custom element using the `<component>` tag. You define attributes, such as the element's tag name and any Custom Property Attributes (CPAs), which allow you to pass data to your component.

``` html
<component tag="my-component" :prop1="int:42">
  <!-- Other component parts go here -->
</component>
```

* Template section: The `<template>` tag is your canvas for defining the visual structure of your web component. It might remind you of writing native HTML because, in many ways, it behaves similarly. Inside the `<template>`, you define the layout, elements, and content that will compose your custom component. This familiar approach to structuring your component's appearance ensures that developers, whether seasoned or new to Evo, can quickly grasp how to create intuitive and visually appealing elements. It's the cornerstone of Evo's simplicity: taking the best practices of HTML and extending them to empower you in building truly custom web components.

``` html
<component tag="my-component">
  <template>
    <!-- HTML content for your component -->
  </template>
</component>
```

* Styles section: In the `<style>` tag, you can add CSS rules to style your component. Evo offers flexibility in handling styles, whether it's for Shadow DOM elements or non-Shadow DOM components.

``` html
<component tag="my-component">
  <template>
    <!-- HTML content for your component -->
  </template>
  <style>
    /* Your component's CSS rules go here */
  </style>
</component>
```

* JavaScript class methods and properties: Within `<script>` tags, you define your component's behavior. This is where you create methods, define properties, and handle events. Evo encourages you to keep your logic organized and readable.

``` html
<component tag="my-component">
  <template>
    <!-- HTML content for your component -->
  </template>
  <script>
    // JavaScript logic for your component
  </script>
```

* Root-Level Script: Optionally, you can include a `<script root>` tag for code that should be placed at the top of the generated JavaScript file. This is useful for imports, declaring constants, or shared functions.

``` html
<component tag="my-component">
  <template>
    <!-- HTML content for your component -->
  </template>
  <script root>
    // Code placed at the top of the generated JavaScript file
  </script>
```

With these tags, your Evo source file becomes a powerful tool for crafting web components efficiently. It's a clean, declarative way to create custom elements that work seamlessly within your web applications.

### Defining Custom Property Attributes (CPAs)

CPAs are one of the fundamental building blocks of Evo that empower you to create dynamic web components with ease. CPAs provide a straightforward way to define monitored attributes and both public and private properties for your components, making data binding a breeze.

CPAs are defined within the `<component>` tag, allowing you to declare the properties and attributes for your Evo component. They consist of three essential parts: the property's **name**, an optional **type**, and an optional **default value**. Let's break down the structure of a CPA:

``` html
<component tag="my-component" :message="str:Hello Evo" :count="int:0">
  <!-- ... -->
</component>
```

In this example, we have two CPAs: `:message` and `:count`.

`:message` is defined as a `string` (str) with a default value of `"Hello Evo"`.
`:count` is defined as an `integer` (int) with a default value of `0`.

### Binding, Conditionals, and Looping

Evo simplifies your development journey by adhering to web standards while adding its own touch of elegance. Let's explore three fundamental features that make Evo truly remarkable: binding, conditionals, and looping.

**Binding:**

CPAs play a pivotal role in data binding within your component templates. You can effortlessly bind these to the properties and attributes of the elements in your template, allowing for dynamic updates as their values change. Here's how you can bind CPAs in your template:

``` html
<component tag="my-component"
  :message="str:Hello Evo"
  :count="int:0"
  :alt>
<template>
  <div :title="alt">
    <p :text="message"></p>
    <span :text="count"></span>
  </div>
</template>
</component>
```

In this snippet, we bind the `alt` CPA to the `title` property of the `<div>` tag, the `message` CPA to the `textContent` (`:text`) of the `<p>` element, and the `count` CPA to the `textContent` of a `<span>` element. As the values of these CPAs change, the corresponding elements in the DOM will have their properties automatically updated to reflect the new values.

CPAs simplify the process of connecting your component's logic to its presentation, making Evo an efficient and developer-friendly choice for building web components.

**Conditionals:**

Evo empowers you to conditionally show or hide elements in your DOM effortlessly. No need for intricate logic within your templates. With Evo, it's as simple as specifying a CPA as the value for the `$if` directive.

Here's a practical example:

``` html
<template>
  <span $if="found">Items found: <span :text="#count"></span></span>
  <span $if="!found">Nothing was found.</span>
</template>
```

Evo ensures that the elements are either included in the DOM or held outside of the DOM, depending on the condition. Say goodbye to verbose conditional logic, complex run-time logic, and hello to elegance.

**Looping:**

Looping in Evo is a breeze. It leverages keys, much like React, to establish connections between your data and the DOM. The result? Efficient updates that don't bog down your app's performance.

Consider this example with an array of items:

``` html
<component tag="my-looper" items="arr<MyThing>">
  <template>
    <div $for="items as item.uid">
      <span :text="item.count"></span> <span :text="item.name"></span>
    </div>
  </template>
</component>
```

Evo generates DOM clones for each item in the `array` and sets the appropriate DOM properties per item, ensuring minimal changes to the DOM when your data updates. This approach keeps your app running smoothly, even with extensive data manipulation.

## Getting Started with Evo

Now that you've caught a glimpse of Evo's prowess, you might be eager to dive in and start creating lightning-fast web components with ease. Great news—you are not alone! The Evo community is here to help you embark on this exciting journey.

The path to mastering Evo begins with a few simple steps:

* **Installation**: Start by installing Evo. You'll find detailed instructions on the [Evo website](https://www.evowc.com/get-started).

* **Folder Setup**: Organize your project by creating a folder for your Evo source files. This is where your Evo components will reside.

* **Component Definition**: Evo components are defined in HTML files using the `<component>` tag. Inside this tag, you'll structure your component with `<template>`, `<style>`, and `<script>` sections. _HTML file format works best for proper highlighting in editors._

* **Building Components**: Evo's magic happens when you build your components. A single entry in your `package.json` file is used to trigger the compilation of your components. Evo makes this process smooth and efficient.

* **Import and Use**: Once your components are built, import them into your HTML pages, and start using them like any other HTML element. No complex setup required.

**A more detailed description of getting started is found on the [Evo Getting Started page](https://www.evowc.com/get-started).**

## Getting Involved:

Evo is more than just a tool; it's a growing community of developers passionate about simplifying web development. Here's how you can get involved:

* **Documentation:** Explore Evo's documentation to grasp its full potential. You'll find comprehensive guides and examples to fuel your journey.

* **Contribute:** If you are excited about making Evo even better, consider contributing to the project. Whether it's bug fixes, feature requests, or code improvements, Evo welcomes your input on [GitHub](https://github.com/EvolvedWeb/evowc/issues
).

* **Share Your Experiences:** Join discussions, forums, or social media groups to share your experiences, insights, and projects built with Evo. Connect with fellow developers and learn from each other.

* **Stay Updated:** Keep an eye on Evo's updates and releases. As the project evolves, new features and optimizations are introduced regularly.

## Final Thoughts:

With Evo, you are not just adopting a tool; you are embracing a community dedicated to simplifying web component development. By choosing Evo, you are choosing speed, simplicity, efficiency, and elegance in your web projects. The journey is just beginning, and we can't wait to see the remarkable components you'll create.

The website https://www.evowc.com includes a easy to follow getting started page, examples, FAQ and documentation on how to use Evo. Included in the Evo-wc repo there are over 50 test and demo components you can review to help you understand how to write your own component.

Stay tuned for more Evo updates, and if you have any questions or thoughts, feel free to share. Evo is here to make web development a joyous experience, one component at a time.

> Evo was created in 2023 by Mike Collins who works for Software Technology Group as a developer and Practice Manager. I have been working as a developer for over 30 years and written code in dozens of languages.

---------------------------------------------------------------------------
**.**
---------------------------------------------------------------------------
**.**
---------------------------------------------------------------------------
**.**
---------------------------------------------------------------------------
**.**
---------------------------------------------------------------------------
**.**
---------------------------------------------------------------------------
**.**
---------------------------------------------------------------------------

Evo Unleashed: Realizing Its Power and Value

As we draw near to the culmination of our exploration into Evo, it's essential to emphasize the unmatched power and value this tool brings to the world of web development. Let's delve a little deeper into why you should seriously consider integrating Evo into your toolkit.

Efficiency Beyond Compare:
Evo is the epitome of efficiency in web component development. Traditional frameworks often require you to write extensive code and learn their intricate nuances. Evo takes a different path—it encourages you to "write only what you need." This means you invest your time and effort solely in crafting the specific functionality your project requires. No more boilerplate code, no more complex abstractions.

Native Web Components:
Evo's foundation is native web components, and this is a game-changer. It adheres to web standards, ensuring your components are highly interoperable across browsers. With Evo, your creations are robust, reliable, and can seamlessly fit into various projects without compatibility hiccups. It embraces the web as it was meant to be.

Swift and Lean Runtimes:
Evo's runtime is designed to be as minimalistic as possible. Unlike bulky frameworks that weigh down your application with heaps of runtime code, Evo keeps it lean. The generated components are optimized for size and speed. This results in faster load times, reduced memory consumption, and a smoother user experience.

Simplicity Meets Versatility:
Evo's approach to web components is refreshingly simple yet incredibly versatile. Binding data, applying conditionals, and looping through arrays—all of these tasks are straightforward with Evo. If you've used any modern framework, the transition will be seamless. Evo respects your time and your need for clean, maintainable code.

The Promise of Evo:
With Evo, the promise is clear. You'll write less code, debug more efficiently, and eliminate the complexities that often come bundled with other frameworks. Evo's focus is on doing the heavy lifting, allowing you to concentrate on the creative aspects of your project.

In a world where web development is often synonymous with complexity, Evo stands out as a beacon of simplicity and efficiency. It's a testament to the power of embracing native standards and optimizing for performance. Evo empowers developers to craft exceptional web components without unnecessary overhead.

So, whether you are starting a new project or looking to enhance an existing one, consider Evo as your trusty companion on this exciting journey. Your components will be snappier, your codebase cleaner, and your development experience more enjoyable.

As you embark on your Evo-driven adventures, remember that you are joining a growing community of developers who appreciate the elegance of simplicity in web development. Welcome to the Evo revolution.