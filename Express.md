* routing: refers to how an app’s endpoints (URIs) respond to client requests.

* Define group of routes by using express.Router() multiple times.

* Apply express.Router() to a section of sit using app.use().

* Use route middleware to process requests

* Use route middleware to validate parameters using .param()

* Use app.route() as a shortcut to the Router to define multiple requests on a route.

* app.all( ) is used to load middleware functions at a path for all HTTP request methods. 

  
---
  

* Middleware: any number of functions invoked by express.js routing layer before final request handler is made.

* Do something first then pass it on.

* Middleware functions are used to modify req and res objects for tasks like parsing request bodies, adding response headers, etc.

* order of middleware is very important.

* common middleware:

  * body-parser: used to parse body of requests which have payloads attached to them. 

  * cookie-parser: parses cookie header and populates req.cookies with an object keyed by cookie names.

  * express-session: creates a session middleware with the given options.