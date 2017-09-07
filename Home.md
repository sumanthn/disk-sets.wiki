# Maintaining large sets

A set is a collection unique items; In order to maintain a set the write operation can check if the element is present in the set and just skip insertion. However, read-check & update the set can be costly as set grows to a large size.  

There are cases where sets are large that it cannot be held in memory , hence need persistent storage to store the set.In case of disk based persistent set , read and then write leads to high latency in updating the set. This read-update combo should be avoided in order to maintain large sets.  

A simple way is to store items as they arrive , and during read operation return the unique items, filtering the duplicates. This approach increases the number of writes, and makes reads slow.  

## Avoiding large number of writes  

In case the item is already inserted into set , there is no need to write set again. This is can be done by maintaining a bloom filter for the set. The bloom filter allows for quick check and now with succinct representation the check is faster and scales.  

Thus read-update semantic is achieved to some extent with  bloom-filter & writes only. This approach allows large sets to be persisted with ease. Using LSM tree backed data stores allows for faster writes. Again, LSM backed stores allows for multiple duplicate items to be merged  during compaction & reads. 
Bloom Filter + LSM backed data stores thus allows for maintaining large persistent stores.

## Data stores & write path  

Redis based Bloom Filter for maintaining bloom filter for each set & actual set maintained in Hbase  
WritePath: Check in bloom , if not present queue to write to Hbase; if possibly present , ignore the item instance.  
Schema for persistent set in Hbase  
Each row has a row key and item id is the column name, the value can be anything or none, the trick to maintain a set even with multiple inserts of same item is to set version to 1. This will allow only one item to be returned upon read  
## Read Path  
Read directly from Hbase in case actual items are required; for other set operations like union , the bloom itself can be used. All other operations like intersection, difference involves reads on client side & appropriate operations on client side.
