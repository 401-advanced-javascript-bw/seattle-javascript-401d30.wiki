# Asynchronous Programming:
* Asynchronous programming allows multiple things to happen at the same time.
* Threads allow multiple programs to run at the same time, causing splits and resynchronizing once tasks are complete.
* implicit = waiting for actions to finish
* Explicit = asynchronous actions.
* Callbacks: callback functions are used as an extra argument within functions to make the program fun more quickly.
* Send methods take in the name of the target, the type of request, content of the request, and a function call as arguments.
* Promises: asynchronous action that may complete at a certain and produce a value.
* Generators: Give functions the ability to be paused and resumed, without promises.

## Error First Callbacks
* Have two rules: 1. The first argument of the callback is for the error object. 2. The second argument is for any successful data. 
* `fs.readFile()` reads a file and by taking in a file path and calls the callback function once it is done processing. 
* If everything is successful, the file contents will be returned in the data argument.
* If something goes wrong, an error will appear.



