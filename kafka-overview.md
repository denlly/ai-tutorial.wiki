# Apache Kafka 初撩

## 概念
Kafka Streams只是一个建立在流行的数据提取平台Apache Kafka之上的库。 源代码作为Kafka项目的一部分提供。 它由Confluent提供，这是一家由 LinkedIn的Kafka项目的原始开发者创建的创业公司。

在最近的过去，Apache Kafka成为最受欢迎的实时大型message系统。 它已 迅速成为当代数据平台的核心基础架构构建块。 它被成千上万家公司广泛应 用于各行各业，包括Netflix，思科，PayPal和Twitter。

sample用例：需要嵌入式流处理功能的微服务和独立应用程序，而不依赖于复 杂的集群。

sample用例：针对使用Kafka进行输入的应用程序的优化流处理。

## Kafka 安装

### 安装介质要求

- 一个CentOS 7服务器和一个具有sudo权限的非root用户
- 服务器上至少有4GB的RAM，没有这么多RAM的安装可能导致Kafka服务失败，Java 虚拟机（JVM）在启动期间抛出“Out Of Memory”异常。
- OpenJDK 8安装在服务器上。 按照这些说明安装特定版本的OpenJDK。
- Kafka是用Java编写的，所以它需要一个JVM；但是，它的启动shell脚本有一个版本检测错误，导致它无法启动8以上的JVM版本。

### 步骤

1. 为Kafka创建用户
由于Kafka可以通过网络处理请求，因此应该为其创建专用用户。

```
sudo useradd kafka -m
// -m标志确保将为用户创建主目录。 该主目录/ home / kafka将作为我们的工作区 目录，用于执行以下部分中的命令。
sudo passwd kafka 
// 使用adduser命令将kafka用户添加到wheel组，以便它具有安装Kafka依赖项所需的权限：
sudo usermod -aG wheel kafka 
// kafka用户现已准备就绪。 
// 使用su登录此帐户： 
su -l kafka
```

2. 下载和提取Kafka二进制文件

```
// 将kafka二进制文件下载并解压缩到我们kafka用户主目录中的专用文件夹中。 首先，在/home/kafka中创建一个名为Downloads的目录来存储下载： 

Mkdir ~/Downloads 

// 使用curl下载Kafka二进制文件： 

curl“http://www-eu.apache.org/dist/kafka/1.1.0/kafka_2.12-1.1.0.tgz”-o ~/ Downloads/kafka.tgz

// 创建一个名为kafka的目录并切换到此目录。 Kafka安装的基本目录： 

mkdir ~/kafka && cd ~/kafka

// 使用tar命令解压缩下载的存档： 

tar -xvzf ~/Downloads/kafka.tgz --strip 1

```
3. 配置Kafka服务器

Kafka的默认行为将不允许删除可以发布消息的主题，类别，组或订阅源名称。 要修改 它，编辑配置文件。 Kafka的配置选项在server.properties中指定。 使用vi或您喜欢的编辑器打开此文件： 

```
Vi ~/kafka/config/server.properties

# 并将以下内容添加到文 件的底部：

delete.topic.enable = true
```

4. 创建系统单元文件并启动Kafka服务器

在本节中，我们将为Kafka服务创建systemd单元文件。 这将帮助我们执行常见 的服务操作，例如以与其他Linux服务一致的方式启动，停止和重新启动Kafka。 

Zookeeper是Kafka用于管理其集群状态和配置的服务。 它通常在许多分布式系 统中用作不可或缺的组件。

为zookeeper创建单元文件： 
```
sudo vi /etc/systemd/system/zookeeper.service 

[Unit] 
Requires=network.target remote-fs.target
After=network.target remote-fs.target

[Service]
Type=simple
User=kafka
ExecStart=/home/kafka/kafka/bin/zookeeper-server-start.sh
/home/kafka/kafka/config/zookeeper.properties
ExecStop=/home/kafka/kafka/bin/zookeeper-server-stop.sh
Restart=on-abnormal

[Install] 
WantedBy=multi-user.target
```

[Unit]部分指定Zookeeper在启动之前需要联网并且文件系统准备就绪。 [Service]部分指定systemd应使用zookeeper-server-start.sh和zookeeper-server- stop.sh shell文件来启动和停止服务。 它还指定Zookeeper如果异常退出则应自 动重启。

接下来，为kafka创建systemd服务文件：

```
sudo vi /etc/systemd/system/kafka.service

[Unit]
Requires=zookeeper.service
After=zookeeper.service

[Service]
Type=simple
User=kafka
ExecStart=/bin/sh -c '/home/kafka/kafka/bin/kafka-server-start.sh
/home/kafka/kafka/config/server.properties > /home/kafka/kafka/kafka.log 2>&1'
ExecStop=/home/kafka/kafka/bin/kafka-server-stop.sh
Restart=on-abnormal

[Install]
WantedBy=multi-user.target
```

[Unit]部分指定此单元文件依赖于zookeeper.service。 这将确保zookeeper在kafa 服务启动时自动启动。

[Service]部分指定systemd应使用kafka-server-start.sh和kafka-server-stop.sh shell 文件来启动和停止服务。 它还指定如果Kafka异常退出则应自动重启。


已经定义了单位，使用以下命令启动Kafka：

> sudo systemctl start kafka 

要确保服务器已成功启动，检查kafka单元的日志日志：

> journalctl -u kafka

应该看到类似于以下内容的输出：

```
Output
Jul 17 18:38:59 kafka-centos systemd[1]: Started kafka.service.
```
现在有一个Kafka服务器侦听端口9092。

虽然已经启动了kafka服务，但如果要重新启动服务器，它将不会自动启动。 要在服务器 启动时启用kafka，运行： 

> sudo systemctl enable kafka

现在我们已经启动并启用了服务，检查安装。

5. 测试安装

让我们发布并使用“Hello World”消息以确保Kafka服务器正常运行。 在Kafka中发布消息 需要： 

- 生产者，可以将记录和数据发布到主题。 
- 消费者，从主题中读取消息和数据。 

首先，键入以下命令创建名为DenllyTopic 的主题： 
> ~/kafka/bin/kafka-topics.sh --create --zookeeper localhost:2181 --replication-factor 1 -- partitions 1 --topic DenllyTopic 

可以使用 __kafka-console-producer.sh__ 脚本从命令行创建生成器。 它期望Kafka服务器的主机 名，端口和主题名称作为参数。 

通过键入以下内容将字符串“Hello，World”发布到DenllyTopic 主题： 

> echo "Hello, Denly" | ~/kafka/bin/kafka-console-producer.sh --broker-list localhost:9092 --topic DenllyTopic > /dev/null

接下来，可以使用kafka-console-consumer.sh脚本创建Kafka使用者。 它期望ZooKeeper服 务器的主机名和端口，以及主题名称作为参数。 

以下命令使用来自DenllyTopic 的消息。 注意使用--from-beginning标志，它允许消费在消 费者启动之前发布的消息： 

> ~/kafka/bin/kafka-console-consumer.sh --bootstrap-server localhost:9092 --topic DenllyTopic - -from-beginning 

如果没有配置问题，终端中看到Hello，Denly： 

Hello, Denly该脚本将继续运行，等待更多消息发布到该主题。 随意打开一个新的终端并启动一个生 产者发布更多的消息。 可在消费者的输出中看到它们。 效果如下图：

![GIF](https://user-images.githubusercontent.com/16236428/61988245-0e48c380-b051-11e9-8659-02465dbdcbe1.gif)

完成测试后，按CTRL + C以停止使用者脚本。 现在已经测试了安装，继续安装KafkaT。

6. 安装KafkaT（非必须）
KafkaT是Airbnb的一款工具，可让更轻松地查看有关Kafka群集的详细信息， 并从命令行执行某些管理任务。 因为它是一个Ruby gem 程序，所以需要 Ruby才能使用它。 还需要ruby-devel和与构建相关的软件包，例如make和 gcc，以便能够构建它所依赖的其他gem。 使用yum安装它们：

> sudo yum install ruby ruby-devel make gcc patch

![image](https://user-images.githubusercontent.com/16236428/61988274-b2cb0580-b051-11e9-9e52-e51222013c34.png)

注意： 软件包如已安装， 它会跳过。 使用gem命令安装KafkaT： 

> sudo gem install kafkat

可能会出现,

> YAML safe loading is not available. Please upgrade psych to a version that supports safe loading (>= 2.0).

```
$ gem update
# 这个安装时间会很长

$ gem install psych 
or
$ gem update psych
```
KafkaT使用.kafkatcfg作为配置文件来确定Kafka服务器的安装和日志目录。 它还应该 有一个条目将KafkaT指ZooKeeper实例。 

创建一个名为.kafkatcfg的新文件： 

vi ~/.kafkatcfg

添加以下行以指定有关Kafka服务器和Zookeeper实例的必需信息： 

```
{
 "kafka_path": "~/kafka",
 "log_path": "/tmp/kafka-logs",
 "zk_path": "localhost:2181"
}

```
现在准备好使用KafkaT了。 首先，可以使用它来查看有关所有Kafka分区的详细信息：

```
[kafka@master kafka]$ kafkat partitions 
[DEPRECATION] This gem has been renamed to optimist and will no longer be supported. Please switch to optimist as soon as possible. 
Topic Partition Leader Replicas ISRs 
__consumer_offsets 0 0 [0] [0] 
__consumer_offsets 1 0 [0] [0] 
DenllyTopic 0 0 [0] [0]
```

可看到DenllyTopic以及__consumer_offsets，这是Kafka用于存储客户端相关信息的内部 主题。 可以忽略以__consumer_offsets开头的行。 要了解有关KafkaT的更多信息，请参阅其GitHub存储库。

![image](https://user-images.githubusercontent.com/16236428/61993718-593ef700-b0a2-11e9-84b1-7ec73cbfcff2.png)

https://github.com/airbnb/kafkat


## Java & Kafka 案例应用

生产者: SimpleProducer.java

```
vi SimpleProducer.java

// 程序开始
//import util.properties packages
import java.util.Properties;

//import simple producer packages
import org.apache.kafka.clients.producer.Producer;

//import KafkaProducer packages
import org.apache.kafka.clients.producer.KafkaProducer;

//import ProducerRecord packages
import org.apache.kafka.clients.producer.ProducerRecord;

//Create java class named “SimpleProducer”
public class SimpleProducer {

   public static void main(String[] args) throws Exception{

      // Check arguments length value
      if(args.length == 0){
         System.out.println("Enter topic name");
         return;
      }

      //Assign topicName to string variable
      String topicName = args[0].toString();

      // create instance for properties to access producer configs
      Properties props = new Properties();

      //Assign localhost id
      props.put("bootstrap.servers", "localhost:9092");

      //Set acknowledgements for producer requests.
      props.put("acks", "all");

      //If the request fails, the producer can automatically retry,
      props.put("retries", 0);

      //Specify buffer size in config
      props.put("batch.size", 16384);

      //Reduce the no of requests less than 0
      props.put("linger.ms", 1);

      //The buffer.memory controls the total amount of memory available to the producer for buffering.
      props.put("buffer.memory", 33554432);

      props.put("key.serializer",
         "org.apache.kafka.common.serialization.StringSerializer");

      props.put("value.serializer",
         "org.apache.kafka.common.serialization.StringSerializer");

      Producer<String, String> producer = new KafkaProducer
         <String, String>(props);

      for(int i = 0; i < 10; i++)
         producer.send(new ProducerRecord<String, String>(topicName,
            Integer.toString(i), Integer.toString(i)));
               System.out.println("Message sent successfully");
               producer.close();
   }
}


编译:

javac -cp "/home/kafka/kafka/libs/*" ./SimpleProducer.java

> TIP: 执行javac 时 有可能会出现 __./SimpleProducer.java:1: error: illegal character: '\ufeff'__ 类似这样的错误，这回令人很沮丧，这不是什么大问题。由于我们的 .java 文件的编码不正确导致的，如果需要修改编码 使用notepad++ 另存为 utf-8 没有BOM的编码格式的文件。
> 当ls 会发现多一个.class 的文件

为Java程序调用创建新的TOPIC:

~/kafka/bin/kafka-topics.sh --create --zookeeper localhost:2181 --replication-factor 1 --partitions 1 --topic JavaTopic

利用Java 生产者程序发送信息:

java -cp "/home/kafka/kafka/libs/*":. SimpleProducer TutorialTopic
```

运行消费者收信息

```
[kafka@master kafka]$ ~/kafka/bin/kafka-console-consumer.sh --bootstrap-server localhost:9092 --topic TutorialTopic --from-beginning
0
1
2
3
4
5
6
7
8
9
```

消费者Java程序: SimpleConsumer.java

```
vi SimpleConsumer.java

// 程序开始
import java.util.Properties;
import java.util.Arrays;
import org.apache.kafka.clients.consumer.KafkaConsumer;
import org.apache.kafka.clients.consumer.ConsumerRecords;
import org.apache.kafka.clients.consumer.ConsumerRecord;

public class SimpleConsumer {
   public static void main(String[] args) throws Exception {
      if(args.length == 0){
         System.out.println("Enter topic name");
         return;
      }
      //Kafka consumer configuration settings
      String topicName = args[0].toString();
      Properties props = new Properties();

      props.put("bootstrap.servers", "localhost:9092");
      props.put("group.id", "test");
      props.put("enable.auto.commit", "true");
      props.put("auto.commit.interval.ms", "1000");
      props.put("session.timeout.ms", "30000");
      props.put("key.deserializer",
         "org.apache.kafka.common.serialization.StringDeserializer");
      props.put("value.deserializer",
         "org.apache.kafka.common.serialization.StringDeserializer");
      KafkaConsumer<String, String> consumer = new KafkaConsumer
         <String, String>(props);

      //Kafka Consumer subscribes list of topics here.
      consumer.subscribe(Arrays.asList(topicName));

      //print the topic name
      System.out.println("Subscribed to topic " + topicName);
      int i = 0;

      while (true) {
         ConsumerRecords<String, String> records = consumer.poll(100);
         for (ConsumerRecord<String, String> record : records)

         // print the offset,key and value for the consumer records.
         System.out.printf("offset = %d, key = %s, value = %s\n",
            record.offset(), record.key(), record.value());
      }
   }
}

编译:

javac -cp "/home/kafka/kafka/libs/*" ./SimpleConsumer.java

启动Java 消费者程序接受信息(一直在运行):

java -cp "/home/kafka/kafka/libs/*":. SimpleConsumer DenllyTopic

再启动Java 生产者程序发送信息:

java -cp "/home/kafka/kafka/libs/*":. SimpleProducer DenllyTopic
```
你会看到消费者程序显示如下接受信息：
```
[kafka@master kafka_programming]$ java -cp "/home/kafka/kafka/libs/*":. SimpleConsumer DenllyTopic
Subscribed to topic DenllyTopic
offset = 20, key = 0, value = 0
offset = 21, key = 1, value = 1
offset = 22, key = 2, value = 2
offset = 23, key = 3, value = 3
offset = 24, key = 4, value = 4
offset = 25, key = 5, value = 5
offset = 26, key = 6, value = 6
offset = 27, key = 7, value = 7
offset = 28, key = 8, value = 8
offset = 29, key = 9, value = 9
```

![GIF](https://user-images.githubusercontent.com/16236428/61994411-7c6ea400-b0ac-11e9-89e2-02048570c91b.gif)

## Apache Kafka 和 Spark Stream 流媒体的实用案例：

http://blog.jaceklaskowski.pl/2015/07/20/real-time-data-processing-using-apache- kafka-and-spark-streaming.html

## 小结

1. 这个案例难度并不高，但是需要注意的是，producer 和 consumer 分别是两个终端执行，
2. 执行过程可能会循环输出类似下面的提示信息, 这是就需要使用 jps 查看 kafka 的服务是否启动。

> [2019-07-27 02:12:16,811] WARN [Producer clientId=console-producer] Connection to node -1 could not be established. Broker may not be available. (org.apache.kafka.clients.NetworkClient)


## Apache Graphx (图运算）

[TODO]