# Kafka 事务特性分析

### 1.幂等性(唯一业务ID)
     通过ProducerID和Sequence Number 实现
     Kafka 引入了Producer ID（即PID）和Sequence Number。每个新的 Producer 在初始化的时候会被分配
     一个唯一的 PID，该 PID 对用户完全透 明而不会暴露给用户。对于每个 PID，该 Producer 发送数据的
     每个<Topic, Partition>都对应一个从 0 开始单调递增的Sequence Number。
### 1.原子性(要么全部成功要么全部失败)
     引入Transaction ID 和 Transaction Coordinator
     Transactin ID与PID可能一一对应,区别在于Transaction ID由用户提供，而PID是内部的实现对用户透明
     Transaction ID：应用程序必须提供一个稳定的（重启后不变）唯一的 ID
     epoch:为了保证新的 Producer 启动后，旧的具有相同Transaction ID的 Producer 即失效,还需要一个单调
     递增的epoch
     Transaction ID 引入后可以保证
     1.跨 Session 的数据幂等发送。当具有相同Transaction ID的新的Producer 实例被创建且工作时，旧的且拥
      有相同Transaction ID的Producer 将不再工作
     2.跨 Session 的事务恢复。如果某个应用实例宕机，新的实例可以保证任何未完成的旧的事务要么 Commit 要么
       Abort，使得新实例从一个正常状态开始工作
     
     
