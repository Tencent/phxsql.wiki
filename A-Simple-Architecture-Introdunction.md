The github link:
https://github.com/tencent-wechat/phxsql

# Abstract

------------


**PhxSQL is a High-availability and Strong-consistency MySQL cluster. PhxSQL is distinguished for its unique support of linearizable consistency, highly availability, both of which are as strong as that of Zookeeper, and serializable isolation level of transaction.**

**PhxSQL  consists of a master node and some slave nodes. With a quorum of nodes working, PhxSQL can provide an uninterrupted service.**

**PhxSQL is built on Percona 5.6, a branch of MySQL, therefore PhxSQL provides almost complete compliance with MySQL. MySQL can be easily replaced by PhxSQL without change of client codes.**

>We use MySQL and Percona interchangeably for they are similar.

Most of MySQL cluster solutions risk data loss and therefore data inconsistency for loss-less replication between a master and slaves. Following are two simple cases:
- While the latest binlog fail to replica, the other nodes, expired master and some updated slaves which have received this binlog, have to be rollbacked the binlog, but the rollback process in slave doesn’t work now.
- Some clients continue to read data from the expired master after master failover.
 
> We have issued some articles about the defect on mysql replication(written by Chinese) [PhxSQL系列：MySQL数据不一致的背后](TODO: a new link from mp.weixin.qq.com "PhxSQL系列：MySQL数据不一致的背后")。
 
The purpose of designing PhxSQL is to solve this defect on MySQL replication(semi-sync included). which makes it possible for MySQL to really provide a strong consistent and high available data-service.

# The Architecture of PhxSQL

![Figure 1](https://mmbiz.qlogo.cn/mmbiz_png/UqFrHRLeCAmtcPlOX5oPmoR3BGn3gmFOY6gLia1gCiajENqYQR1gpWiaC0ibjeJNWJK8HRdaLdib5Y4ShFkEuDpGWlw/0?wx_fmt=png)

To solve the two core defects in MySQL cluster (Data remains consistent after binlog replication and master failover), two modules(phxbinlogsvr, phxsqlproxy) and one MySQL plugin(phxsync_master) were added:
- phxbinlogsvr is responsible for MySQL binlog replication, MySQL health monitoring and master election
- phxsqlproxy is responsible for transfering requests to master if it is a slave
- phxsync_master is responsible for sending binlog to phxbinlogsvr from MySQL master
 
A host including phxsqlproxy, MySQL, phxbinlogsvr and phxsync_master plugin is called a PhxSQL Node. As figure 1 described.

# PhxSQL Replication Process

------------

![](http://mmbiz.qpic.cn/mmbiz_jpg/UqFrHRLeCAmtcPlOX5oPmoR3BGn3gmFO4Fe4awsMibgLXxeHxyGPuwunPIoibXfDd0oKnvSDVpQsia4JX1ygVhy4Q/640?wx_fmt=jpeg)

![](http://mmbiz.qpic.cn/mmbiz_jpg/UqFrHRLeCAmtcPlOX5oPmoR3BGn3gmFO85O1bEftdTuoTnRS9nFX6lAWNIicdtSibgYcKVA25iaNpnnTBKrbwqmVw/640?wx_fmt=jpeg)

In PhxSQL, MySQL master will not send binlog to slave directly any more. The phxsync_master plugin will send the binlog to the local phxbinlogsvr, which will broadcast binlog to other PhxSQL Nodes via Paxos protocol instead of Semi-sync protocol.

PhxSQL slave receives binlog from the local phxbinlogsvr in the same host instead of MySQL master.

> HINT: Paxos library is also implemented by PhxSQL team named PhxPaxos, it is at https://github.com/tencent-wechat/phxpaxos.

![](http://mmbiz.qpic.cn/mmbiz_jpg/UqFrHRLeCAmtcPlOX5oPmoR3BGn3gmFOUSuuFzsdPqjf8w8ics0wxgMjJjWbXY7ibrvloqUOXTKbIwzgV1gw6q8A/640?wx_fmt=jpeg)

![](http://mmbiz.qpic.cn/mmbiz_jpg/UqFrHRLeCAmtcPlOX5oPmoR3BGn3gmFOibucI8HOlfPBeaI0jBlhmu6YYic2SGElxO7icjuTtd0vha8SibqfXjeu1g/640?wx_fmt=jpeg)

The cluster which is composed of multiple phxbinlogsvr can be regarded as a reliable log storage because it use Paxos protocol to replicate binlog among the multipile phxbinlogsvr. PhxSQL uses a reliable log storage to save MySQL's binlog, and the binlog will be global consistency. Every pending binlog(the last binlog written by MySQL before crash) can be queried from phxbinlogsvr to make sure whether it has been saved or not. 

The process of the master and slave:
- Master: When the MySQL master recovers from crash, the pending binlog is queried from phxbinlogsvr to decide whether to discard (truncate the binlog file) or to commit (apply to innodb). Like figure 4 shows.
- Slave: The binlog which slaves have received is accepted by Paxos protocol, it is global consistency. All slaves have same binlog, there are not pending binlog on slaves.

The pending binlog problem can been solved by the reliable log storage which is composed of multiple phxbinlogsvr.
 
# PhxSQL Master Management

------------

![](http://mmbiz.qpic.cn/mmbiz_jpg/UqFrHRLeCAmtcPlOX5oPmoR3BGn3gmFOrgdky3hHPIsBsOFCp2vmfgs6GB9v9J0QD1BcpkadhbicuIZ4RbgceOQ/640?wx_fmt=jpeg)

As a normal MySQL failover architecture:
- Host A was crash before the transaction 3 had been replicated to Host B
- Host B had been elected as a new master
- Host A was recovery
- The transaction 4 had been executed on Host B, and had been replicated to Host A
- The transaction 3 is missing

This defect dues to the incompleteness of the failover operations. Even by adding an extra service like ZooKeeper, it still doesn't work. It is not an atomic operation between master query and the operations which depends on the query results. 
> For example, Host A execute the following two operations:
    1. Host A got the master lock
    2. Execute a transaction and replicate binlog to slave
> The Host A had been hung up for a long time before step 2, and during these time the Host B got the master lock, the problem is still existing.

This problem can been solved by using the Paxos for binlog replication and master election. With Paxos, there is a total ordering for the binlog event and the master election event. For a complete discussion of this problem is very complex, we do not make more discussion in this article.

As is known, Paxos Protocol has a very low performance without leader or master exists. That's why we have a master in PhxSQL.

Features of PhxSQL Master :
1.	Master is elected by using PhxPaxos which is implemented in phxbinlogsvr to avoid a single point disaster.
2.	Master has a lease and renew at a regular time. A new master election will be processed after the lease expired.
3.	There is less than 1 master or none globally.
4.	Any binlogs sent from expired master will be rejected.
 
 
# PhxSQL Master Switching Procedure

------------

As mentioned above, PhxSQL has been solved the two critical problems that other HA clusters hasn't: keeping data consistency while failover and switching master safely. 
Following discussing the details of master Switch Procedure.
 

1.	Phxbinlogsvr on Slave Nodes checks master lease regularly. Once master lease expired, go to step 2; 
2.	Phxbinlogsvr checks if all relay-log has been executed. If yes, go to step 3, else go to step1; 
3.	Phxbinlogsvr begins a vote for being a master via Paxos. It will be promoted to be a master and switch the "read-only" variable to "off" in MySQL if this vote was accepted. Go to step 1 if the operations abort.
4.  Old master executes recovery as a slave: truncate binlog if necessary and start to receive binlog from the local phxbinlogsvr, meanwhile switching the "read-only" variable to "on".
 
 
# Master Query Trasfering

------------

Although Phxbinlogsvr has been solved the defects of master switching, an expired master will reject the writing, there are still some new problems.

1. MySQL clients keep writing data to an expired master, which forcing the clients work fail
2. Some MySQL clients read data from a expired master that may cause a phantom read.


 These two problems can not be avoid because MySQL clients are not able to gain the updated information about the master. A proxy has been added to address these problems in PhxSQL, that is called phxsqlproxy.


As figure 8 shows, any query to a slave Node will be transfered to the current Master Node by the phxsqlproxy. 
Consequently Phxsqlproxy ensure that the clients can be always executed queries on the current Master Node since there aren't more than 1 Master globally.


# PhxSQL Performance Testing

------------

We used sysbench as a test tool to compare a performance difference between PhxSQL and MySQL semi-sync. Following is the result:
- Read: PhxSQL is slightly lower than MySQL semi-sync since there phxsqlproxy spends some CPU.
- Write: PhxSQL is better (15%~) than MySQL semi-sync since the implementing is more effectively.

|              | Read    |              | Write   |           |
|--------------|-----------|--------------|-----------|-----------|
| Client Threads | QPS       | Avg Response Time         | QPS       | Avg Response Time      |
| 200          | Decrease ~3%  | Increase ~2% |Increase ~25% | Decrease ~20% |
| 500          | Decrease ~13% | Increase ~10%    | Increase ~16% | Decrease ~10% |


#### Testing Enviroment and Detail
* Host Information 
  * CPU : Intel(R) Xeon(R) CPU E5-2420 0 @ 1.90GHz * 24  
  * Memory : 32G  
  * Disk : SSD Raid10  
  * Ping
    * Master -> Slave : 3 ~ 4ms
    * Client -> Master : 4ms

* Tools And Arguments 
  * sysbench  
  * --oltp-tables-count=10  
  * --oltp-table-size=1000000  
  * --num-threads=500  
  * --max-requests=100000  
  * --report-interval=1 
  * --max-time=200
* Test Content
  * Apply different test sets between PhxSQL and MySQL semi-sync with different client threads. 
      * insert.lua (100% write queries)
      * select.lua (0% write queries)
      * OLTP.lua (20% write queris)

* Result

Client Threads：200


|      Test Clusters     |                          |             |     Test Sets    |           |                     |                      |
|-----------------------------------------------|------------------------------------------|---------------|----------------------|--------------|---------------------|-------------------------------------------|
|            | insert.lua      |             | select.lua     |           | OLTP.lua     |               |
|             | QPS                | Response Time        | QPS              | Response Time      | QPS             | Response Time          |
|           PhxSQL         | 5076               | 39.34/56.93 | 46334            | 4.21/5.12 | 25657           | 140.16/186.39 |
 |      MySQL semi-sync      | 4055               | 49.27/66.64 | 47528            | 4.10/5.00 | 20391           | 176.39/226.76 |

Client Threads：500

|     Test Clusters    |                          |             |     Test Sets    |           |                     |                      |
|----------------------|------------------------------------------|---------------|----------------------|--------------|---------------------|-------------------------------------------|
|             | insert.lua      |             | select.lua     |           | OLTP.lua     |               |
|             | QPS                | Response Time        | QPS              | Response Time      | QPS             | Response Time         |
| PhxSQL      | 8260               | 60.41/83.14 | 105928           | 4.58/5.81 | 46543           | 192.93/242.85 |
| MySQL semi-sync | 7072               | 70.60/91.72 | 121535           | 4.17/5.08 | 33229           | 270.38/345.84 |
** NOTE：The 2 values of Costs represent average costs and 95% percentile costs. The unit is MS.**


# Summary

------------

PhxSQL has been solved the defects about MySQL replication and Master switching so that data remains consistent while master failover. 
Plus PhxSQL has a better writing performance than MySQL semi-sync replication although the reading queries perform slightly lower.
