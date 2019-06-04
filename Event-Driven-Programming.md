### Node.js Event emitter

- Node.js API is based on asynchronous event-driven system where objects called emitters emit events, cuasing listener objects to be called.
- Objects that emit events are members of EventEmitter class.
- eventEmitter.on( ) function allows one or more functions to be attached to named events emitted by the object.
- When EventEmitter object emits an event, all functions attached to the event are called synchronously. 



## Event Driven Development

- Any action that can happen in the code

- Observer pattern: Software pattern 

- type and value safety: knowing what the type of input will be to make things for robust

- strings are fragile: prone to typos and changes

  - turning strings into objects makes the function for robust

- Every file does its own thing and does it well

- ```javascript
  const EventEmitter = require('events');
  const eventEmitter = new EventEmiter();
  
  const log = (event, payload) => {
    const currentTime = new Date();
    console.log({event, currentTime, payload});
  };
  
  const handleDelete = (event, payload) => {
    delete db[payload.key];
    console.log({db});
  }
  
  const handleSave = (event, payload) => {
    db[payload.key] = payload.value;
    console.log({db});
  }
  
  //event = delete, listener = payload
  eventEmitter.on('delete', payload  => log('delete', payload));
  
  eventEmitter.emit('delete', {key:'gregor'});
  ```

- 



- Solid
  - s- single responsibility principle: every function/ thing does one thing and does it well
  - o- open closed principle: code should be open to extension but closed to modification (if every file is responsible for its own behavior, there doesn't have to be a lot of complex behavior)
  - l- liskov's substitution principle
  - i- inversion of control
  - d- dependency injection