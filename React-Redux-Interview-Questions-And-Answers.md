**1. What is Redux and why it is used?**
* Redux is used mostly for application state management. 
* Redux maintains the state of an entire application in a single immutable state tree (object), which can't be changed directly. 
* When something changes, a new object is created (using actions and reducers).

**2. What is react redux provider?**
* The <Provider /> makes the Redux store available to any nested components that have been wrapped in the connect() function.
* Since any React component in a React Redux app can be connected, most applications will render a <Provider> at the top level, with the entire app’s component tree inside of it.
* Normally, you can’t use a connected component unless it is nested inside of a <Provider>.