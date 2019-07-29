![image](https://user-images.githubusercontent.com/16236428/61721004-61ddb780-ad9a-11e9-9c9a-915082229bed.png)

# Nifi

## 概念

与其他流媒体解决方案相比，Apache NiFi是一个相对较新的项目，于2015年7 月逐渐成为Apache顶级项目。它基于企业集成模式（EIP），其中数据流经多 个阶段并在到达之前进行转换 目的地。

Apache NiFi具有高度直观的图形界面，可以轻松设计数据流和转换。 业务分 析师和决策者可以使用该工具来定义数据流。 它支持各种输入源，包括静态 和流式数据集。 从文件系统，社交媒体流，Kafka，FTP，HTTP，JMS等来源 获取的数据可以流向各种目的地，包括ElasticSearch，Amazon S3，AWS Lambda，Splunk，Solr，SQL和NoSQL数据库。 可以将转换引入数据流的路 径中。

Apache NiFi解决的一个创建热路径和冷路径分析。 由物联网设备和传感器 生成的数据集包含需要实时分析的某些数据点，同时存储数据的子集以进 行批处理。

此类数据集通常通过Apache Kafka，Amazon Kinesis和Azure Event Hub等高 速引擎进行流式传输。 Apache NiFi可用于为负责近实时处理（热路径）和 批处理（冷路径）的相同数据集定义两个单独的路径。

示例用例：用于定义物联网传感器数据流的交互式规则引擎。

关于谈论NiFi，读者应该熟悉一些关键术语。 我们将在此高度解释这些特定NiFi的术语。

FlowFile：每条“用户数据”（即，用户带入NiFi进行处理和分发的数据）被 称为FlowFile。 FlowFile由两部分组成：属性和内容。 内容是用户数据本身。 属性是与用户数据关联的键值(key value pair)对。

处理器：处理器是NiFi组件，负责创建，发送，接收，转换，路由，拆分，合 并和处理FlowFiles。 它是NiFi用户可用于构建其数据流的最重要的构建块。

## 安装

下载NiFi

> http://nifi.apache.org/download.html

安装NiFi

> tar -xvzf ./nifi-1.8.0-bin.tar.gz

设置NiFi 

```
$ cd nifi-1.8.0 
$ vi conf/nifi.properties
$
$ nifi.web.http.host=10.0.2.15
$ nifi.web.http.port=8080
```

启动NiFi

bin/nifi.sh run
Java home: /usr/java/default
NiFi home: /opt/hadoop/git/nifi/nifi-1.8.0

Bootstrap Config File: /opt/hadoop/git/nifi/nifi-1.8.0/conf/bootstrap.conf
2018-11-29 15:25:43,639 INFO [main] org.apache.nifi.bootstrap.Command Starting Apache NiFi... 
2018-11-29 15:25:43,640 INFO [main] org.apache.nifi.bootstrap.Command Working Directory: /opt/hadoop/git/nifi/nifi-1.8.0 2018-11-29 15:25:43,640 INFO [main] org.apache.nifi.bootstrap.Command Command: /usr/java/default/bin/java -classpath /fig.log.dir=/opt/hadoop/git/nifi/nifi-1.8.0/logs org.apache.nifi.NiFi 
2018-11-29 15:25:43,651 INFO [main] org.apache.nifi.bootstrap.Command Launched Apache NiFi with Process ID 19847

在前台运行 
bin/nifi.sh run 

![image](https://user-images.githubusercontent.com/16236428/61996200-4b9a6900-b0c4-11e9-9cae-bb7056c69dea.png)

注意，在

在后台运行 

> bin/nifi.sh start 

检查状态 

> bin/nifi.sh status 

终止NiFi 

> bin/nifi.sh stop

启动后通过浏览器链接
http://<nifi server ip address>:8080/nifi/
http://localhost:32/nifi

![image](https://user-images.githubusercontent.com/16236428/61727726-6a3bef80-ada6-11e9-979f-5d469f185529.png)

# MQTT

![image](https://user-images.githubusercontent.com/16236428/61728516-f569b500-ada7-11e9-8653-700d2565fda1.png)

适用场景
1. 低耗电，数据小
2. 

# HiveMQ

消息发送机

http://www.hivemq.com/demos/websocket-client/

clientID : clientId-E7T2L8tK0k
定义一个主题

# Nifi 实战

## 实战说明

通过 hivemq 创建一个 topic，发送这个topic 的message, 启动nifi 接受消息并且进行 distribute 到 linux os filesystem 和 HDFS。

### 启动 nifi
```
$ cd /opt/hadoop/git/nifi/nifi-1.8.0
$ bin/nifi.sh start 
or
$ bin/nifi.sh run
```
### 启动 hadoop

```
$ start-all.sh
```

### 配置hivemq 

http://www.hivemq.com/demos/websocket-client/

clientID : clientId-E7T2L8tK0k

![image](https://user-images.githubusercontent.com/16236428/61996785-0a598780-b0cb-11e9-932b-2f7904f514fe.png)


![image](https://user-images.githubusercontent.com/16236428/61996802-4391f780-b0cb-11e9-9b4a-b91c284cefce.png)

### 配置 nifi
经过第一步，我们已经启动了 nifi ，需要通过配置，点击 “processor”
 
![image](https://user-images.githubusercontent.com/16236428/61996832-c1560300-b0cb-11e9-8d55-ff1bd01d9752.png)

![image](https://user-images.githubusercontent.com/16236428/61996873-2c9fd500-b0cc-11e9-9d12-afc0c09d5ed6.png)

设置 Max Queue Size 为 5

这样就可以，启动这个 mqtt 消费者，接下来测试这个接收者是否能够收到消息

![GIF](https://user-images.githubusercontent.com/16236428/61997038-1266f680-b0ce-11e9-8542-05efdb39dad1.gif)

接下来我们需要让这些消息写入到 linux 物理文件系统中 配置一个 fileout 的 processor

![image](https://user-images.githubusercontent.com/16236428/61997171-565afb00-b0d0-11e9-9863-ea59f823e6e8.png)

![image](https://user-images.githubusercontent.com/16236428/61997181-6a066180-b0d0-11e9-84b9-721641d8bc0e.png)

接下来测试一下是否通过hivemq sended message ，将消息写入文件系统

![GIF](https://user-images.githubusercontent.com/16236428/61997351-00d41d80-b0d3-11e9-80ca-761ec9ce5fb8.gif)

![image](https://user-images.githubusercontent.com/16236428/61997365-40026e80-b0d3-11e9-8a05-23678157c2a0.png)



