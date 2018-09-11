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

###### 1. CouchDB

## Challenges
Challenges -

1. Choosing database
2. ranking in redis
3. efficiently producing messages in kafka
4. calculate average in fastest way possible and way to avoid overflow
5. Influencer-analytics - all messages were being produced in the same partition.

Some very edge cases not covered -

1. consuming from multiple partition, can have race condition while updating ranks. Solution - Use key partitioner, so that a particular userid goes into one particular partition only.
2. when marking suspicious, there could be race condition between removing the suspicious user from rank vs consuming the record and again update the ranking.
Solution - Keep checking for every record, if he is suspicious and 


Handled cases - 

1. Suspicious user wont be marked suspicious again.
2. 