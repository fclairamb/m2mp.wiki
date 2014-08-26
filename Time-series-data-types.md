All these data types are protocol agnostic. It's what any kind of receiver should provide as final data type.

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
