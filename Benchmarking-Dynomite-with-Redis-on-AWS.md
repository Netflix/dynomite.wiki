
One of Dynomite's top priorities is to be able to scale a data store linearly with growing traffic demands. We have a symmetric deployment model at Netflix where Dynomite is deployed in every AWS zone and sized equally, as in same number of nodes in every zone. Dynomite is built for Active-Active for Multi-Regional Resiliency. At the same time, we want the capability to simultaneously scale Dynomite in every zone linearly as traffic grows in that region. Hence we performed some stress tests of Dynomite with Redis. From these tests we received a lot of intuition that assisted us in improving our code base and sizing properly our clusters for Netflix production applications. 

## Dynomite Consistency
Dynomite extends eventual consistency to tunable consistency in the local region. The consistency level specifies how many replicas must respond to a write/read request before returning data to the client application. Read and write consistency can be configured to manage availability versus data accuracy. Consistency can be configured for read or write operations separately (cluster-wide). There are two configurations.

**DC_ONE**:
Reads and writes are propagated synchronously only to the node in the local rack (Availability Zone) and asynchronously replicated to other Racks and regions.

**DC_QUORUM**:
Reads and writes are propagated synchronously to quorum number of nodes in the local data center and asynchronously to the rest. The DC_QUORUM configuration writes to the number of nodes that make up a quorum. A quorum is calculated, and then rounded down to a whole number. The operation succeeds if the read/write succeeded on a quorum number of nodes.
## DC_ONE Consistency:
Dynomite, being rack aware provides DC_ONE consistency by default. What it means is that the co-ordinator will wait for the write to the local rack finish before acknowledging to the client, while replication to other racks and data centers happen in the background asynchronously. In case of read, the read is only fulfilled from the local rack.

### Test Setup

Client (workload generator) Cluster
* Client: [Dyno Java client](https://github.com/Netflix/dyno)
* Number of nodes: 24
* Region: us-east-1
* EC2 instance type: m3.2xlarge (30GB RAM, 8 CPU cores, Network throughput: high)
* Data size: 1024 Bytes
* Number of readers/writes: 80:20 ratio of reader to writer threads. Varies with Dynomite cluster at 32 readers/8 writers per Dynomite Node
* Read/Write ratio: 80/20 (the OPS was variable per test, but the ratio was kept 80/20 and roughly about 40-80K operations per dynomite node. By operation, we mean it were requests from the client and not just operations at the dynomite node. We did not use pipeline requests which will further provide better results.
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

The test was performed in a single region (us-east-1) with 3 availability zones. For example, a Dynomite cluster of 3 nodes means that there was 1 node per availability zone. However all three nodes take client traffic as well as replication traffic from peer nodes.

### Linear Scale Test With DC_ONE

![Dynomite speed under different workloads](https://cloud.githubusercontent.com/assets/12148455/10854660/567b170c-7efa-11e5-97a2-0837cb143bd6.png)
The throughput graphs indicate that Dynomite can scale horizontally in terms of throughput. Therefore, it can handle even more traffic by increasing the number of nodes per region.

Moreover, on a per node basis with r3.2xlarge nodes, Dynomite can roughly process 33K reads OPS and around 10K write OPS concurrently from the client. This is because the traffic coming to each node is replicated to two other availability zones, therefore dribbling the effective throughput on a per node basis. For 1KB payload, as the graphs show the main bottleneck is the network (potentially being around 1Gbps - EC2 instances just say "high" network). Therefore, switching to 10Gbps, Dynomite can potentially provide even faster throughput. 

However, the actual provisioning formula is more complicated as it is also affected by the design of the client application. For example, to get full benefit of a Dynomite cluster the number of client nodes on a per availability zone at the client application must be larger than the corresponding ones on Dynomite. This will ensure that the client traffic is evenly distributed across the Dynomite cluster. Moreover, one has also take into account the thread locking on the client side and the number of connections made to each dynomite node. 

<!-- ![Dynomite average latency under different workloads](https://cloud.githubusercontent.com/assets/4562887/9863859/ba5158a2-5af8-11e5-867d-13a8087798bf.png) -->
![Average & Median Latency](https://cloud.githubusercontent.com/assets/12148455/10853789/35fbfdca-7ef5-11e5-970b-22caad4a807b.png)


The average and median latency values show that Dynomite can provide sub-millisecond latency to the client application. More specifically, Dynomite does not add any extra latency as it scales to higher number of nodes, and therefore throughput. Overall, the Dynomite node adds around 20% of the average latency and the rest of it is a result of network latency. Finally, by Dynomite node we refer to the node that contains both Dynomite and Redis. Hence for the above results we do not distinguish on whether Dynomite layer or Redis contributes to the average latency. 

<!-- ![Dynomite 99th percentile latency under different workloads](https://cloud.githubusercontent.com/assets/4562887/9863861/bc9349ae-5af8-11e5-8e96-ec6377c31826.png) -->
![95th Percentile Latency](https://cloud.githubusercontent.com/assets/12148455/10833886/58dc785e-7e52-11e5-9bef-25adc25ad31a.png)

<!-- ![99th Percentile Latency](https://cloud.githubusercontent.com/assets/12148455/10833902/745ebd9e-7e52-11e5-8a90-1ad2518e25fd.png) -->

At the 95th percentile Dynomite's latency is 0.4ms and does not increase as we scale the cluster up/down. More specifically, the network is the major reason for the 95th percentile latency, as Dynomite's node effect is <10%.

# Consistency

With 0.5.4, Dynomite introduced local quorum consistency. What it means from the client's perspective is, the reads and writes are written to a quorum number of nodes synchronously in the local data center. With that in mind, Dynomite was put to test. We want to check where Dynomite stands in terms of performance with DC_QUORUM, although it is expected that the throughput and latency will not be as good as DC_ONE. This exercise also tells us on how to do capacity planning for a given work load and paves the road for the work to come.

## Test Setup:
The test setup was similar to what we used for DC_ONE tests above except that work load generated by the client node was reduced to half. Consistency was set to DC_QUORUM on all dynomite nodes.

## Linear Scale Test With DC_QUORUM

![Dynomite Speed With Consistency](https://cloud.githubusercontent.com/assets/12148455/10854365/7f13846c-7ef8-11e5-8531-d6ce079af74a.png)
Looking at the graph it is clear that dynomite still scales well as the cluster nodes are increased. Moreover it is observed that a dynomite node maxes out at about 15K IOPS per node in our setup when the cluster spans a single region. This is a good indicator to help in capacity planning of the Dynomite deployments.

![Average & Median Latency With Consistency](https://cloud.githubusercontent.com/assets/12148455/10853627/4b0d7262-7ef4-11e5-8d44-ca0d44dd62b4.png)
Compared to DC_ONE, the average and median latency increased here which was expected. The latency now includes a hop to two other availability nodes and operations on the nodes.

![95th Percentile Latency With Consistency](https://cloud.githubusercontent.com/assets/12148455/10833855/43765cb4-7e52-11e5-936f-5e4529dcc6f2.png)
The 95th percentile at the client side is still below 4ms which is very good. However the contribution of Dynomite to this latency increased compared to DC_ONE.

<!-- ![99th Percentile Latency With Consistency](https://cloud.githubusercontent.com/assets/12148455/10833931/9c008bfc-7e52-11e5-81f1-56b9b89f0a0c.png) -->

## Conclusion

This test was performed in order to give us some more insights about Dynomite and how to size our clusters. Probably one can achieve better results with better nodes (vertical vs horizontal scaling) or fewer availability zones. For example, in our experiment we used 3 availability zones in us-east-1, which is a common deployment in most production clusters at Netflix. Decreasing the availability zones in a region can result in fewer traffic across availability zones, therefore more bandwidth being availability for the client connections. Similarly, adding beefier nodes (especially with 10Gbps network) can further increase the throughput. However, this will increase the cost of each EC2 instance in the deployment. Therefore, Dynomite gives the option to balance between cost and type of scaling. One final observation is that AWS tends to throttle throughput if the benchmark application is running for a long time.