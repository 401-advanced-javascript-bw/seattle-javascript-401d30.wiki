## Stacks

- A stack is a class.
- Peek lets you see what's at the top, does not alter the stack.
- Call push and pop since it acts like an array.
- Stack.top  sets top.

```javascript
//stack.js

class Stack{
  constructor(){
    this.storage = [];
    this.top = null;
    this.length = 0;
  }
  
  push(entry){
    this.top = entry;
    return this.storage = this.storage.push(entry); //.push returns the length of the array
  }
  
  peek(){
    return this.top;
   // return this.storage[this.length-1] || null;
  }
  
  pop(){
  let result = this.storage.pop() || null;
  this.top = this.storage[this.storage.length -1] || null;
  this.length--;
  return result;
  }
}
```

## Queues

- First in first out.
- Enqueue at the front of queue.
- Dequeue at the end of queue.
- Great for servers.

```javascript
class Queue {
  constructor(){
    this.length = 0;
    this.storage = [];
  }
  
  enqueue(entry){
    this.length++;
   return this.storage.unshift(entry);
  }
  
  peek(){
    return this.storage[0];
  }
  
  dequeue(){
    this.length && this.length--;
    return this.pop() || null;
  }
}
module.exports = Queue
```

