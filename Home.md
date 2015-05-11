# Architecture

The general architecture is made to be avoid single point of failure, so that it can resist any kind of data-center failure. It uses [[cassandra|Why cassandra]] for storing all the data and [[NSQ|Why NSQ]] for handling the real-time events. In the end it looks a little bit like that:

![General architecture](http://i.mivi.fr/d7714b83fc57cbe7dab169f313ca779084abac08.x.900.png)

# Languages
* The core system is built in [[Go|Why Go]].
* Some checkup and conversion tools are built in python.
* The management web interface (which is not open-source) is in [[java|Why java]]. This is the language that was used for everything prior to Go.

# Database

Everything is organized around a simple and extensible [[cassandra|Why cassandra]] database.

These are the main column families of this database:
* [[Registry]] and [[registry structure]] : For pretty much everything
* [[Time series]] and [[time series data types]]: For devices and general time-related events

# Messaging

Messaging is used between the different components of the system. Everything is done through a NSQ server.

* [[Messages]]


# Protocols

There are two protocols supported as-is by the system:

* The [[M2MP protocol]] is a binary, bandwidth efficient protocol
* The [[ALIP protocol]] is a text based, simple protocol

They both support:
* Transmission of location-specific data in a bandwidth-optimized way
* Transmission of generic data
* Real-time settings and commands transmission

Some sample client implementations:
* M2MP
 * [C](https://github.com/fclairamb/m2mp-client-c)
 * [Go](https://github.com/fclairamb/m2mp/tree/master/go/m2mp-client)
 * [TC65i java](https://github.com/fclairamb/tc65lib/tree/master/tc65lib/src/org/javacint/control/m2mp)
* ALIP
 * [Go](https://github.com/fclairamb/m2mp/tree/master/go/client-alip)