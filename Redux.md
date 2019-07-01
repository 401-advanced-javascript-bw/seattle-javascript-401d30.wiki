### Redux

- Library for managing application state

- State comes as props

- Level of complexity remains the same no matter how many components you have

- Reducer: only thing allowed to create or directly manipulate state

  - A function that takes a previous state and an action, makes changes to it and gives you a new state
  - Needs an action: defines state changes
    - Type (string), and payload (optional, any type)

- ***Store*** contains the state and reducers

  - Needs a **Provider** to connect store to the DOM

- **Dispatch functions** allow you to send actions to the store

- **Connect functions** let you connect components to the store

- Dispatch action (request) -> middleware functions (curried function)  store=> next => action= {} ) -> store update

- `npm i redux-devtools-extension`

- `npm i redux`

- ```javascript
  //middleware
  
  export default store => next => action =>{
    const result = next(action);// --->            
    //inspect the result of changes             dispatch ---> logger ---> update
    console.log(store.getState())
    return result; // <---
  }
  
  //same idea as above
  const middleware = store => {
    return next => {
      return action => {
        //do your thing here
      }
    }
  }
  ```

  ```javascript
  //createStore.js
  
  import{createStore, applyMiddleware, combineReducers} from 'redux';
  //only do this in development
  import {composeWithDevTools} from 'redux-devtools-extension'; //middleware functions
  
  import personReducer from './person-reducer';
  import reduxLogger from './middleware/redux-logger';
  
  const reducers = combineReducers({a,b,c,d})// combines multiple reducers
  
  export default() => {
    return createStore(personReducer, composeWithDevTools(
      applyMiddleware(reduxLogger)
    ));
  };
  ```

  ```javascript
  //index.js
  
  import{Provider} from 'react-redux';
  
  ReactDOM.render(
    <Provider store={store}>
    	<App/> //everything in app can now connect to store
    </Provider>,
    document.getElementById('root');
  );
  ```

  ```javascript
  //component file
  
  import React from 'react';
  import {connect} from 'react-redux'; //connect is a curried function
  
  class Name extends React.Component {
    render(){
      return(
        //since we only have one reducer, we don't have to specify which reducer
      <h2>My name is{this.props.name} </h2>
      )
    }
  }
  
  //this function lets you get values from the store
  const mapStoreStateToProps = state => ({
    //every key you return will become a new prop
    name:state.name,
  });
  
  //this function lets you dispatch actions
  const mapDispatchToProps = () =>{
    
  }
  
  //curried arguments
  export default connect(mapStoreStateToProps, mapDispatchToProps)(Name);
  ```

- `import * as actions from '../../redux/person-actions';`

  

 