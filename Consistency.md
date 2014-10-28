##Consistency 
Consistency in Dynomite is a top priority. 

In our initial tests, we measured the date consistency for writes to become available on all range-owning replicas (of the milestone 1 codebase) by writing 1000 key/value pairs to Dynomite in one region, then reading the other region for the same keys. 

After running the ‘insert’ script described above and we queried the other region for the full key set independently and compared the results. In continued test, we are seeing a convergence rate of 100%; that is, 100% of the data was consistent between the two regions.   However, we expect there will be some consistency errors as we stress the same system with more traffic.  
