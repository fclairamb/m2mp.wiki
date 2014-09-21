Why was cassandra chosen as the database backend ?

## Pros
* It is super simple to use in a multi-hosts / multi-datacenter environment
* It is relatively fast
* It is easy to repair / backup / restore
* I have used it for years without any major issue
* It is perfect for a simple multi-datacenter M2M scenario:
![](http://i.mivi.fr/a1232ee14749083d55a3e9ec79ae92d9c6e19a2c.x.900.png)
Please note that the dashed blocks are not related to cassandra but NSQ.

## Cons / Known issues
* Doing some simple analytics tasks can be hard
* It consumes a lot of memory. You should use a host with at least 8GB of RAM.
