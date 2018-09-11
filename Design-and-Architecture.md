## Architecture

![](https://preview.ibb.co/dCksvU/Screen_Shot_2018_09_11_at_5_53_19_AM.png)

## Design and Flow
* Node instance `affable-api-producer`, continuously sends request to Mockstagram API and produces records in `influencers` topic. The producer is configured to acknowledge records only after certain interval, so the publishing to topic has less latency.
* Java consumer instance `DBConsumer`, reads from the `influencers` topic and updates the data in Cassandra. For this exercise, the `influencer` topic has 10 partitions, so 10 `DBConsumer` consumer is the max instances we can have. As Cassandra is updated, the same record is produced into another topic `influencers-analytics`.
* Java consumer instance `AnalyticsConsumer`, reads from the `influencers-analytics` topic and does other calculations. Redis is used for `ranking` and calculating running `average followers across`, while InfluxDB is used for `aggregations`, `real and time series analytics`.
* For influencer's dashboard, `affable-dashboard` service is used. In the dashboard, an influencer's `rank`, `information`, `average followers across` and `time series graphs` can be viewed.
* If the influencer is marked suspicious, he is immediately taken out of ranking and is marked suspicious in the dashboard itself.

## Decisions
#### Choosing the right database

First decision to be taken, was between `SQL` and `NOSQL`

###### What we need?
* A database which is very write intensive. SQL databases writes/updates are slower because it finds/writes at the exact index in the B tree.
* No transactional processing needed.
* Need high availability, partitioning with tolerable consistency. SQL databases tend to focus more on availability and consistency, instead of partitioning.

On the basis of above requirement, `NOSQL` is the clear winner.

#### Choosing the right NoSQL database

Though there are abundant NoSQL databases out here, I considered 4 databases `MongoDB`, `Cassandra`, `CouchDB`, `HBase` for the purpose of this pipeline.
Let us evaluate each one by one -

##### 1. CouchDB
**Pros**
* Simplicity. You can store any JSON data, and each document can have any number of binary attachments.
* Highly available writes because of eventual consistency.

**Cons**
* Benchmark suggests that CouchDB takes extra space for overhead, which is a major disadvantage as compare to other database.
* Though a good feature in CouchDB, for our use case we don't need to use offline replication of CouchDB. CouchDB is designed so that applications can be run at the edge of the network. These applications are available even when internet connectivity fails.

##### 2. MongoDB
**Pros**
* schema-less. If you have a flexible schema, this is ideal for a document store like MongoDB. But for our usecase the incoming data from API would not be very complex and frequently changing.
* Flexible query and indexing on multiple fields. No requirement for our current use case.

**Cons**
* MongoDB's global write lock tends to become more painful.
* Writes are more problematic in MongoDB, partly because of the b-tree based storage engine, but more because of the per database write lock.

##### 3. Cassandra
**Pros**
* Highly scalable, high performance distributed database designed to handle large amounts of data across many commodity servers.
* Provides high availability with no single point of failure. 
* Cassandra's storage engine provides constant-time writes no matter how big your data set grows
* Writes are fastest because the keys are randomly partitioned, but option to configure consistency for reading and writing.
* Option to set write durability on/off. If write durability is enabled all writes to a replica node are recorded both in memory and in a commit log on disk before they are acknowledged as a success.

**Cons**
* No support for aggregation, join and searching. (No current use cases)

##### 4. HBase
**Pros**
* Highly available writing because of use of write ahead logs for inserts and updates.
* Highly scalable and can handle very large volumes of data.
* Very flexible on schema design/no fixed schema.

**Cons**
* Unlike Cassandra, not writing simultaneously to log and cache, which makes writing slower.
* Single point of failure (when only one HMaster is used)

If we look at HDFS and Cassandra from the perspective of the CAP theorem, the former will represent CP and the latter – either AP or CP properties. The presence of consistency in Cassandra’s list can be quite puzzling. But, if needed, your Cassandra specialists may tune the replication factor and data consistency levels for writes and reads. As a result, Cassandra will lose the Availability guarantee, but gain a lot in Consistency. At the same time, there’s no possibility to change the CAP theorem orientation for HDFS.

**`Based on the above analysis, Cassandra seems to be clear winner for our use case.`**

Also, I also experimented with using MapRDB for my use case, as I had read that it has great write performances (better than Cassandra/Hbase) [LINK](https://dzone.com/articles/mongodb-investigate-queries-with-explain-and-index). The reason for it being so much faster, is mainly because it is built on its native MapR-FS platform. This enables it to write data directly to File System, without any latency of any middle hops.

Installed MaprFS sandbox on my MacBook, but due its requirement of 8 GB memory minimum memory, I was facing OutOfMemory Issues.

## Ranking and averaging in the fastest way
There was a big challenge of calculating rank/averages in realtime and in the fastest way possible. I had two options -

1. Calculate rank of an influencer on need basis.
2. Compute running rank of an influencer.

`I chose the second approach and my reasons are -`
* Calculating and aggregating ranks for every request can quickly becomes a bottleneck for performance.
* By choosing to calculate running ranks, I can utilize the streaming information and also, serve the results in constant time to the user regardless of the total number of users.

Ranking and averaging is done using Redis. 
Redis provides constant access time for influencer's followers, that increased the overall complexity of calculating rank/averages.

### Why I didn't use secondary indexing for ranking?
Our use case is write intensive, with ideal updates of around 16k/sec. Secondary indexes are good when writing less and reading more. With so many updates, the writing performance of a database with secondary index would degrade further.

## Real and time-series analytics - InfluxDB
* InfluxData includes the open source time-series database InfluxDB. It supports high write loads, large data set storage.
* InfluxDB also makes it easy to analyze data by providing an easy-to-use SQL-like query language.
* Retention policies to discard/delete any unwanted data.
* InfluxDB very well with the TICK stack (Telegraf - for data capturing, Influx - for analytics, Chronograf - for dashboarding, Kapacitor - for alerting).

## Challenges

1. Choosing the right database, so that all the use cases are covered sufficiently
2. Ranking in Redis as it doesn't provide dense ranking out of the box. Had to implement an algorithm to do this. 
3. Tweaking producer to produce messages faster in Kafka.
4. Calculating average in a way to avoid overflow. We can easily overflow if we sum the total number of followers (any time in our logic) to calculate average. I had to come with an algorithm to not sum followers at any point of time.
5. All messages were being produced in the same partition. Solved using key partitioner for kafka topic.