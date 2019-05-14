# 3 Types of Prototypal Inheritance:
* Delegate prototype: Object that serves as the base for another object where the new object gets a reference to the prototype.
* Concatenative prototype: Copying prototypes from one object to another, without keeping a reference between the two. Use `Object.assign();` to close and store default state.
* Functional inheritance: Takes a function and adds on properties using concatenative inheritance. Functional mixins are used to extend existing objects.

# Context
* By default, the root context is 'this'.
* By default, 'this' runs within the object it sits in.
* There are three methods of changing context:
`object.foo.call(window);` changes the context to window.
`object.foo.apply(window, [1,2,3]);` takes in only two arguments and works the same as the call method.
`object.foo.bind(window);` returns a bound function and always executes foo with the context of window.
