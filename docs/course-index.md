# 课程索引

索引依照仓库的字幕文件名和编号编排。复习时可先尝试回答右列的问题，再用对应字幕和录像找依据。[字幕基线提交](https://github.com/lihaokun-x/MIT-6824-Distributed-Systems-Spring-2020-/tree/9330ae470695f94ac766734116adc4b31deba5a8)

| 讲次 | 主题 | 字幕 | 复习问题 |
| --- | --- | --- | --- |
| 01 | 导论 | [Lecture 01 Introduction.srt](../Lecture%2001%20Introduction.srt) | 用一个例子说明节点为何需要通过网络协作。 |
| 02 | RPC 与线程 | [Lecture 02 RPC and Threads.srt](../Lecture%2002%20RPC%20and%20Threads.srt) | 当调用超时且服务端可能已执行请求时，重试会带来什么问题？ |
| 03 | Google File System | [Lecture 03 GFS.srt](../Lecture%2003%20GFS.srt) | 主节点和块服务器各维护什么状态？ |
| 04 | 主备复制 | [Lecture 04 Primary-Backup Replication.srt](../Lecture%2004%20Primary-Backup%20Replication.srt) | 主节点故障后，备节点如何判断哪些操作已执行？ |
| 05 | Go 线程与 Raft | [Lecture 05 Go Threads and Raft.srt](../Lecture%2005%20Go%20Threads%20and%20Raft.srt) | 共享状态的访问需要怎样的同步？ |
| 06 | Raft 容错（一） | [Lecture 06 Fault Tolerance Raft (1).srt](../Lecture%2006%20Fault%20Tolerance%20Raft%20%281%29.srt) | 任期和投票规则对选主分别有什么作用？ |
| 07 | Raft 容错（二） | [Lecture 07 Fault Tolerance Raft (2).srt](../Lecture%2007%20Fault%20Tolerance%20Raft%20%282%29.srt) | 尝试用三个节点的日志画出一轮冲突处理。 |
| 08 | ZooKeeper | [Lecture 08 Zookeeper.srt](../Lecture%2008%20Zookeeper.srt) | 会话结束怎样影响临时节点？ |
| 09 | CRAQ 复制 | [Lecture 09 More Replication CRAQ.srt](../Lecture%2009%20More%20Replication%20CRAQ.srt) | 该设计中的读取与写入分别经过哪些节点？ |
| 10 | Aurora 云数据库 | [Lecture 10 Cloud Replicated DB Aurora.srt](../Lecture%2010%20Cloud%20Replicated%20DB%20Aurora.srt) | 把存储复制交给独立层后，数据库节点负责什么？ |
| 11 | Frangipani 缓存一致性 | [Lecture 11 Cache Consistency Frangipani.srt](../Lecture%2011%20Cache%20Consistency%20Frangipani.srt) | 锁与缓存状态如何配合？ |
| 12 | 分布式事务 | [Lecture 12 Distributed Transactions.srt](../Lecture%2012%20Distributed%20Transactions.srt) | 参与者在提交协议的不同阶段故障时，会发生什么？ |
| 13 | Spanner | [Lecture 13 Spanner.srt](../Lecture%2013%20Spanner.srt) | 时钟不确定性如何影响事务对外可见的时间？ |
| 14 | 乐观并发控制 | [Lecture 14 Optimistic Concurrency Control.srt](../Lecture%2014%20Optimistic%20Concurrency%20Control.srt) | 画出读取、验证和写入三阶段，标出冲突检测点。 |
| 15 | Spark | [Lecture 15 Big Data Spark.srt](../Lecture%2015%20Big%20Data%20Spark.srt) | 丢失一个分区时，系统能从哪些已有信息恢复它？ |
| 16 | Facebook Memcached 使用 | [Lecture 16 Cache Consistency Memcached at Facebook.srt](../Lecture%2016%20Cache%20Consistency%20Memcached%20at%20Facebook.srt) | 缓存更新与数据库更新出现竞争时，会读到什么？ |
| 17 | COPS 因果一致性 | [Lecture 17 COPS Causal Consistency.srt](../Lecture%2017%20COPS%20Causal%20Consistency.srt) | 构造一个读取需要等待因果依赖的例子。 |
| 18 | 分叉一致性与证书透明度 | [Lecture 18 Fork Consistency Certificate Transparency.srt](../Lecture%2018%20Fork%20Consistency%20Certificate%20Transparency.srt) | 客户端比较日志视图时，可以发现哪些分叉？ |

## 从索引到笔记

选择一个复习问题，先写下自己的解释，再指出字幕中支持解释的时间段。如果视频画面给出了关键图示，可以单独注明它所对应的时间。用一句待复核的问题结束笔记。

- 第 01 讲配套 [MapReduce 工作节点失联练习](../examples/mapreduce-worker-failure.md)，从词频中间结果追踪失败后的重算。
- 第 06–07 讲配套 [Raft 日志冲突与提交练习](../examples/raft-log-repair.md)，演算拒绝、回退、冲突后缀和提交时点。
- 想围绕一个问题跨讲比较，可从 [分布式系统学习路线](study-path.md) 开始。
- [复制 Obsidian 笔记样例](../obsidian/starter-note.md)
- [返回仓库导览](../README.md)
