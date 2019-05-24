### Router Methods

- router.all( ): if placed at the top of all other route definitions, it would require that all routes from that pont on would perform the callback function.

- router.method( ): '

- router.param (name, callback) adds callback triggers to route parameters where name is the name of parameter and callback is the callback function. Parameters of callback are (req, res, next).

- Router.route(path): returns an instance of a single route which you can then use to handle HTTP verbs with optional middleware. Use to avoid duplicate route naming.

- Router.use(path,[function,…] function): Uses the specified middleware function or functions, defaults to '/'.

  

  ## Mongoose Middleware

  - 4 types of middleware: document middleware, model middleware, aggregate middleware, and query middleware.
  - Document: supports validate, save, remove, and init functions.
  - Query: count, deleteMany, deleteOne, find, findOne, findOneAndDelete, findOneAndRemove, findOneAndUpdate, remove, update, updateOne, updateMany.

  - Aggregate: for MyModel.aggregate(), executes when you call exec () on an aggregate object. 
  - Middleware are useful for atomizing model logic. (complex validation, removing dependent documents, asynchronous defaults, asynchronous tasks that a certain action triggers)

  

  