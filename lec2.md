# lec2 JMS&Kafka

## 同步通信与异步通信



### 同步：一直要等到结果出来/ P3

- 紧耦合/类比函数调用 API都要一致

- 不方便缓存下来批处理

- 接口太多了。

  

### 异步通信模型&Kafka /P4

消息中间件: Kafka Cluster

相当于是上层和下层之间的路由机制

![image-20250919100544418](lec2/image-20250919100544418.png)

& 可以分发给不同的下层System灵活处理

- Topic：主题，不同的信箱/分组？
- 下层的Consumer可以订阅Topic，订阅以后会收到相应的消息
- Consumer ready之前，消息会被暂存（同步会丢消息/timeout）

这时候的Producer和Consumer是对等的，不存在严格的服务器/客户端之分



## Messaging/5

- 消息中间件是对等的
- client可以收发/ Producer&Consumer
- 松耦合，非一对一

缺点：接收到结果比较慢 / 同步可以立刻拿到返回值



## JMS

### 特征

- Async
- Reliable: 发信息有且仅有一次，防止

### 什么时候使用？

- 用户需求波动较大。

### JMS、8

> TODO

## Message/9

Format: header + properties(opt) + body(optional)

中间是数据格式，重构相对不容易变化（相对API）



### header

![image-20250919102359403](lec2/image-20250919102359403.png)

- S: send方法自动处理
- C: 客户端自己设
- P: 由Kafka帮忙填写

> TODO 补充S/C/P 10：24

- DeliveryMode: 是否重发？是否需要保证时间顺序？etc。（例如炒股必须保证时间顺序，收不到就算了）

- ReplyTo: 如何事后回发消息？（收到的异步消息回答）

- > TODO CorrelationID 10:26

- Redelivered: bool 是否已经尝试过重发

- JMSType: 除了文本之外，还可以放stream/map对象……

### Properties

![image-20250919102859972](lec2/image-20250919102859972.png)

可填可不填，上面是固定的键值对，可以自行延展

注意KV的V只能放基础类型 否则比较难存

### Body/12

![image-20250919103142914](lec2/image-20250919103142914.png)

## JMS API Architecture /13

先创建到中间件的连接，再在中间件上操作

编程时类似连接数据库。

### 两种发送方式

1. P2P，点对点

![image-20250919103547827](lec2/image-20250919103547827.png)

一个消息只能被特定的消费者消费掉

但是共用Queue。



2. 群发

所有人（只要Subscribe了）都能得到它的副本

（这里就不是Queue，而是Topic）

![image-20250919103736662](lec2/image-20250919103736662.png)

### 编程模型/16

![image-20250919104012534](lec2/image-20250919104012534.png)

### 代码 P17-21

(比较底层的实现)

同步实现：

![image-20250919104305536](lec2/image-20250919104305536.png)

异步实现

监听+设置onMessage函数

![image-20250919104347235](lec2/image-20250919104347235.png)



配置属性/23-24



持久化订阅/26

> TODO ~10：42

- browser /27
- 异常处理 /28

> 考前再细看，似乎不重要

（讲代码）



## Kafka（开新PPT了）

Kafka本身只实现消息的存储转发，不处理任何业务逻辑

通过日志维护/P6

通过Offset维护不同consumer处理消息的位置/P7



### Topics&Partitions

P8

> TODO

P9

Kafka topics可以做分区，分成不同的Partition可以交给不同的线程运行，以并行处理

P10 event

> TODO

Cluster/备份 P11、12

注意备份和原来的不会存在一台机器上，否则就起不到备份效果了

Consumer groups/P13

当Consumer读对应的partition收不到的时候，说明它炸了

类似的，可以监测Consumer和partition双方任何一方炸了



### Kafka-Quickstart/ P16

创建topic必须使用命令行手动实现，不能用



（讲代码）