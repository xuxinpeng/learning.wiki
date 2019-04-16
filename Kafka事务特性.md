## 一.Kafka事务特性分析
###  基本概念
#### 1.事务协调者：
       类似于消费组负载均衡的协调者，每一个实现事务的生产端都被分配到一个事务协调者
#### 2.事务Log：
       类似于消费管理Offset的Topic，事务Topic本身也是持久化的，日志信息记录事务状态信息，
       由事务协调者写入
#### 3.控制消息：
       这些消息是在客户端产生的并写入到主题的特殊消息，但对于使用者来说不可见，它们是用来
       让broker告知消费者之前拉取的消息是否被原子提交
#### 4.Producer ID:
       每个新的Producer在初始化的时候回被分配一个唯一的PID，这个PID对用户是不可见的，主
       要是为提供幂等性时引入的
#### 5.Sequence Number：
       对于每一个PID，该Proceduer发送数据的每个<Topic,Partition>都对应一个从0开始单调
       递增的Sequence Number。
#### 6.TranscationId:
       不同生产实例使用同一个TransactionId表示同一个事务，可以跨Session的数据幂等发送，当
       具有相同的TransactionID的新的Producer实例被 创建且工作时，旧的且拥有相同TransactionID
       的Producer将不再工作，避免事务僵死
#### 7.epoch:
       每个生产者增加一个epoch，用于表示同一个事务ID在一次事务中的epoch，每次初始化事务时会递增
       从而让服务端可以知道生产者请求是否是旧的请求
#### 8.幂等性：
       保证发送单个分区的消息只发送一次，不会出现重复消息，增加一个幂等性的开关enable.idempotence，
       可以与事务独立使用，即只可以开启幂等但不开启事务
## 二.事务流程
      1.查找事务协调者
        生产者会首先发起一个查找事务协调者的请求，协调者会负责分配一个PID给生产者。类似于消费组的协调者
      2.获取Produece ID 
        在知道事务协调者后，生产者需要往协调者发送初始化PID请求。这个请求分两种情况
        1）不带transactionID  这种情况下直接生成一个新的Produce ID即可，返回给客户端
        2) 带transactionID 这种情况下 kafka根据transactionID获取对应的PID，这个对应关系是保存在事务
           日志中的，这样可以确保相同的transactionID返回相同的PID，用于回复或者终止之前未完成的事务
      3.启动事务
        生产者通过调用beginTransaction接口启动事务，此时只是内部的状态记录为事务开始，但是事务协调者认
        为事务开始只有当生产者开始发送第一条消息才开始
      4.消费和生产过程配合
        这一步是消费和生成互相配合完成事务的过程，其中涉及多个请求
        1)增加分区到事务请求:当生产者有 新分区要写入数据时，则会发送AddPartitionToTxnRequest到事务协调者。
          协调者会处理请求，主要做的事情是更新事务元数据信息，并把信息写入到事务日志中
        2)生产请求:生产者通过调用send接口发送数据到分区，这些请求新增pid，epoch和sequence number字段
        3)增加提交offset到事务：生产者通过新增的snedOffsets ToTransaction接口，会发送某个分区的Offset信息
         到事务协调者。协调者会把分 区信息增加到事务中
        4)事务提交offset请求:当生产者调用事务提交offset接口后，会发送一个TxnOffsetCommitRequest请求到消费组协调者，
        消费组协调者会把offset存储在__consumer-offsets Topic中。协调者会根据请求的PID和epoch验证生产者是否允许
        发起这个请求。 消费  offset只有当事务提交后才对外可见
      5.提交或回滚事务
        用户通过调用commitTransaction或abortTranssaction方法提交或回滚事务
              
