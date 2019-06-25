### Context API

- Made by React
- Used for state management
- Provides a way to pass data through the component tree without having to pass props down manually at every level
- Context is designed to share data that can be considered "global" for a tree of React components (current authenticated user, theme, preferred language)
- Used when data needs to be accessible by many components at different nesting levels.(apply sparingly because it makes component reuse more difficult)

```javascript
app.js
import React from 'react';

export const Context = React.createContext(); //creates the actual context (shared state between components)

//component that defines what the context is
//can't connect directly to this component
export default class ContextProvider extends React.Component{
  constructor(props){
    super(props);
    
    this.state = {};
    this.state.message = "There is no internet:("
  }
  
  changeMessageTo = message => this.setState({message});
	
	render(){//wrap everything in the context
    return(
     <Context.Provider value={this.state}> //everything inside Context.Provider will have access to its context
    	{this.props.children})
    </Context.Provider>
  }
}
```

```javascript
main.js
import React from 'react';

import {Context} from '../context/site-context';

export default class ContextProvider extends React.Componenet {
  static contextType = context;

	render(){
    return( //use this.context, not this.state
      <p>{this.context.message}</p>
    );
  }
}
```



### Redux

- Made by third party
- Used for state management
- Uses store as a global storage where every component has access to it

