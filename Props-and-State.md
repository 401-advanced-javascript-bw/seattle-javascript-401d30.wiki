#### Hashmaps

------



- Dictionary, Hashtable, and Hashmap all mean the same thing.
- Use built in hash map unless asked to build it out.
- Separate chaining: using linked list in conjunction with array. (storing linked list in index of array if collision occurs). However O(1) time becomes O(n) if several values collide.
- Open addressing: puts values wherever if one is already taken. However, it gets messy quickly and you have to double check what you are grabbing. Used when extra memory to store linked list is not available. Better for space but not time.
- Initial capacity: initial capacity of array. Most languages make the best guess for you so unless you're certain and have good reason to set it, it shouldn't be changed.
- Load factor: ratio of amount of buckets and the used buckets. (Used buckets/ total buckets) Generally 0.75 is a good value.
- Resizing hash map when it runs out of space O(n) time and space:
  - 1. Make a new array (usually double the size)
    2. Rehash everything
    3. Delete the old values
- O(1) if focusing on array, O(n) if focusing on string.



### React State and Props

------

- Top-down communication: lower level components can't send data back up.
- If lower level function needs to communicate with above component, the higher level component can define a function and send the function down. When lower component needs to communicate with higher, it can call the function. Should happen at most two or three levels down.
- Composition: One cannot exist without the other.
- Aggregation: One can still exist without the other (independent but related).



#### setState

- Used to update a component state.
- You can pass an object or function to setState()
- Pass a function when you can to update state multiple times.
- Don't dempend on this.state immediately after calling setState() and make use of the updater function instead.

#### Functional v.s. Class Components

- Since functional is plain Javascript, you can't use setState() in your component, which is why they are called functional stateless components.
- Functional components are much easier to read and test since they are plain Javascript functions without state or lifecycle-hooks. 
- Functional components also use less code and help you use best practices.

- Use functional components when writing presentational component which doesn't have its own state or needs to access a lifecycle hook.
- Stick to class components or look into library recompose, which allows you to write functional components and enhance them with state or lifecycle hooks.

