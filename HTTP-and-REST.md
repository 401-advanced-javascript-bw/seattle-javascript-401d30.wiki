* API = application program interface (contract provided by one piece of software to another.)
* API = messenger between another running software (waiter bringing food).

* REST = representational state transfer, relies on stateless, client-server protocol, almost always HTTP.
* REST treats objects on server side as resources that can be created, updated, destroyed.. example of server side object is blogpost in database.
* Operates using HTTP and JSON, can be used in any programming language. 

HTTP Methods
* GET: get/ retrieve data 
* POST: Submit data to be processed to a specified resource.
* PUT: update a specified resource. Usually need to send request to endpoint (URI with id or resource) so it knows which one you want to update. 

* HEAD: same as get but only returns head info
* OPTIONS: Returns the supported HTTP methods
* PATCH: Update partial resources

Endpoints:
* URI/URL that our HTTP requests are sent to.
* Endpoints are usually stored in subfolder/ api folder.

Authentication:
* OAUTH: involves getting access token and sending it with your request so you don’t get unauthorized error.
* Curl: tool used to transfer data using multiple protocols.
* Can be used as header or part of URI.