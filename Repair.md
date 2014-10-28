###Dynomite Repair Design

A process, running outside the dynomite instances, initiates and co-ordinates the repair process. The implementation details are being hashed out. However, the goal is to make it compatible with open source release, and facilitate open source useability.

After quite deliberation, for round 1, we have settled on transparently embedding timestamp in the values associated with the key. Transparency is posible because the Dynomite process is a proxy to Redis.

Timestamp will be inserted a delimiter at the end of the value., which is number of millis since 
Repair Process.  Del state will be recorded too.

As we currently don't support Pub-Sub and HyperLogLog functionality in Redis we don't have to worry about repairing them yet.

Details:
All nodes are nudged to dump a snapshot of their data using the Redis "BGSAVE" command, and the successful completion of the backup is validated with "LASTSAVE" command.

Once the snapshot is ready, a process on the node computes the hash of the value for every key and element in the snapshot. Once all the hashes are computed this data is pushed to the repair process. This basically is a merkle tree with a max depth of 2.

The idea is to normalize into the same kind of merkle tree representation for a simple unified repair process. 

  Every data type is treated as a Key-Value pair or nested Key-Value pairs. Computing the hash for the different data types:

1.   Key - Value ->  Key -> hash(Value)
 * E.g.  "key1" = "value1"
 * Merkle Tree:  
    "key1" -> hash("value1")
  
2.   Lists
    Key -> hash (all elements)
         Key is element index -> hash(element[index])

    Example  
    mylist  
        1  
        2  
        3  

    Merkle Tree  
    "mylist" -> hash(1,2,3)  
    "1" -> hash(1)  
    "2" -> hash(2)  
    "3" -> hash(3)  

3.   The Hashes merkle tree gets built similar to the list datatype, except the key in the hash datatype is  
4.   The merkle tree for a Set datatype is built similar to the Lists data type. The value is used as a key instead of the index of the element.  
5.   The merkle tree for sorted sets is build similar to the Hashes. The key is the member (element) and the value is the score for that element.  


At a high level, here is how it goes:

1. Repair job (external process) starts the repair targeting a Dynomite node.  
2. The repair job takes snapshots at that moment on all replicas which own the same data of that node.   
3. Now, there are 2 options:

 * The repair job starts downloading the data, building merkle trees on the data as described above and compare to identify a list of problematic keys which need to have their values to be synced or repaired.  
 * A helper process running on the Dynomite node (inside Florida or another script) read the Redis' dump file, produce a much smaller file for merkle tree and send the merkle file back to the repair job. Then the repair job just leverages on merkle files to produce a list of problematic keys.

4. Using the list of keys, repair job will tickle Dynomite in an throttling way: a subset of keys at a time.  
5. Dynomite, which we will enhance to support the tickle API, will start downloading data from its replicas for a given key, base on the written timestamps on the replicas' values (describe above), compare and take out the correct value to save into its local Redis storage.  
6. Repeat for another Dynomite node. 
