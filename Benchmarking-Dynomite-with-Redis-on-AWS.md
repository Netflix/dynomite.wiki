
One of Dynomite's top priorities is to be able to scale a data store linearly with growing traffic demands. We have a symmetric deployment model at Netflix where Dynomite is deployed in every AWS zone and sized equally, as in same number of nodes in every zone. We want the capability to simultaneously scale Dynomite in every zone linearly as traffic grows in that region. Hence we performed some stress tests of Dynomite with Redis. From these tests we received a lot of intuition that assisted us in improving our code base.

## Test Setup

Client (workload generator) Cluster
* Client: [Dyno Java client](https://github.com/Netflix/dyno)
* Number of nodes: 24
* Region: us-east-1
* EC2 instance type: m3.2xlarge (30GB RAM, 8 CPU cores, Network throughput: high)
* Data size: 1024 Bytes
* Number of readers/writes: 50/50
* Read/Write ratio: 80/20 (the OPS was variable per test, but the ratio was kept 80/20)
* Number of Keys: 1M
* Demo application used a simple workload of just key value pairs for read and writes i.e the Redis GET and SET api. 


Dynomite Cluster
* Data store: Redis 2.8.9
* Operating system: Ubuntu 14.04.2 LTS
* Number of nodes: 3-48 (doubling every time)
* Region: us-east-1
* EC2 instance type: r3.2xlarge (61GB RAM, 8 CPU cores, Network throughput: high)
* Consistency: disabled (DC_ONE)
* % of RAM used by data store: 95% 

The test was performed in a single region (us-east-1) with 3 availability zones. For example, a Dynomite cluster of 3 nodes means that there was 1 node per availability zone.
## Linear Scale Test

![Dynomite speed under different workloads](https://cloud.githubusercontent.com/assets/4562887/9853501/b7e5447e-5ab8-11e5-93c2-6d04c2375e41.png)

The throughput graphs indicate that Dynomite can scale horizontally in terms of throughput. Therefore, it can handle even more traffic by increasing the number of nodes per region.

Moreover, on a per node basis with r3.2xlarge nodes, Dynomite can roughly process 33K reads OPS and around 10K write OPS concurrently from the client. This is because the traffic coming to each node is replicated in us_east_1 in 2 additional availability zones, therefore dribbling the effective throughput on a per node basis. For 1KB payload, as the graphs show the main bottleneck is the network (potentially being around 1Gbps - EC2 instances just say "high" network). Therefore, switching to 10Gbps, Dynomite can potentially provide even faster throughput. 

However, the actual provisioning formula is more complicated as it is also affected by the design of the client application. For example, to get full benefit of a Dynomite cluster the number of client nodes on a per availability zone at the client application must be larger than the corresponding ones on Dynomite. This will ensure that the client traffic is evenly distributed across the Dynomite cluster. Moreover, one has also take into account the thread locking on the client side. 

![Dynomite average latency under different workloads](https://cloud.githubusercontent.com/assets/4562887/9863859/ba5158a2-5af8-11e5-867d-13a8087798bf.png)

The average and median latency values show that Dynomite can provide sub-millisecond latency to the client application. More specifically, Dynomite does not add any extra latency as it scales to higher number of nodes, and therefore throughput. Overall, the Dynomite node adds around 20% of the average latency and the rest of it is a result of network latency. Finally, by Dynomite node we refer to the node that contains both Dynomite and Redis. Hence for the above results we do not distinguish on whether Dynomite layer or Redis contributes to the average latency. 

![Dynomite 99th percentile latency under different workloads](https://cloud.githubusercontent.com/assets/4562887/9863861/bc9349ae-5af8-11e5-8e96-ec6377c31826.png)

At the 99th percentile Dynomite's latency is 0.4ms and does not increase as we scale the cluster up/down. More specifically, the network is the major reason for the 99th percentile latency, as Dynomite's node effect is <2%.

## Consistency
With 0.5.4, Dynomite introduced local quorum consistency. What it means from the client's perspective is, the reads and writes are written to a quorum number of nodes synchronously in the local data center. With that in mind, Dynomite was put to test. We want to check where Dynomite stands in terms of performance with DC_QUORUM, although it is expected that the throughput and latency will not be as good as DC_ONE. This exercise also tells us on how to do capacity planning for a given work load and paves the road for the work to come.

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

The test was performed in a single region (us-east-1) with 3 availability zones. For example, a Dynomite cluster of 3 nodes means that there was 1 node per availability zone.
## Linear Scale Test

![Dynomite speed under different workloads](https://cloud.githubusercontent.com/assets/12148455/10744925/cbec3cb2-7bfa-11e5-8036-a3fec8fd7202.png)

![Dynomite average latency under different workloads](https://cloud.githubusercontent.com/assets/12148455/10744944/f2c52e8e-7bfa-11e5-8cd9-a3d01b4dcd29.png)

![Dynomite 99th percentile latency under different workloads](https://cloud.githubusercontent.com/assets/12148455/10744967/0c7cea06-7bfb-11e5-888c-eb6468e7d0a2.png)

## Conclusion

This test was performed in order to give us some more insights about Dynomite and how to size our clusters. Probably one can achieve better results with better nodes (vertical vs horizontal scaling) or fewer availability zones. For example, in our experiment we used 3 availability zones in us-east-1, which is a common deployment in most production clusters at Netflix. Decreasing the availability zones in a region can result in fewer traffic across availability zones, therefore more bandwidth being availability for the client connections. Similarly, adding beefier nodes (especially with 10Gbps network) can further increase the throughput. However, this will increase the cost of each EC2 instance in the deployment. Therefore, Dynomite gives the option to balance between cost and type of scaling. One final observation is that AWS tends to throttle throughput if the benchmark application is running for a long time. As a future work, we plan to show further results with the consistency feature enabled.