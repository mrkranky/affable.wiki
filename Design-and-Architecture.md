## Architecture

![](https://preview.ibb.co/dCksvU/Screen_Shot_2018_09_11_at_5_53_19_AM.png)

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