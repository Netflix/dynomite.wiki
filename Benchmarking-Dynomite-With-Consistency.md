With 0.5.4, Dynomite introduced local quorum consistency which means from the client's perspective, the write was written to a quorum number of nodes in the local data center. For reads, Dynomite still returns a random response in case there is mismatch in checksums of the data. The DC_QUORUM for reads is not strict.

With that in mind, Dynomite was put to test. It was expected that the throughput and latency would not be as good as DC_ONE, but the tests give a good idea of where Dynomite stands in terms of DC_QUORUM performance, how to do capacity planning for a given work load and paves the road for the work to come.

## Test Setup

Client (workload generator) Cluster:
* Client: [Dyno Java client](https://github.com/Netflix/dyno)
* Number of nodes: 24
* Region: us-east-1
* EC2 instance type: m3.2xlarge (30GB RAM, 8 CPU cores, Network throughput: high)
* Data size: 1024 Bytes
* Number of readers/writes: 80:20 ratio for readers to writers starting with 1 writer for a 3 node Dynomite cluster 
* Read/Write ratio: 80:20 ratio starting at 1000 writes for a 3 node Dynomite Cluster and scaling up as the cluster size increases.
* Number of Keys: 1M
* Demo application used a simple workload of just key value pairs for read and writes i.e the Redis GET and SET api. 

Dynomite Cluster
* Data store: Redis 2.8.9
* Operating system: Ubuntu 14.04.2 LTS
* Number of nodes: 3-48 (doubling every time)
* Region: us-east-1
* EC2 instance type: r3.2xlarge (61GB RAM, 8 CPU cores, Network throughput: high)
* Consistency: Enabled (DC_QUORUM)
* % of RAM used by data store: 95% 
