Messages are exchanged between the different components of the system.

# General rules
## Messaging fields
* A ̀`_from` : Who sent this
* A `_to` : Who should receive this
* A `_call` : What kind of request or information are we conveying
* A `_time` : At what time the message was **sent** 

## Addresses
The chosen addresses should be `type of component`**/**`subtype_hostname`**/**`sub identifier`

Known topics are:
* events
* storage
* receivers
 * m2mp
* converters
 * m2mp


# Device handling
### On a network connection
    {
      "_from":"receivers/xps",
      "_to":"events"
      "_call":"device_connected",
      "connection_id":"1059",
      "source":"127.0.0.1:32877",
    }

### On a device identification
    {
      "_from": "receivers/xps",
      "_to": "events"
      "_call": "device_identified",
      "connection_id": "1",
      "device_id": "f042aa92-b965-80ab-a832-6d4b878f3d33",
      "source": "127.0.0.1:40027",
    }

### On a device disconnection
    {
      "_from": "receivers/xps",
      "_to": "events"
      "_call": "device_disconnected",
      "connection_duration": "3",
      "connection_id": "1",
      "device_id": "f042aa92-b965-80ab-a832-6d4b878f3d33",
      "source": "127.0.0.1:40027",
    }

# Receiver management
### When a new receiver arrives
    {
      "_from":"receivers/xps",
      "_to":"events",
      "_call":"new_receiver",
      "tcp_port":"3000"
    }

# New data storage
### Data storage
Most of the MQ communications will be about time serie data storage. It could be done directly by the receiver but it's easier for safe handling of data and diagnosis to do it on queues.

Request to store data will be done like that:

    {
      "_from":"receiver/xps",
      "_to":"storage",
      "_call":"store_ts",
      "data": {
        "key": "dev-a7ea6936-8dc9-4fc4-b62b-7e5d2f00c69b",
        "date_uuid": "611c30d8-2cd0-11e4-aede-b4b67644b786"
        "content": {"my-key":"my-value"}
      }
    }

All the storage processes should obviously use the same channel. But if they didn't, as the date is stored using the "`date_uuid`", it shouldn't create any data duplicate.