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

> cd nifi-1.8.0 
> vi conf/nifi.properties
> nifi.web.http.host=10.0.0.31
> nifi.web.http.port=8080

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
在后台运行 
bin/nifi.sh start 
检查状态 
bin/nifi.sh status 
终止NiFi 
bin/nifi.sh stop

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
http://www.hivemq.com/demos/wesocket-client/

定义一个主题

# Nifi 实战

## 实战说明

通过 hivemq 创建一个 topic，发送这个topic 的message, 启动nifi 接受消息并且进行 distribute 到 linux os filesystem 和 HDFS。

 