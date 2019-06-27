### Hooks Background:

- Programming Paradigms:
  - Functional Programming: Bring functions back to mathematial roots. (code would be easier to read and debug) befause of the mathematical principals. 
  - Object Oriented Programming: Everything should be organized around classes (a combination of variables -> data, and functions -> behavior) Model the real world into the computer.
    - Uses sub routine
- Javascript sits between functional and object oriented programming but more on the functional side.
- React has both FP and OOP styles.
  - Component -> class
  - Component -> function

### Hooks

- New addition in React that let you use state and other React features without writing a class.
- Hooks are backwards-compatible
- Uses FP paradigm
- Gives you access to state from a functional component
- Functional components are currently more optimized 
- Classes have several variables, functions, prototypes, its own scope, wheras functions are cleaner and more simple
- userState is a Hook and you call it inside a function component to add local state to it
  - returns a pair: current state value an function that lets you update it
  - It can be called from an event handler or elsewhere
  - similar to this.setState in a class, but it doesn't merge the old and new state together
  - only argument it takes in is the initial state

```javascript
import React from 'react';
import {useState} from 'react';

export default function Counter(){
  let counter = 0;
  const [clicks, setClicks] = useState{0}; //initial state gives an array [value, updatefunction]
  return(
    <>
 		 <p> The Counter is: {clicksr}</p>
    	<button type="button" onClick={() => setClicks(clicks+1)> Update Clicks </button>
    </>
  )
};
```



