# MQTT 

## 资源

硬件工程师的社区
> https://www.hackster.io/projects/tags/mqtt

小米的MQTT

> https://github.com/cflurin/xiaomi-mqtt

nifi 就是一个物流网接收的代理

## nifi 的玩法

nifi + 
nifi + kafka

## nifi 步骤

 1. 启动 hadoop

> start-all.sh

 2. 启动 nifi

> cd /opt/hadoop/git/nifi/nifi_1.8.0
> bin>nifi.sh start

 3. 登录云代理

> localhost:32/nifi/

 4. 创建 MQTT 接收者
 
> add Processor > ComsumeMQTT
增加配置参数
- roker URI tcp://broker.mqttdashboard.com:1883
- Client ID: 
- setting 标签中勾选 message
- topic filter 定义一个topic name

 5. 创建 PutFile

- 设置 Directory

 6. 创建 PutHDFS

- 设置 hadoop configuration Resources 为hadoop 的core-site.xml 和 hdfs-site.xml "/opt/hadoop/etc/hadoop/core-site.xml,/opt/hadoop/etc/hadoop/hdfs-site.xml"
- 设置 directory
- confict Resolution Strategy 

7. 访问 hivemq 发送message

8. 检查 fs 和 hdfs

## 加入 kafka

9. 增加 PublishKafka 类型的 Processor 
> kafka Brokers : localhost:9092
> Topic Name: Denlly_demo_topic    //这个标题是HiveMQ 上设置的内容
> label Settings: 勾选 Failure & success

10. 启动kafka 的服务
另打开一个putty ，使用 kafka 用户登录，检查状态
> services kafka status

11. 查看kafka 文件夹下 conf 
确定启动端口是9092

12. 回到nifi ,链接 ConsumeMQTT 到 publishkafka

13. 另开一个Putty 打开一个kafka 的消费者
> ~/kafka/bin/kafka-console-consumer.sh --bootstrap-server localhost:9092 --topic Denlly_demo_topic --from-beginning
14. 回到 hiveMQ 界面，发送消息，关注Kafka的消费者

15. 恭喜你自己吧！

## 心得
这些心得