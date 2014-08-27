All these data types are protocol agnostic. It's what any kind of receiver should provide as final data type.

Additionally to the described fields above, all stored data types must included:

* A key : what is this data about, usually a device identifier
* A type : what is this data
* A time : UUID of the time of data

The time should be the time should be related to when the data was actually acquired for most cases, but it can be when the data was received on the server, on when it was transmitted from a device, etc.

## Location
type: `sen:loc`

Fields: 

* `lat` : Latitude
* `lon` : Longitude
* `spd̀` : Speed (km/h)
* `alt` : Altitude (m)
* `sat` : Number of satellites in view
* `ang` : Direction angle
* `dop` : Dilution of precision

Example:

    {"lat":48.8, "lon":2.5, "spd":53}

## Sensor value
type: `sen:<name>`

Fields:

* value : Value

Example:

    type=sen:adc:1
    {"value":1500}

## Server related data
### Device identified
type: `_server`

This can be considered as the "connection" from the device to the server. It's actually the identification as the device might have connected several seconds before transmitting its identification request.

Fields:
* type: device_identified
* receiver: Name of the receiver
* connection_id : Id of the connection on the server

### Device connected
type: `_server`

This is when the device connected. It's actually saved after it was identified by the server.

Fields:
* type: device_connected
* receiver: Name of the receiver
* connection_id : Id of the connection on the server

### Device disconnected
type: `_server`

Fields:

* type: device_disconnected
* receiver: Name of the receiver
* connection_id : Id of the connection to the server
* connection_duration : Duration in the second of the connection to the server. 

The `connection_duration` is calculated from the actual TCP connection. It is not the time elapsed between `_server:device_identified` and `_server:device_disconnected`.

### Device ping
type: `_server`

Fields:

* type: device_ping
* receiver: Name of the receiver
* connection_id : Id of the connection to the server

### Device pong
type: `_server:device`

Fields:

* type: device_pong
* receiver: Name of the receiver
* connection_id : Id of the connection to the server

### Network dump

Network dump can be used to diagnose communication issues with a device.

#### Received data
type: `_server`

Fields:

* type: tcpdump
* receiver: Name of the receiver
* connection_id : Id of the connection to the server
* data : hex data of byte arrays received
* from: "`c`" for client, "`s`" for server