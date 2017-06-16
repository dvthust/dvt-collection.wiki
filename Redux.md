### Resource
* [Official redux wiki documentation by Dan Abramov](http://redux.js.org/) http://redux.js.org/
* https://github.com/wesbos/Learn-Redux-Starter-Files
* [Leveling Up with React: Redux](https://css-tricks.com/learning-react-redux/)
* [Curated tutorial and resource links I've collected on React, Redux, ES6, and more](https://github.com/markerikson/react-redux-links)
* [A categorized list of Redux-related addons, libraries, and utilities](https://github.com/markerikson/redux-ecosystem-links)

### Other
* Redux offers a solution of storing all your application state in one place, called a "store".Components then "dispatch" state changes to the store, not directly to other components.
* he only way to mutate the state is to emit an action, an object describing what happened.
* The store object itself has a very small API with only four methods:
1. store.dispatch(action)
2. store.subscribe(listener)
3. store.getState()
4. replaceReducer(nextReducer)
* Reducers are functions that you write which handle dispatched actions and can actually change the state.

##### Middleware
* [Redux Middleware](http://www.pshrmn.com/tutorials/react/redux-middleware/)
* [ Understanding Redux Middleware](https://medium.com/@meagle/understanding-87566abcfb7a#.bnxg5n5jp)
* Redux middleware is designed by creating functions that can be composed together before the main dispatch method is invoked 


##### Redux Thunk
* [Thunk middleware for Redux](https://github.com/gaearon/redux-thunk)
* A thunk is a function that returns a function.
* Redux Thunk middleware allows you to write action creators that return a function instead of an action.
* A thunk is a function that wraps an expression to delay its evaluation.

##### Other
* [At todos example, What does the second parameter "ownProps" in container component FilterLink for?](https://github.com/reactjs/redux/issues/1507)






