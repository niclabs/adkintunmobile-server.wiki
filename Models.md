Application Model
-----------------

Actually, the application database has the following model

![](https://github.com/niclabs/AdkintunMobile-Server/blob/dev/wiki/img/DiagramaER-AdkMovil.png?raw=true)


The application has 3 models: `Devices`, `Sims` and `Events`.

Devices
-

The `Devices` model has a lot of arguments with information about the smartphone. The _primary key_, `device_id`, is the value of the phone `IMEI`.

Also, a `Device` is linked to a list of `Events`  (in a _one-to-many_ relationship), and to a list of `Sims` (in a _many-to-many_ relationship).


Sims
-

The `Sims` model has a lot of arguments with information about the sim card and its `Carrier`. The _primary key_ is the sim `serial_number`.

A `Sim` is linked to a list of `Events` (in a _one-to-many_ relationship), to a `Carrier` (in a _one-to-many_ relationship) and to a list of `Devices` (in a _many-to-many_ relationship).


Events
-

The `Events` model has a lot of arguments with information about the registered event. The _primary key_, is teh `id` of the event in the database. There are 4 kind of events: `ConnectivityEvent`, `TrafficEvent`, `StateChangeEvent` and `TelephonyEvent`. At the same time, a `TrafficEvent` could be a `MobileTrafficEvent`, `WifiTrafficEvent` or an `ApplicationTrafficEvent`. Finally, a `TelephonyEvent` could be a `GsmEvent` or a `CdmaEvent`.


* `ConnectivityEvent`: Reports connectivity changes
* `TrafficEvent`
    * `WifiTrafficEvent`: Reports amounts of traffic data send via wifi.
    * `MobileTrafficEvent`: Reports amounts of traffic data send via mobile network.
    * `ApplicationTrafficEvent`: Reports amounts of traffic data used for an Android Application. It's linked to an `Application`.
* `StateChangeEvent`: Records a change in the phone state.
* `TelephonyEvent`
    * `GsmEvent`: Reports a Gsm Event. It could be linked to a list of `Antennas`
    * `CdmaEvent`: Reports a Cdma Event.

Also, an `Event` is linked to a `Device`, and to a `Sim`.

Relationships
-

To create a new relationship between existent elements, for example a `Sim` and a `Device`, you must add one to the special atribute of the other instance, and automatically the application will generate a link between both elements. In code, this will be something like the following example:

```python
device = Device() #Create a new Device
sim = Sim() #Create a new Sim
sim.devices.append(device) #Link both elements

#Just for save the changes
db.session.add(sim)
db.session.add(device)
db.session.commit()
```

More about the relationships implementation in the model in the [Flask-SQLAlchemy documentation.](http://flask-sqlalchemy.pocoo.org/2.1/models/#declaring-models) 
