## Architecture Overview 
Dynomite and the target storage engine run on the same node. Clients connect to Dynomite, and requests are proxied to either the storage engine on the same node or to Dynomite processes running on other nodes.   

[[images/dynomite-architecture.png]]  

As the request goes through a Dynomite node, the data gets replicated and eventually stored in the target storage.  The data can then be read back either through Dynomite or directly from the underlying storage’s API. 