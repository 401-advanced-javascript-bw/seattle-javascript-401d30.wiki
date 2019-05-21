## Routes

- Define group of routes by using express.Router() multiple times.
- Apply express.Router() to a section of sit using app.use().
- Use route middleware to process requests
- Use route middleware to validate parameters using .param()
- Use app.route() as a shortcut to the Router to define multiple requests on a route.
- routing: refers to how an app’s endpoints (URIs) respond to client requests.
- app.all( ) is used to load middleware functions at a path for all HTTP request methods. 

## Middleware

- Middleware: any number of functions invoked by express.js routing layer before final request handler is made.

  - Do something first then pass it on.

- middleware functions are used to modify req and res objects for tasks like parsing request bodies, adding response headers, etc.

- order of middleware is very important.

- common middleware:

  -cookie-parser: parses cookie header and populates req.cookies with an object keyed by cookie names.

  -express-session: creates a session middleware with the given options.

  

  ------

  ## Class Notes

  - express.static('./public'): exposes files and makes them available for req res use.
    - req.publicfiles = public folder.
    - Change dynamically which folders you want to expose to users.
  - express.urlencoded({extended: true}): body parser that lets you read information from forms as JSON
    - Adds property to req. (add body property to form and read it as JSON)
  - Use (req, res, next) to keep the train moving to destination. (takes form information and puts in req.body as JSON). As soon as it's done it calls next().
  - express.json is based on body parser, does not work on forms. Takes JSON like requests and turns them into JSON by adding a body object.
    - Returns a funcition with the signature (req,res,next)

  ```javascript
  //middle ware useful for finding out what led to error.
  app.use((req,res,next) => {
    console.log('middleware loggin thigns');
    console.log(req.hostname);
    next(); // call next at the end
  });
  ```

  

  

  

  

  