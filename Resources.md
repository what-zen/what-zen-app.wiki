# React

### Resources

[Mosh's tutorial video](https://www.youtube.com/watch?v=Ke90Tje7VS0) - recommended by David

[React component types](https://www.robinwieruch.de/react-component-types/) - recommended by Vaith

[Learn React on Scrimba](https://scrimba.com/g/glearnreact)

[Codecademy React course](https://www.codecademy.com/courses/react-101/lessons/react-jsx-intro/) - started by Diptis

[FreeCodeCamp React course](https://learn.freecodecamp.org/front-end-libraries/react/) - followed by Diptis

### VSCode

In VSCode, if you install the extension called Simple React Snippets, you can type e.g. `cc` or `imrc` to very quickly generate templates to Create Class and import react and component. 

### JSX

When writing in React, what looks like HTML is JSX, which React translates into a 'Virtual DOM' (which the browser uses to update the real DOM). It must always be within a single container (eg `<div>`).

JSX elements can have attributes, just like HTML elements can.

A JSX attribute is written using HTML-like syntax: a name, followed by an equals sign, followed by a value. 

`class` is `className` in JSX. You have to close `<HTML tags/>` in JSX.
Note also that the naming convention for all HTML attributes and event references in JSX become camelCase. For example, a click event in JSX is onClick, instead of onclick. Likewise, onchange becomes onChange.

One neat way to do conditional rendering: `{this.state.variable === 0 && <p>This only renders if variable is 0</p>}`

Otherwise, you can create a separate method in the class and call it.

Components - are the core of React. There are two ways to create a React component:
* The first way is to use a JavaScript function, and this results in a stateless functional component
* The second way is to define a React component with the ES6 class syntax. 

**Interpolating variables**: ``{`${variableName} ${variableTwo}`}``

### React

**Rendering:**

`ReactDOM.render(componentToRender, targetNode)` where `targetNode` specifies where to place it (e.g. `document.getElementById()`)

**this**

In your `class ClassName extends Component {}` class, any `constructor() { super(); [method functionality] }` method is called whenever an instance is created. You can use the `bind()` method here to make `this` available in `ClassName`'s methods as a reference to the component instance: `this.doSomething = this.doSomething.bind(this)`. Alternatively you can get `this` to work by turning your function into an ES6 'arrow function' - however, this is an experimental feature.

**Changing State**

Use the `.setState()` method: `this.setState({ count: this.state.count + 1 })`

Major principle: **The component that owns a piece of the state should be the one modifying it.** So to interact with a parent's state you need to pass the method down to the child with props.

When updating state, don't change the 'state' const directly. Instead, create a new const (e.g. with JS's `.filter`), and then overwrite React's state with setState().

**DOM Events**

DOM Events, such as onClick(), have to be passed a function, not a function call. This makes it a bit more complicated to call a function, if you want to pass it an argument (this would call it). So instead, pass onClick a function which calls the function you want: `onClick={function() {this.myFunction(argument)}}` (The example I saw used an arrow function.)
