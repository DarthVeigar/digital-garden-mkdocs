# What is React?

[React - A JavaScript library for building user interfaces](https://reactjs.org/)

React is one of the most popular JavaScript libraries that was created by Facebook. Importantly React is not a framework! React is used to build user interfaces (UI) on the front end. One of the most important aspects of React is the fact that you can create components, which are like custom, reusable HTML elements, to quickly and efficiently build user interfaces. React also streamlines how data is stored and handled, using state and props.

# Create React App

[facebook/create-react-app](https://github.com/facebook/create-react-app)

Facebook created Create React App, an environment that comes pre-configured with everything you need to build a React app. It will create a live development server, use Webpack to automatically compile React, JSX, and ES6, auto-prefix CSS files, and use ESLint to test and warn about mistakes in the code. The Create React App package can be downloaded globally using npm.

```bash
# This installs the package globally
npm install -g create-react-app 
# To then create a react app use the following command, npx needs npm 5.2+
npx create-react-app my-app
# To start your website
cd my-app
npm run start #npm start also works
```

# Basics

In /public, our important file is index.html, which just contains a root div. This is where all the react code will be attached and rendered.

## JavaScript XML (JSX)

JSX is a important part of React and is the reason why you always have to `import React from "react";`. With JSX, we can write what looks like HTML, and also we can create and use our own XML-like tags. Under the hood, JSX is running createElement, which takes the tag, object containing the properties, and children of the component and renders the same information.

```jsx
const heading = <h1 className="site-heading">Hello, React</h1>;
```

```jsx
const heading = React.createElement("h1", { className: "site-heading" }, "Hello, React!");
```

JSX is actually closer to JavaScript, not HTML, so there are a few key differences to note when writing it.

-   `className` is used instead of `class` for adding CSS classes, as `class` is a reserved keyword in JavaScript.
-   Properties and methods in JSX are camelCase - `onclick` will become `onClick`.
-   Self-closing tags must end in a slash - e.g. `<img />`

JavaScript expressions can also be embedded inside JSX using curly braces, including variables, functions, and properties.

```jsx
const name = "Bob";
const heading = <h1>Hello, {name}</h1>;
```

[Passing Functions to Components - React](https://reactjs.org/docs/faq-functions.html)

## Components

Components are the core building block of React apps. A typical React app therefore could be depicted as a component tree - having one root component ("App") and then a potentially infinite amount of nested child components. Each component needs to return/render some JSX code. When creating components, you have the choice between two different ways:

### Functional components,

(also referred to as "presentational", "dumb" or "stateless" components. This form of component should be used as often as possibly and as the name says this type of component doesn't contain a state (this can change with React Hooks). Using ES6 arrow functions is recommended but optional. Functional components are normally written small and then when imported have a capital first letter so that you can easily differentiate between custom components and already existing ones like `<div>`.

```jsx
const component = () => { 
  return <div>some JSX</div>;
} 
```

### Class-based components,

(also referred to as "containers", "smart" or "stateful" components) use the `class` keyword and normally have a state and have a capital letter.

```jsx
class Cmp extends Component { 
  render () {
    return <div>some JSX</div>;
  }
}
```

### Props

Props allow you to pass data from a parent (wrapping) component to a child (embedded) component. In the example below title is the custom property (prop) set up on the custom component "Post ". We basically replicate the default HTML attribute behavior we already know `<input type="text">`.

! Only changes in props and/ or state trigger React to rerender your components and potentially update the DOM in the browser.

```jsx
const posts = () => {
  return (
    <div>
      <Post title="My first Post" />
    </div>
  );
}

const post = (props) => {
  return (
    <div>
      <h1>{props.title}</h1>
    </div>
);
```

The Post component receives the `props` argument. You can name this argument whatever you want React doesn't care! But React will pass one argument to your component function, an object, which contains all properties you set up.

! Whether you declare a component as a function or a class, it must never modify its own props.

### State

Whilst props allow you to pass data down the component tree (and trigger an UI update), state is used to change the component from within. Changes to state also trigger an UI update.

```jsx
class NewPost extends Component { // state can only be accessed in class-based components!
  state = {
    counter: 1
  };

  render () { // Needs to be implemented in class-based components and return some JSX!
    return (
      <div>{this.state.counter}</div>
    );
  }
}
```

Here, the component contains `state`. Only class-based components can define and use state . You can of course pass the state down to functional components, but these then can't directly edit it. State simply is a property of the component class, you have to call it state, the name is not optional. You can then access it via `this.state` in your class JSX code.

To change the state you must use the special function, `this.state.counter = 0;` will not work.

```jsx
this.setState({
  counter: this.state.counter + 1
});
```

# Styling

There are many diffrent ways to style react comoponents/apps. They all have their advantages and disadvantages.

[4. Four ways to style react components](https://codeburst.io/4-four-ways-to-style-react-components-ac6f323da822)

## Inline Styling

Inline styling takes advantage of JSX and it is basically the practice of assigning JavaScript objects to the style attribute. The JavaScript objects are specified with an object whose key is the camelCased version of the style Name. If you want to add just a few style properties, then inline styling is the best option. What is also worth mentioning is that you can't use pseudo-classes like hover or focused.

```jsx
class MyComponent extends React.Component {
  render() { 
    return ( 
      <div> 
        <h1 style={{color: "red"}}>Hello Style!</h1>
      </div>
    );
  }
}
```

```jsx
class MyComponent extends React.Component {
  render() {
    const myStyle = {
      color: "white",
      backgroundColor: "DodgerBlue",
      padding: "10px",
      fontFamily: "Arial"
    };
    return (
      <div>
        <h1 style={myStyle}>Hello Style!</h1>
      </div>
    );
  }
}
```

## CSS Style sheets

This is just the Basic old way of doing things, you have a CSS files and Import them. The problem is that these style sheets are global. So whether you have just 1 big CSS file or a CSS file for each component. In the end they are all global, which you might not always want since it can cause random behavior.

```css
.DottedBox {
  margin: 40px;
  border: 5px dotted pink;
}

.DottedBox_content {
  font-size: 15px;  
  text-align: center;
}
```

```jsx
import "./DottedBox.css";
const DottedBox = () => (  
  <div className="DottedBox">    
    <p className="DottedBox_content">Get started with CSS styling</p>  
  </div>
);
```

## Styled-Components

Styled-components is a a java script library that can be installed using npm. It removes the mapping between components and styles. This means that when you're defining your styles, you're actually creating a normal React component, that has your styles attached to it. It helps keep the code more organized and removes the negatives of CSS Style sheets and inline styling. A common practice with styled-components is to export the "styled" objects from a separate JavaScript file, that way they can be used in other areas of your project.

You can do many things with styled-components like passing properties or adding inheritance. There documentation has some very good examples and explains everything very well.

! CSS variables that are defined in other files can also be used.

[styled-components: Basics](https://styled-components.com/docs/basics)

```jsx
import styled from "styled-components";

const Title = styled.h1`
  font-size: 1.5em;
  text-align: center;
  color: palevioletred;
`;
// Create a Wrapper component that'll render a <section> tag with some styles
const Wrapper = styled.section`
  padding: 4em;
  background: papayawhip;
`;
// Use Title and Wrapper like any other React component – except they're styled!
render(
  <Wrapper>
    <Title>
      Hello World!
    </Title>
  </Wrapper>
);
```

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/1dcd8bf6-1051-4336-863c-2ab9266ceb80/Untitled.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/1dcd8bf6-1051-4336-863c-2ab9266ceb80/Untitled.png)

Conditional Rendering

[styleguidist/react-styleguidist](https://github.com/styleguidist/react-styleguidist)