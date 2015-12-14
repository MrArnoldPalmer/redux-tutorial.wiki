# Clever Title

This repository will walk you through building a basic client side web application using redux to control global state and react for updating the dom based on that state. There will be a series of wiki docs that correspond to tagged repo commits that will explain our thinking step by step.  

---

## How to use this repo
I suggest creating your own git repository where you write the application code as you go along. You can download this repository and compare the source to your own as needed. Everyone has their own style and convention so feel free to tweak things as you see fit. The importance of this tutorial lies in the general concepts that redux and react support and can be applied to other web frameworks.

## Concepts
There will be alot of big javascript concepts covered through this tutorial. I will summarize a few up front so you know what to expect. These are general explanations and links to further reading will be provided.

### 1. Redux
Redux describes itself as 'a predictable state container for JavaScript apps.' Redux gives you a central location to store the current state of your application. This central data store and unidirectional data flow makes your application state and its mutation more predictable, testable, and scale-able. Redux borrows ideas from CQRS and Flux and the ideas behind it are much bigger than the library itself. The documentation is top notch and I recommend reading through the introduction section at [http://redux.js.org/](http://redux.js.org/), especially the [motivation](http://redux.js.org/docs/introduction/Motivation.html) and [three principles](http://redux.js.org/docs/introduction/ThreePrinciples.html) section.

### 2. React
[React](https://facebook.github.io/react/) is often described as the 'V' in 'MVC'. We are going to use it to update the DOM whenever a state change happens. Redux can be used with other front end frameworks including Ember and Angular. Both Ember 2+ and Angular 2.0 are borrowing heavily from the React way of application building so a lot of the general principles will cross over to these frameworks. I have chosen React as I find it simple to pick up and easy to use for our purposes. Though we could easily use Redux and write the same application without any of these frameworks just using JavaScript. I also believe that the future of the web lies in [Web Components](http://webcomponents.org/) which are native browser features the allow for encapsulated custom DOM elements similar to React components. Angular 2.0 and Ember 2+ once again are implementing a similar architecture.

### 3. EcmaScript 2015 a.k.a. ES6
ES6 is a set of new native javascript features that have been finalized since June 2015. Browser support is quickly rising but for now we will be using [Babel](https://babeljs.io/) to transpile our ES6 code to ES5. We will go over the basics of any ES6 features that we use as we use them. We may even go over some of the early ES7 features that Babel allows us to use.

### 4. Functional JavaScript
We aren't going to strictly enforce a functional programming paradigm through this application but we will stop and talk about the benefits of a functional approach at certain points in our development. Redux will push us in this direction at times, and it works very well for our purposes. The nice thing about Javascript is that its functional, object-oriented, prototypal, etc. all in one. Write whatever works for you... However, knowing the benefits of different approaches will make you a better programmer always.

## The App
As you can tell the code itself is more important than the product in this case. This is not how you should work as a programmer. Always write what works best for the product. Developer experience is a distant second to user experience. These techniques are important tools that can be extremely powerful when leveraged correctly. They also (like all frameworks/libraries) can be more trouble than they are worth when used inappropriately. A big part of being a good programmer is knowing the costs to everything and choosing the optimal cost/benefit ratio for pretty much everything whether it be frameworks, libraries, paradigms, languages, tooling, etc...