ApiREST Methods
-

Actually the Server Api has the following methods:
* Registration (`POST`)
* Events (`POST`)


Registration
-

The Registration method is available in the `/api/registration` url. It receives a `JSON` dict with the `Device` and `Sim` information, and try to add both elements to the database, linked. The information of both models is required. If the request


Events
-

