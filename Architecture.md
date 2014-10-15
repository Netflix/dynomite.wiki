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
   
Local writes with the Dyno client employ *token aware* load balancing. The Dyno client is aware of the cluster topology of Dynomite within the same region, and hence can write directly to a specific node using consistent hashing.  
   
[[images/paper-image03.png]]  
   
Below, the Dyno client does a local write only (i.e local region) and the dynomite co-ordinator know its corresponding replica in the remote region and forwards on the write.

[[images/paper-image02.png]]  
  
Asymmetric replication looks slightly different. At some point in the future we could have another region where the capacity is different from the current regions. For example, assume that we have m2.4xl instances in us-east-1 and we have a 6 node token ring in vus-east-1. Then assume that in eu-west-1 we have only m2.2xl instances, hence we have a 12 node token ring in eu-west-1. 

In this scenario, key 30 goes to node  1 in us-east-1 but it goes to node 2 in eu-west-1. The Dyno client in each region is aware of the cluster topology and Dynomite is aware of all the topologies for remote regions (via gossip). By design, the client and server and respectively route the write to the correct set of nodes in both regions.  
   
[[images/paper-image01.png]] 
* DC  
* Rack

## Node  
* Dynomite  
* Redid/Memcache/other  
* Florida (sidecard apps)     