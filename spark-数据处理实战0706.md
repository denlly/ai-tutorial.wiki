-- data: 2019-07-06

### 设置Spark home
$ export SPARK_HOME=/opt/hadoop/git/spark
$ echo $SPARK_HOME

大数据三剑客 hadoop,hive,spark

运行 spark
./sbin/start-master.sh
前提是，运行hadoop 服务和hive 服务

![image](https://user-images.githubusercontent.com/16236428/61030809-cb4fe480-a3f0-11e9-95b5-d20058396765.png)




### 修改日志输出级别
./spark/conf/log4j.properties.template

![image](https://user-images.githubusercontent.com/16236428/61029044-bc673300-a3ec-11e9-9f07-216607add64b.png)

log4j.rootCategory=INFO, console 修改成

![image](https://user-images.githubusercontent.com/16236428/61029239-28e23200-a3ed-11e9-9405-9d8f897f6170.png)

  
停止从服务进程和主服务进程
stop-slave.sh+stop-master.sh = stop-all.sh

编译spark 可以参照 make_spark [TODO: upload make_spark.txt and make_spark_hadoop_hive.txt]


### 运行hive 
```
hive> show tables
hive> desc [table_name]
```

/opt/hadoop/hive/conf/hive-site.xml



 
