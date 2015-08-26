Consistency has been introduced to Dynomite in version 0.5.0 in the local region. There are two configurations.

**LOCAL_ONE**:
Reads and writes are propagated synchronously only to the node in the local Rack (Availability Zone) and asynchronously replicated to other Racks and regions.

**LOCAL_QUORUM**:
Reads and writes are propagated synchronously to quorum number of nodes in the local region and asynchronously to the rest.

Consistency can be configured for read or write operations separately (clusterwide)
