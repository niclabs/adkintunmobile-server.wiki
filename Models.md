# Application Model
Actually, the application database has the following model

![](https://lh6.googleusercontent.com/pcv0Q2cta8Xx6pgNjWj2fkUGHkacGx2VDM3WnNMkXOcT2fGoiHPL7IR3xFPQCvpNNz73yjrG=w1366-h651-rw)


The application has 3 models: `Devices`, `Sims` and `Events`.

## Devices
The `Devices` model has a lot of arguments with information about the smartphone. The _primary key_, `device_id`, is the value of the phone `IMEI`.

Also, a `Device` is linked to a list of `Events`  (in a _one-to-many_ relationship), and to a list of `Sims` (in a _many-to-many_ relationship).


## Sims
The `Sims` model has a lot of arguments with information about the sim card and its `Carrier`. The _primary key_ is the sim `serial_number`.

A `Sim` is linked to a list of `Events` (in a _one-to-many_ relationship), to a `Carrier` (in a _one-to-many_ relationship) and to a list of `Devices` (in a _many-to-many_ relationship).


## Events
The `Events` model has a lot of arguments with information about the registered event. The _primary key_, is teh `id` of the event in the database. There are 4 kind of events: `ConnectivityEvent`, `TrafficEvent`, `StateChangeEvent` and `TelephonyEvent`. At the same time, a `TrafficEvent` could be a `MobileTrafficEvent`, `WifiTrafficEvent` or an `ApplicationTrafficEvent`. Finally, a `TelephonyEvent` could be a `GsmEvent` or a `CdmaEvent`.


* `ConnectivityEvent`: collects information about connectivity changes
* `TrafficEvent`
    * `WifiTrafficEvent`: collects information about amounts of traffic data send via wifi.
    * `MobileTrafficEvent`: collects information about amounts of traffic data send via mobile network.
    * `ApplicationTrafficEvent`: collects information about amounts of traffic data used for an Android Application. It's linked to an `Application`.
* `StateChangeEvent`: collects information about a change in the phone state.
* `TelephonyEvent`
    * `GsmEvent`: collects information about a Gsm Event. It could be linked to a list of `Antennas`
    * `CdmaEvent`: collects information about a Cdma Event.

Also, an `Event` is linked to a `Device`, and to a `Sim`.

# Relationships


To create a new relationship between existent elements that could be linked, for example a `Sim` and a `Device`, you must add one to the special atribute of the another, and automatically the application will generate a link between both elements. In code, this will be like the following example:

```python
device = Device() #Create a new Device
sim = Sim() #Create a new Sim
sim.devices.append(device) #Link both elements

#Just for save the changes
db.session.add(sim)
db.session.add(device)
db.session.commit()
```


After that, you can obtain the reference to the another element from any of them, using `device.sims` or `sim.devices`.  

More about the relationships implementation in the model in the [Flask-SQLAlchemy documentation.](http://flask-sqlalchemy.pocoo.org/2.1/models/#declaring-models) 
