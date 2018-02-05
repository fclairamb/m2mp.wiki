Why was cassandra chosen as the database backend ?

## Pros
* It is super simple to use in a multi-hosts / multi-datacenter environment
* It is relatively fast
* It is easy to repair / backup / restore
* I have used it for years without any major issue
* It is perfect for a simple multi-datacenter M2M scenario:
![](http://i.mivi.fr/abe2ada33aa776e9d266eea2a7a248e14b10bd95.x.900.png)
Please note that the dashed blocks are not related to cassandra but NSQ.

## Cons / Known issues
* Doing some simple analytics tasks can be hard
* It consumes a lot of memory. You should use a host with at least 8GB of RAM.
