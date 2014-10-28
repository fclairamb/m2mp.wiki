# Motivations
* Make a protocol as simple as possible into devices
* Reduce the bandwidth consumption (but without the cost of adding complexity)

The overall goal is  to allow any kind of low-cost device and any developer to communicate with server easily.

# Basics
So the basic ideas are to :
* Keep a TCP connection open all the time by sending periodic keep-alive frames.
* Use a simple text protocol (similar to HTTP/SMTP/POP)
* Make the messages as short as possibles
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

    --> E <time> <type> <data>

### Types of data

Type          | Short identifier | Data
------------- | ---------------- | ---------------------------------------------
Location      | `L`              | `<latitude>,<longitude>[,<speed>[,<altitude>]]`
Door          | `D`              | `0` for open / `1` for closed
Alarm         | `Ala`            | `0` when not used, `1` when triggered
Temperature   | ̀`T`              | Temperature
ADC <nb>      | `A<nb>`          | ADC <nb> value

### Date format

## Getting time

The time can be fetched from the server in the unix timestamp format, which is the number of second since 01/01/1970 00:00:00, using the `T` command:

    --> T
    <-- T <time>

## Acknowledge
Can be used to:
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
* restart
* update [<url>]

## Settings management

Settings are sent from the server like this:

    <-- S S <name> <value>

And then the client acknowledges them:

    --> S A <name> <value>

## Error
If an error occurs, a message will be sent with the following form

    ERR <error message>