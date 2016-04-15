# REST API Methods
Currently the Server API has the following methods:
* Registration (`POST`)
* Events (`POST`)


## Registration
Url : `/api/registration`

1. Receives a `JSON` with `Device` and `Sim` information. All the information of both models is required.
2. Add both elements to the database, linked, only if they weren't been added previously. 
3. If the request is successful, the API will response with `201`. Else, the answer will be `400`.


## Events
Url : `/api/events`

1. Receives a `JSON` with the `Device` information in the `devices_records` parameter,  with the `Sim` information in the `sim_records` parameter and with the `Events` information ordered in several parameters. 
2. Add both elements to the database, linked, only if they weren't been added previously.
3. Add events to the database, linked with the device and the sim added in the last step.
4. If the request is successful, the API will response with `201`. Else, the answer will be `400`.

The records could be:
* `cdma_records`: For the `CdmaEvents` registered in the phone.  
* `gsm_records`: For the `GsmEvents` registered in the phone. 
* `state_records`: For the `StateChangeEvents` registered in the phone. 
* `traffic_records`: For the `ApplicationTrafficEvents`, `WifiTrafficEvents` and `MobileTrafficEvents` registered in the phone. 
* `connectivity_records`: For the `ConnectivityEvents` registered in the phone. 


# Authentication
For the authentication of every request to the REST API from a device, it is mandatory to use a `Token`. It must be sent in a header with the following format:

```html
"Authorization" : "token <token_value>"
```

If the authentication is wrong, the answer will be `401`.
