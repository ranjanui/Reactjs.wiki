# ReactJS

#### What is?
* React is a declarative, efficient, and flexible JavaScript library for building user interfaces.

* Developed by Facebook
* Handling View Layer for web app and mobile application
* Javascript Library used to create reusable component
* The render method returns a description of what you want to render, and then React takes that description and renders it to the screen.
*  In particular, render returns a React element, which is a lightweight description of what to render. Most React developers use a special syntax called JSX which makes it easier to write these structures. The <div /> syntax is transformed at build time to React.createElement('div').


### React Features
* **JSX** - Javascript Syntax Extension - recommanded
* **Component** - 
* **Unidirection Data Flow and Flux** - React implements one way data flow which makes it easy to reason about your app. Flux is a pattern that helps keeping your data unidirectional


### Advantages
* Uses virtual DOM which is javascript object, this improves as virtual DOM is faster than regular dom
* Used on client and server side
* Component and data pattern helps to improve readability
* can be used with other frameworks

### Limitation
* Only cover view layer so need to choose other technologies to get a complete tooling set.
* Using inline templating and JSX. This can seem awkward to some developers.

### Installation
* there are two ways to install react
1. using create-react-app
```
npm i -g create-react-app
create-react-app my-app
cd my-app
npm start
npm run build //for production ready
```

2. using custom installation
* A mordern build pipeline consists of -
  i. yarn / npm - package manager
  ii. webpack / browserify - bundler
  iii. compiler - babel
```
//using yarn
yarn init
yarn add react react-dom

//using npm
npm init
npm install react react-dom
```
