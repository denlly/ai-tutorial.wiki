登入 kafka  密码 123456

Kafka Java 实战:

生产者: SimpleProducer.java

vi SimpleProducer.java

```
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
```


编译:

javac -cp "/home/kafka/kafka/libs/*" ./SimpleProducer.java

创建TOPIC:

~/kafka/bin/kafka-topics.sh --create --zookeeper localhost:2181 --replication-factor 1 --partitions 1 --topic TutorialTopic

利用Java 生产者程序发送信息:

java -cp "/home/kafka/kafka/libs/*":. SimpleProducer TutorialTopic

运行消费者收信息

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
```

编译:

```
javac -cp "/home/kafka/kafka/libs/*" ./SimpleConsumer.java
```
启动Java 消费者程序接受信息(一直在运行):
```
java -cp "/home/kafka/kafka/libs/*":. SimpleConsumer TutorialTopic
```
再启动Java 生产者程序发送信息:
```
java -cp "/home/kafka/kafka/libs/*":. SimpleProducer TutorialTopic
```
你会看到消费者程序显示如下接受信息：
```
[kafka@master kafka_programming]$ java -cp "/home/kafka/kafka/libs/*":. SimpleConsumer TutorialTopic
Subscribed to topic TutorialTopic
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





