# Architecture


# Database

Everything is organized around a simple and extensible database.

* [[Registry]] and [[Registry structure]] : For pretty much everything
* [[Time series]] : For devices and general events data
* [[Time series data types]] : The different kinds of data that can be stored as time-serie data

# Messaging

Messaging is used between the different components of the system. Everything is done through a NSQ server.

* [[Messages]]


# Protocol

The M2MP protocol is an extendable protocol used on some devices.

* [[M2MP protocol]]

Some implementations:
* [C](https://github.com/fclairamb/m2mp-client-c)
* [Go](https://github.com/fclairamb/m2mp/tree/master/go/m2mp-client)
* [TC65i java](https://github.com/fclairamb/tc65lib/tree/master/tc65lib/src/org/javacint/control/m2mp)