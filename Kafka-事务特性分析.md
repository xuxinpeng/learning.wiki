# Kafka 事务特性分析

### 1.幂等性(唯一业务ID)
     通过ProducerID和Sequence Number 实现
     Kafka 引入了Producer ID（即PID）和Sequence Number。每个新的 Producer 在初始化的时候会被分配一个唯一的 PID，
     该 PID 对用户完全透 明而不会暴露给用户。对于每个 PID，该 Producer 发送数据的每个<Topic, Partition>都对应一个
     从 0 开始单调递增的Sequence Number。
### 1.原子性(要么全部成功要么全部失败)
     引入Transaction ID 和 Transaction Coordinator
     Transactin ID与PID可能一一对应,区别在于Transaction ID由用户提供，而PID是内部的实现对用户透明
     Transaction ID：应用程序必须提供一个稳定的（重启后不变）唯一的 ID
     
     
