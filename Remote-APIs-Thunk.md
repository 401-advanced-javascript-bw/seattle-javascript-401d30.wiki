### Redux Thunk

- `npm i redux-thunk`
- Redux Thunk is a middleware that lets you call action creators that return a function instead of an action object. 
- That function receives the store’s dispatch method, which is then used to dispatch regular synchronous actions inside the body of the function once the asynchronous operations have completed.



Dispatch ———> Thunk (if action = object, continue) ———> update state

​											(if action = function, execute in async way)



```javascript
export default store => next => action => typeof action === 'function' ? action(store) : next(action);
```



### Async Actions

- When you call an async API, there are two crucial moments in time:
  - The moment you start the call
  - The moment you receive an answer
- For API requests, you'll want to dispatch at least three different kinds of actions:
  - Action informing the reducers that the reuqest began
  - Action informing the reducers that the request failed
  - Action informing the reducers that the request finished successfully