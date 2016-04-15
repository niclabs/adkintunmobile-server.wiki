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

The reception of `Events` is made in the `/api/events` url. It receives a `JSON` dict with the `Device` information in the `devices_records` argument, with the `Sim` information in the `sim_records` argument and with the `Events` information ordered in several arguments. Those records could be:
* `cdma_records`: For the `CdmaEvents` registered in the phone.  
* `gsm_records`: For the `GsmEvents` registered in the phone. 
* `state_records`: For the `StateChangeEvents` registered in the phone. 
* `traffic_records`: For the `ApplicationTrafficEvents`, `WifiTrafficEvents` and `MobileTrafficEvents` registered in the phone. 
* `connectivity_records`: For the `ConnectivityEvents` registered in the phone. 


Authentication
-

For the authentication of every request to the ApiRest from a device, it is mandatory to use a `Token`. It must be sent in a header with the following format:

```html
"Authorization" : "token <token_value>"
```

