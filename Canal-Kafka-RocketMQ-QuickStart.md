## 基本说明
canal 1.1.1版本之后, 默认支持将canal server接收到的binlog数据直接投递到MQ, 目前默认支持的MQ系统有:
* kafka: [https://github.com/apache/kafka](https://github.com/apache/kafka)
* RocketMQ : [https://github.com/apache/rocketmq](https://github.com/apache/rocketmq)

##  环境版本
* 操作系统：CentOS release 6.6 (Final)
* java版本: jdk1.8
* canal 版本: 请下载最新的安装包，本文以当前v1.1.1 的canal.deployer-1.1.1.tar.gz为例
* MySQL版本 ：5.7.18
* 注意 ： 关闭所有机器的防火墙，同时注意启动可以相互telnet ip 端口 

##  一、 安装zookeeper
参考：[Zookeeper QuickStart](https://github.com/alibaba/canal/wiki/Zookeeper-QuickStart)

## 二、安装MQ

* Kafka安装参考：[Kafka QuickStart](https://github.com/alibaba/canal/wiki/Kafka-QuickStart)
* RocketMQ安装参考：[RocketMQ QuickStart](https://rocketmq.apache.org/docs/quick-start)

## 三、 安装canal.server

### 3.1 下载压缩包

到官网地址([release](https://github.com/alibaba/canal/releases))下载最新压缩包,请下载 canal.deployer-`latest`.tar.gz

### 3.2 将canal.deployer 复制到固定目录并解压

```
mkdir -p /usr/local/canal
cp   canal.deployer-1.1.1.tar.gz   /usr/local/canal
tar -zxvf canal.deployer-1.1.1.tar.gz 
```

### 3.3 配置修改参数

#### a. 修改instance 配置文件 `vi conf/example/instance.properties`

```
#  按需修改成自己的数据库信息
#################################################
...
canal.instance.master.address=192.168.1.20:3306
# username/password,数据库的用户名和密码
...
canal.instance.dbUsername = canal
canal.instance.dbPassword = canal
...
# mq config
canal.mq.topic=example
# 针对库名或者表名发送动态topic, 表达式如果只有库名则匹配库名的数据都会发送到对应名称topic
# 如果是库名.表名则匹配的数据会发送到以库名.表名为名称的topic
#canal.mq.dynamicTopic=mytest,.*,mytest.user,mytest\\..*,.*\\..*
canal.mq.partition=0
# hash partition config
#canal.mq.partitionsNum=3
#库名.表名: 唯一主键，多个表之间用逗号分隔
#canal.mq.partitionHash=mytest.person:id,mytest.role:id
#################################################

```
对应ip 地址的MySQL 数据库需进行相关初始化与设置, 可参考 [Canal QuickStart](https://github.com/alibaba/canal/wiki/QuickStart)

#### b. 修改canal 配置文件`vi /usr/local/canal/conf/canal.properties ` 
```
# ...
# 可选项: tcp(默认), kafka, RocketMQ
canal.serverMode = kafka
# ...
# kafka/rocketmq 集群配置: 192.168.1.117:9092,192.168.1.118:9092,192.168.1.119:9092 
canal.mq.servers = 127.0.0.1:6667
canal.mq.retries = 0
canal.mq.batchSize = 16384
canal.mq.maxRequestSize = 1048576
canal.mq.lingerMs = 1
canal.mq.bufferMemory = 33554432
# Canal的batch size, 默认50K, 由于kafka最大消息体限制请勿超过1M(900K以下)
canal.mq.canalBatchSize = 50
# Canal get数据的超时时间, 单位: 毫秒, 空为不限超时
canal.mq.canalGetTimeout = 100
# 是否为flat json格式对象
canal.mq.flatMessage = true
canal.mq.compressionType = none
canal.mq.acks = all
```

## mq相关参数说明

| 参数名 | 参数说明 | 默认值 |
|-------|-----------|-------|
| canal.mq.servers | kafka为bootstrap.servers <br> rocketMQ中为nameserver列表  | 127.0.0.1:6667 |
| canal.mq.retries | 发送失败重试次数 | 0 |
| canal.mq.batchSize | kafka为`ProducerConfig.BATCH_SIZE_CONFIG` <br> rocketMQ无意义 | 16384 |
| canal.mq.maxRequestSize | kafka为`ProducerConfig.MAX_REQUEST_SIZE_CONFIG` <br> rocketMQ无意义 | 1048576 |
| canal.mq.lingerMs | kafka为`ProducerConfig.LINGER_MS_CONFIG` <br> rocketMQ无意义 | 1 |
| canal.mq.bufferMemory | kafka为`ProducerConfig.BUFFER_MEMORY_CONFIG` <br> rocketMQ无意义 | 33554432 |
| canal.mq.producerGroup | kafka无意义 <br> rocketMQ为ProducerGroup名 | Canal-Producer | 
| canal.mq.canalBatchSize | 获取canal数据的批次大小 | 50 |
| canal.mq.canalGetTimeout | 获取canal数据的超时时间 | 100 |
| canal.mq.flatMessage | 是否为json格式 <br> 如果设置为false,对应MQ收到的消息为protobuf格式<br>需要通过CanalMessageDeserializer进行解码 | true | 
| --- | --- | --- |
| canal.mq.topic | mq里的topic名 | 无 | 
| canal.mq.dynamicTopic | mq里的动态topic规则, 1.1.3版本支持 | 无 | 
| canal.mq.partition | 单队列模式的分区下标， | 1 | 
| canal.mq.partitionsNum | 散列模式的分区数 | 无 |
| canal.mq.partitionHash | 散列规则定义 <br> 库名.表名 : 唯一主键，比如mytest.person: id <br> 1.1.3版本支持新语法，见下文 | 无 | 

### canal.mq.dynamicTopic 表达式说明

canal 1.1.3版本之后, 支持配置格式：schema.table，多个配置之间使用逗号分隔
* 例子1：test\\\\.test 指定匹配的单表，发送到以 test\\\\.test为名字的topic上
* 例子2：.\\\\..\* 匹配所有表，每个表都会发送到各自表名的topic上
* 例子3：test 指定匹配对应的库，一个库的所有表都会发送到库名的topic上
* 例子4：test\\\\.* 指定匹配的表达式，针对匹配的表会发送到各自表名的topic上
* 例子5：test,test1\\\\.test1，指定多个表达式，会将test库的表都发送到test的topic上，test1\\\\.test1的表发送到对应的test1\\\\.test1 topic上，其余的表发送到默认的canal.mq.topic值

大家可以结合自己的业务需求，设置匹配规则，建议MQ开启自动创建topic的能力

### canal.mq.partitionHash 表达式说明

canal 1.1.3版本之后, 支持配置格式：schema.table:pk1^pk2，多个配置之间使用逗号分隔
* 例子1：test\\\\.test:pk1^pk2 指定匹配的单表，对应的hash字段为pk1 + pk2
* 例子2：.\\\\..\*:id 正则匹配，指定所有正则匹配的表对应的hash字段为id
* 例子3：.\\\\..\*:$pk$ 正则匹配，指定所有正则匹配的表对应的hash字段为表主键(自动查找)
* 例子4:  匹配规则啥都不写，则默认发到0这个partition上
* 例子5：.\\\\..\* ，不指定pk信息的正则匹配，将所有正则匹配的表,对应的hash字段为表名
   *   按表hash: 一张表的所有数据可以发到同一个分区，不同表之间会做散列 (会有热点表分区过大问题)
* 例子6:  test\\\\.test:id,.\\\\..\* ,  针对test的表按照id散列,其余的表按照table散列

大家可以结合自己的业务需求，设置匹配规则，多条匹配规则之间是按照顺序进行匹配(命中一条规则就返回)

其他详细参数可参考[Canal AdminGuide](https://github.com/alibaba/canal/wiki/AdminGuide)

### 3.4 启动
```
cd /usr/local/canal/
sh bin/startup.sh
```
### 3.5 查看日志
a.查看 logs/canal/canal.log 
```
vi logs/canal/canal.log
```
b. 查看instance的日志：
```
vi logs/example/example.log
```
### 3.6 关闭
```
cd /usr/local/canal/
sh bin/stop.sh
```
### 3.7 MQ数据消费

canal.client下有对应的MQ数据消费的样例工程,包含数据编解码的功能
* kafka模式: [com.alibaba.otter.canal.client.running.kafka.CanalKafkaClientExample](https://github.com/alibaba/canal/blob/master/client/src/test/java/com/alibaba/otter/canal/client/running/kafka/CanalKafkaClientExample.java)
* rocketMQ模式: [com.alibaba.otter.canal.client.running.rocketmq.CanalRocketMQClientExample](https://github.com/alibaba/canal/blob/master/client/src/test/java/com/alibaba/otter/canal/client/running/rocketmq/CanalRocketMQClientExample.java)