**1. What is Redux and why it is used?**
* Redux is used mostly for application state management. 
* Redux maintains the state of an entire application in a single immutable state tree (object), which can't be changed directly. 
* When something changes, a new object is created (using actions and reducers).

**2. What is react redux provider?**
* The `Provider `makes the Redux store available to any nested components that have been wrapped in the connect() function.
* Since any React component in a React Redux app can be connected, most applications will render a `Provider `at the top level, with the entire app’s component tree inside of it.
* Normally, you can’t use a connected component unless it is nested inside of a `Provider`.

**3. What is Redux Middleware?**
* Middleware provides a way to interact with actions that have been dispatched to the store before they reach the store's reducer.
* It provides a third-party extension point between dispatching an action, and the moment it reaches the reducer.
* For examples, the different uses for middleware include logging actions, reporting errors, making asynchronous requests, and dispatching new actions.

**4. How do you using Redux Middleware?**
* Middleware is used by composing the functions together and passing that function to your createStore call. 
* The composed middleware function is used to replace the store's default dispatch method with one that dispatches.
* The action to each middleware function in a chain, with the last middleware function dispatching the action to the store.

`import { applyMiddleware } from "redux";`

`const store = createStore(`
  `reducers,`
  `initialState,`
  `applyMiddleware(`
    `middlewareOne,`
    `middlewareTwo`
  `)`
`);`

**5. What is middleware thunk?**
* Redux Thunk is a middleware that lets you call action creators that return a function instead of an action object. 
* That function receives the store's dispatch method, which is then used to dispatch regular synchronous actions inside the body of the function once the asynchronous operations have completed.

`import React from 'react';`
`import ReactDOM from 'react-dom';`
`import { createStore, applyMiddleware } from 'redux';`
`import { Provider } from 'react-redux';`
`import thunk from 'redux-thunk';`

`import rootReducer from './reducers';`
`import App from './App';`

`// use applyMiddleware to add the thunk middleware to the store`
`const store = createStore(rootReducer, applyMiddleware(thunk));`

`ReactDOM.render(`
  `<Provider store={store}>`
    `<App />`
  `</Provider>,`
  `document.getElementById('root')`
`);`