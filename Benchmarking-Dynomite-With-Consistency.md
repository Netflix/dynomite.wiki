With 0.5.4, Dynomite introduced local quorum consistency which means from the client's perspective, the write was written to a quorum number of nodes in the local data center. For reads, Dynomite still returns a random response in case there is mismatch in checksums of the data. The DC_QUORUM for reads is not strict.

With that in mind, Dynomite was put to test. It was expected that the throughput and latency would not be as good as DC_ONE, but the tests give a good idea of where Dynomite stands in terms of DC_QUORUM performance, how to do capacity planning for a given work load and paves the road for the work to come.

