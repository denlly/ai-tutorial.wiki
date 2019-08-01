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
