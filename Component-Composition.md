### Component Composition

------

#### Component Lifecycle

- Details the life of a component.



![](https://cdn-images-1.medium.com/max/800/1*U13Mlxz_ktcajaeJCyYkwg.png)

- Component can be in one stage at a time.
  - Lifecycle method allows us to run code at specific points in the component's life or in response to changes in the component's life.
- Mounting: 
  - Constructor method is run
  - component runs getDerivedStateFromProps
  - Render method returns JSX and React mounts onto DOM
  - componentDidMount method runs.
- Updating:
  - Triggered when state or props change.
  - getDerivedStateFromProps (but no constructor this time)
  - shouldComponentUpdate runs where you can compare old props/state with new ones
  - If shouldComponentUpdate is false, update cycle ends.
  - getSnapshotBeforeUpdate runs if update.
- Unmounting:
  - When you remove a component from the DOM, componentWillUnmount will run before it gets removed.
- Higher-order Components: function that takes a component and returns a new component

#### Routing

- Front-end routes handled by React
- Routes are directly tied to specific component
  - myApp.com/home -> <Home/> component

```javascript
import React from 'react';
import ReactDom from 'react-dom';
import App from './components/App';

import {BrowserRouter} from 'react-router-dom';

class Main extends React.Component{
  render(){
    return(
      <BrowserRouter> //this gives you front-end routes, just one time!
      <App/>
      </BrowserRouter>
    )}
}
```



