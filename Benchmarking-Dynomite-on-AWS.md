
One of our top priorities of Dynomite is to be able to scale a data store linearly with growing traffic demands. We have a symmetric deployment model at Netflix where Dynomite is deployed in every AWS zone and sized equally, as in same number of nodes in every zone. We want the capability to simultaneously scale Dynomite in every zone linearly as traffic grows in that region. 

## Test Setup

Client (workload generator) Cluster
* Client: [Dyno Java client](https://github.com/Netflix/dyno)
* Number of nodes: 24
* Region: us_east_1
* EC2 instance type: m3.2xlarge (30GB RAM, 8 CPU cores, Network throughput: high)
* Data size: 1024 Bytes
* Number of readers/writes: 50/50
* Read/Write ratio: 80/20 (the OPS was variable per test, but the ratio was kept 80/20)
* Demo application used a simple workload of just key value pairs for read and writes i.e the Redis GET and SET api. 
* Number of Keys: 1M

Dynomite Cluster
* Data store: Redis 2.8.9
* Operating system: Ubuntu 14.04.2 LTS
* Number of nodes: 3-48 (doubling every time)
* Region: us_east_1
* EC2 instance type: r3.2xlarge (61GB RAM, 8 CPU cores, Network throughput: high)
* Consistency: disabled (DC_ONE)
* % of RAM used by data store: 95% 

## Linear Scale Test

![Dynomite speed under different workloads](https://cloud.githubusercontent.com/assets/4562887/9853501/b7e5447e-5ab8-11e5-93c2-6d04c2375e41.png)

The throughput graphs above indicate that Dynomite can scale horizontally in terms of throughput. Therefore, it can handle even more traffic by increasing the number of nodes in a region.

Moreover, on a per node basis with r3.2xlarge nodes Dynomite can roughly process 33K reads OPS and around 10K write OPS concurrently from the client. This is because the traffic coming to each node is replicated in us_east_1 in 2 additional racks, therefore dribbling the effective throughput on a per node basis. For 1KB payload, as the graphs show the main bottleneck is the network. Therefore, switching to 10Gbps, Dynomite can provide even faster throughput.

Note that the actual provisioning formula is even more complicated as it is also affected by the design of the client application. For example, to get full benefit of a Dynomite cluster the number of client nodes on a per availability zone must be larger than the corresponding ones on Dynomite. This will ensure that the client traffic is evenly distributed across the Dynomite cluster. One has also take into account the thread locking on the client side. 

![Dynomite average latency under different workloads](https://cloud.githubusercontent.com/assets/4562887/9853508/ba0673ea-5ab8-11e5-8931-452bfc21627b.png)

The average and median latency values show that Dynomite can provide sub-millisecond latency to the client. More specifically, Dynomite does not add any extra latency as it scales to higher number of nodes, and therefore throughput. Overall, the Dynomite node adds around 20% of the average latency. Note that by Dynomite node we refer to the node that contains both Dynomite and Redis. Hence for the above results we do not distinguish on whether Dynomite layer or Redis contributes to the latency. 

![Dynomite 99th percentile latency under different workloads](https://cloud.githubusercontent.com/assets/4562887/9853510/bcce29ce-5ab8-11e5-99d5-369981d895ca.png)

At the 99th percentile Dynomite's latency is 0.4ms and does not increase as we scale the cluster up/down. More specifically, the network is the major reason for the 99th percentile latency, as Dynomite's node effect is <2%.

## Conclusion

This test was performed in order to give us some more insights about Dynomite and how to size our clusters. Probably one can achieve better results with better nodes and fewer number of nodes. One other observation is that AWS tends to throttle throughput if the benchmark application is running for a long time. As a future work, we plan to show further results with the consistency feature enabled.