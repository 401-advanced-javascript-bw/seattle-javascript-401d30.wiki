

#### Enzyme

------

- Mocks the virtual DOM with premade set of mocks for React

- `npm i enzyme enzyme-adapter-react-16 node-sass react-test-renderer`

- Enzyme, shallow vs. mount: https://gist.github.com/fokusferit/e4558d384e4e9cab95d04e5f35d4f913

  - Always begin with shallow to test how a component will look like.
  - Use other render/mount if you want to test children, events, etc...
    - componenetDidMount = mount for first time
    - componentDidUpdate = component changed
    - componentWillUnmount = before component will be destroyed or removed

  ```javascript
  //setupTests.js
  
  //Enzyme is default export, everything in the object is a non-default import
  import Enzyme, {shallow, render, mount} from 'enzyme';
  
  Enzyme.configure({adapter: new Adapter()});
  
  global.shallow = shallow;
  global.render = render;
  global.mount = mount;
  global.rootDirectory = __dirname;
  ```

```javascript
//simple.test.js

import React from 'react';
import Simple from '../../../components/simple/simple';
import renderer from 'react-test-renderer'; //snapshot testing makes sure no one makes changes that you are not expecting

describe("<Simple/>", () => {
  test ('basic rendering', () => {
    const mountedSimple = shallow(<Simple>)
    expect(mountedSimple.find('span')).toBeTruthy();
  });
  test ('testing state change', () => {
    const mountedSimple = mount(<Simple>);
    const button = mountedSimple.find('button');
    
    button.simulate('click');
    expect(mountedSimple.state('value')).toBe(true);
    
    button.simulate('click');
    expect(mountedSimple.state('value')).toBe(false);
    
    expect(mountedSimple.find('span').text()).toContain('false');
  });
  
  test('rendering follows the snapshot', () => {
    const snapshot = renderer.create(<Simple/>).toJSON(); //json representation of how your component should render
    expect(snapshot).toMatchSnapshot();
  })
});
```





### Hashmaps

- O(1) read, insert, removal

- Key value pairs

- Not good for finding things that are close to something (like binary tree)

- "Count, store, keep track of, find (specific value), duplicates" are common cases to use hash maps

  

  ```javascript
  'use strict';
  
  const object = {};
  
  const set = new Set();
  
  //==========================
  //MAPS
  //==========================
  map.set('kali','cute'); // in hashmaps keys are related to values.
  //to get things from hashmap, you need the key 
  console.log(map.get('kali')); // returns 'cute'
  console.log(map.has('kali')); // returns true
  
  //==========================
  //OBJECTS
  //==========================
  //objects are hashmaps where keys are always strings
  object['kali'] = 'cute'; //set == O(1)
  console.log(object[kali]) //get == O(1) returns 'cute';
  console.log('kali' in object); //has == O(1) returns true;
  
  //==========================
  //SET
  //==========================
  //In sets you can only store keys
  set.add(1);//O(1) 
  set.add(10);
  set.add('Gregor');
  
  set; //returns Set{1,10,'Gregor'}
  console.log(set.has(12)); //returns false
  
  const uniqueCharsInString = string => {
    const set = new Set();
    for(let character of string){
      set.add(character);
    }
    return set;
  }
  ```

  

  

