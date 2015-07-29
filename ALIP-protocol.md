# Motivations
* Make a protocol as simple as possible into devices
* Reduce the bandwidth consumption (but without the cost of adding complexity)

The overall goal is  to allow any kind of low-cost device and any developer to communicate with server easily.

# Basics
So the basic ideas are to :
* Use a simple text protocol (similar to HTTP/SMTP/POP)
* Make the messages as short as possibles
* Keep a TCP connection open all the time by sending periodic keep-alive frames.
* Unlike most text network protocols, it is asynchronous.

# Protocol
## Introduction
### Overview

The device connects to the server, identifies itself and then is free to send any command it wants and has to respond to any command it receives.

## Identification
    
    --> ID <id>
    <-- ID <result>

`<id>` must have the form "`type:identifier`" like "`imei:12345678`".

`<result>` will be "`1`" for success and "`0`" in case of failure.

## Data transmission

### Data dating
Data dated with the current time (on the server side):

    --> D <type> <data>

Data dated with the device's time:

    --> E <date> <type> <data>

Data transmitted directly in JSON

    --> J <date> <type> <JSON data>

It is used to send special data or to replay old data to make demonstration.

### Types of data

Type          | Short identifier | Actual identifier | Data
------------- | ---------------- | ----------------- | ---------------------------
Location      | `L`              | `sen:loc`         | `<latitude>,<longitude>[,<speed>[,<altitude>]]`
Location      | `G`              | `sen:loc`         | `<date>,<latitude>,<longitude>[,speed[,altitude]]`
Door          | `D`              | `sen:door`        | `0` for open / `1` for closed
Alarm         | `Ala`            | `alarm`           | `0` when not used, `1` when triggered
Temperature   | `T`              | `sen:temp`        | Temperature in °C
Fuel          | `F`              | `sen:fuel`        | Fuel in any unit
Engine        | `E`              | `sen:engine`      | Engine status (1 for running, 0 for stopped)
ADC <nb>      | `A<nb>`          | `sen:adc:<nb>`    | ADC <nb> value
Input <nb>    | `DI<nb>`         | `sen:gpio:<nb>`   | GPIO <nb> input
Version       | `VER`            | `sen:version`     | `<program>/<version of the program>`
Listed sensor | `LS:<name>`      | `lsen:<name>`     | Anything

Any other kind of sensor is accepted but will only be treated as a raw string value.

Listed sensors are like any other sensors except that they become part of an automatically sensors list. This list is built to be requested by mobile webservices (and possible web pages).

### Date format

The format can be in:
* unix timestamp
* In format `YYmmddDDHHMMSS`
* In format `YYYYmmddDDHHMMSS`

Any of these formats can be differentiated on the server side.

## Getting time

The time can be fetched from the server in the unix timestamp format, which is the number of second since 01/01/1970 00:00:00, using the `T` command:

    --> T
    <-- T <time>

## Acknowledge
Can be used, _once identified_, to:
* Make sure the server received everything
* Wake up the connection (every 15 minutes)

An acknowledge has the following format:

    --> A <anything>
    <-- B <anything>

It works both ways.

## Commands management

A command is sent from the server like this:

    <-- C <id> <command>

Then the client has to acknowledge it before executing it:

    --> C A <id>

Commands that should be supported are:
* `restart`
* `update [<url>]`

## Settings management

### A setting a set from the server
Settings are sent from the server like this:

    <-- S S <name> <value>

And then the client acknowledges them:

    --> S G <name> <value>

If the client doesn't handle a setting, it has to report it:

    --> S U <name>

### A setting is retrieved from the server

Request:

    <-- S G <name>

Response:

    --> S G <name> <value>

### The server requests all settings

    <-- S GA
    --> S G <setting1> <value 1>
    --> S G <setting2> <value 2>
    --> S G <setting3> <value 3>

### The client requests all settings

    --> S GA
    <-- S S <setting1> <value 1>
    <-- S S <setting2> <value 2>
    <-- S S <setting3> <value 3>

### The client changes a setting

    --> S S <setting1> <value 1>

## Error
If an error occurs, a message will be sent with the following form

It can be sent on the server side:

    <-- ERR <error message>

It can also be sent on the client side:

    --> ERR <error message>

In which case, it will appear in the data of the device.

## Disconnection
A client can simply drop the connection if it needs to. To make sure last data was acknowledge, it should always sent an ack message.

A client can also issue a clean disconnection with a reason for disconnecting with a `QUIT` command, for example in an OTAP scenario, it should look something like this:

    <-- C 1 update
    --> C A 1
    --> QUIT I have to restart
    <-- QUIT bye bye

## File download

To download a file, you should first issue its name:

    --> F N <file>
    <-- F N <status>

Status will be:

* 1 for found
* 0 for not existing

You can get its size:

    --> F S
    <-- F S <size>

Then you can download it:

    --> F G <offset> <size>
    <-- F G <offset> <data in hex>

You can also get the CRC of a file:

    --> F C <offset> <size>
    <-- F C <offset> <size> <crc32>

A sample file fetching communication would look like like this:

We request a file named "file.bin":

    --> F N file.bin
    <-- F N 1

We request its size:

    --> F S
    <-- F S 25

We fetch the first 20 bytes:

    --> F G 0 20
    <-- F G 0 0102030405060708090A0102030405060708090A

And then the next 20 bytes (but there are only 5 remaining):

    --> F G 20 20
    <-- F G 20 0102030405

And we generate a CRC of the total (we ask for 40 bytes of CRC but it will be calculated on 25):

    --> F C 0 40
    <-- F C 0 40 A0A1A2A3
 
# Debugging

For debugging, some additional commands have been added:

## Last data
It is possible to see the last data stored on the server with the `DB LAST` command, it should look something like this:

    --> DB LAST
    <-- BEGIN LAST
    <-- 2014-10-29 00:01:56.009393832 +0000 UTC,              _server, {"connection_id":"91","source":"127.0.0.1:28924","type":"device_identified"}
    <-- 2014-10-29 00:01:52.000250052 +0000 UTC,              _server, {"connection_id":"91","source":"127.0.0.1:28924","type":"device_connected"}
    <-- 2014-10-28 22:38:44.000825582 +0000 UTC,              _server, {"connection_duration":8,"connection_id":"79","source":"81.65.196.69:33878","type":"device_disconnected"}
    <-- 2014-10-28 22:38:39.009768936 +0000 UTC,              _server, {"connection_id":"79","source":"81.65.196.69:33878","type":"device_identified"}
    <-- 2014-10-28 22:38:35.006798438 +0000 UTC,              _server, {"connection_id":"79","source":"81.65.196.69:33878","type":"device_connected"}
    <-- END

## Connection source

    --> DB SOURCE
    <-- DB SOURCE <ip>:<port> <id on the server side>
