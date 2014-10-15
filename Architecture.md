## Architecture Overview 
[[images/dynomite-architecture.png]]
Dynomite and the target storage engine run on the same node. Clients connect to Dynomite, and requests are proxied to either the storage engine on the same node or Dynomite processes running on other nodes.  

We achieve the protocol mimicking for redis and memcache by using an open-source project from Twitter called twemproxy (AKA Nutcracker). As the request goes through a Dynomite node, the data gets replicated and eventually stored in the target storage.  The data can then be read back either through Dynomite or directly from the underlying storage’s API. Twemproxy provides out of the box support for both Redis and Memcached.  


## Topology (cluster)   
* Routing  
* Sharding  
* Replication  
Dynomite features a regular, consistent hash ring. Replication is asymmetric. When a key is hashed to the ring, its owner is the node proceeding it in the ring. As shown in the graphic below, key 30 belongs to node 1 and key 200 belongs to node 4.    
[[images/paper-image00.png]]  
[[images/paper-image01.png]]  
[[images/paper-image02.png]]  
[[images/paper-image03.png]] 
* DC  
* Rack

## Node  
* Dynomite  
* Redid/Memcache/other  
* Florida (sidecard apps)     