# Spark SQL

Spark SQL将关系处理与Spark的函数式编程集成于一体。

Spark SQL模糊了RDD和关系表之间的界限。 它通过与Spark DataFrame
API. DataFrame API和Datasets API是与Spark SQL交互的方式。

使用Spark SQL， Apache Spark可为更多用户提供服务， 且对当前版本进行
优化。 Spark SQL提供了DataFrame API， 可以对外部数据源和Spark的内置
分布式集合执行关系操作。 它引入了名为Catalyst的可扩展优化器， 因为
其有助于支持大数据中的各种数据源和算法。

![image](https://user-images.githubusercontent.com/16236428/61231218-48b38600-a75e-11e9-9d07-70f9c89a633d.png)

Spark DSL = high level SQL-like DSL (Domain Specific Language)

## Spark SQL库

Spark SQL包括以下四个方面：

1. 数据源API（应用程序编程接口） ：
用于加载和存储结构化数据的通用API
内置对Hive， Avro， JSON， JDBC， Parquet等的支持。

2. DataFrame API：
DataFrame是分布式数据集合。 它等同于SQL中用于将数据存储到表中的
列表。

DataFrame API是以命名列和行的形式分布式数据集合。
支持不同的数据格式（Avro， CSV， Elastic Search和Cassandra） 和存储
系统（HDFS， HIVE表， MySQL等） 。
可以通过Spark-Core轻松集成所有大数据工具和框架。
提供Python， Java， Scala和R编程的API。

3. SQL解释器和优化器：
SQL Interpreter和Optimizer是基于Scala构建的函数式编程。

4. SQL服务：
在Spark中SQL Service是使用结构化数据的入口点。 它允许创建
DataFrame对象以及执行SQL查询。

Apache Spark是用Scala编写的， 基于它在JVM上的可扩展性
- 所以Scala编程是最重要的编程语言， 大数据开发人员用于处理
Spark项目， Scala的性能优于其他很多传统的数据分析工具， 如
R或Python。

## 实战： 增加工业生产里的实战项目， 多些应用场景

从现在开始， 我们将研究机器学习领域的Spark应用软件和分析行业
Spark SQL的实际案例。

```
mkdir ~/git
cd ~/git
curl https://bintray.com/sbt/rpm/rpm | sudo tee /etc/yum.repos.d/bintray-sbt-rpm.repo
sudo yum install sbt
```
SPARK 应用：
从GITHUB下载SPARK官方实用案例。

```
-bash-4.2$ cd ~/git
-bash-4.2$ git clone https://github.com/apache/spark.git
Cloning into 'spark'...
remote: Enumerating objects: 342, done.
remote: Counting objects: 100% (342/342), done.
remote: Compressing objects: 100% (213/213), done.
remote: Total 573444 (delta 222), reused 137 (delta 125), pack-reused 573102
Receiving objects: 100% (573444/573444), 277.07 MiB | 264.00 KiB/s, done.
Resolving deltas: 100% (218390/218390), done.
```

首先， 我们要熟悉SPARK编程项目环境。
下面一个简单例子：
在 /opt/hadoop/git/scala

```
-bash-4.2$ find ./
./
./src
./src/main
./src/main/scala
./src/main/scala/SimpleApp.scala-bash-4.2$ vi SimpleApp.scala
-bash-4.2$ cat SimpleApp.scala
/* SimpleApp.scala */
import org.apache.spark.sql.SparkSession
object SimpleApp {
def main(args: Array[String]) {
val logFile = "/opt/spark/README.md" // a text file
val spark = SparkSession.builder.appName("Simple Application").getOrCreate()
val logData = spark.read.textFile(logFile).cache()
val numAs = logData.filter(line => line.contains("a")).count()
val numBs = logData.filter(line => line.contains("b")).count()
println(s"Lines with a: $numAs, Lines with b: $numBs")
spark.stop()
}
}vi build.sbt
cat build.sbt
name := "Simple Project"
version := "1.0"
scalaVersion := "2.11.8"
libraryDependencies += "org.apache.spark" %% "spark-sql" % "2.3.0"sbt package
-bash-4.2$ /opt/spark/bin/spark-submit --class "SimpleApp" --master
local[4] target/scala-2.11/simple-project_2.11-1.0.jar
…Li
nes with a: 61, Lines with b: 30
2018-10-07 23:33:27 INFO AbstractConnector:318 - Stopped
Spark@408b35bf{HTTP/1.1,[http/1.1]}{0.0.0.0:4040}
2018-10-07 23:33:27 INFO SparkUI:54 - Stopped Spark web UI at http://master.hadoop.lan:4040
2018-10-07 23:33:28 INFO MapOutputTrackerMasterEndpoint:54 - MapOutputTrackerMasterEndpoint
stopped!
2018-10-07 23:33:28 INFO MemoryStore:54 - MemoryStore cleared
2018-10-07 23:33:28 INFO BlockManager:54 - BlockManager stopped
2018-10-07 23:33:28 INFO BlockManagerMaster:54 - BlockManagerMaster stopped
2018-10-07 23:33:28 INFO OutputCommitCoordinator$OutputCommitCoordinatorEndpoint:54 -
OutputCommitCoordinator stopped!
2018-10-07 23:33:28 INFO SparkContext:54 - Successfully stopped SparkContext
2018-10-07 23:33:28 INFO ShutdownHookManager:54 - Shutdown hook called
2018-10-07 23:33:28 INFO ShutdownHookManager:54 - Deleting directory /tmp/spark-9dd7f77b-
3856-4bd5-9427-5bae19466ead
2018-10-07 23:33:28 INFO ShutdownHookManager:54 - Deleting directory /tmp/spark-bfb6c657-10e3-
4a66-9719-6807c41cda3b
```

进入git/spark文件夹：
```

cd /opt/hadoop/git/spark/
-bash-4.2$ ls build
apache-maven-3.5.4 sbt-launch-0.13.17.jar spark-build-info
mvn sbt-launch-lib.bash zinc-0.3.15
sbt scala-2.11.12
```

关于mvn：
https://maven.apache.org/run.html

利用Maven生命周期阶段来完成构建Maven项目的调用。
例如：
mvn package
其内置生命周期及演变阶段依次为：
clean - pre-clean, clean, post-clean
default - validate, initialize, generate-sources, process-sources, generateresources, process-resources, compile, process-classes, generate-testsources, process-test-sources, generate-test-resources, process-testresources, test-compile, process-test-classes, test, prepare-package, package,
pre-integration-test, integration-test, post-integration-test, verify, install,
deploy
site - pre-site, site, post-site, site-deploy53
用下面的 mvn 构建：
Skip test (no unit test)
Clean
命令如下：
```
build/mvn -DskipTests clean package

build/mvn -DskipTests clean package
..
INFO] Building jar: /opt/hadoop/git/spark/external/avro/target/spark-avro_2.11-3.0.0-SNAPSHOT-testsources.jar
[INFO] ------------------------------------------------------------------------
[INFO] Reactor Summary:
[INFO]
[INFO] Spark Project Parent POM 3.0.0-SNAPSHOT ............ SUCCESS [01:45 min]
[INFO] Spark Project Tags ................................. SUCCESS [ 36.873 s]
[INFO] Spark Project Sketch ............................... SUCCESS [ 2.932 s]
…..
[INFO] Spark Project ML Library ........................... SUCCESS [01:22 min]
[INFO] Spark Project Tools ................................ SUCCESS [ 1.599 s]
[INFO] Spark Project Hive ................................. SUCCESS [ 38.528 s]
[INFO] Spark Project REPL ................................. SUCCESS [ 3.398 s]
[INFO] Spark Project Assembly ............................. SUCCESS [ 1.944 s]
[INFO] Spark Integration for Kafka 0.10 ................... SUCCESS [ 14.409 s]
[INFO] Kafka 0.10+ Source for Structured Streaming ........ SUCCESS [ 8.866 s]
[INFO] Spark Project Examples ............................. SUCCESS [ 12.450 s]
[INFO] Spark Integration for Kafka 0.10 Assembly .......... SUCCESS [ 3.265 s]
[INFO] Spark Avro 3.0.0-SNAPSHOT .......................... SUCCESS [ 3.803 s]
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
[INFO] Total time: 14:40 min
[INFO] Finished at: 2018-10-08T01:10:18-07:00
[INFO] ----------------------------------------------------------------------55
现在了解下github上的这个 Spark package：
root目录在
/opt/hadoop/git/spark/
-bash-4.2$ ls
appveyor.yml core hadoop-cloud mllib R sql
assembly data launcher mllib-local README.md
streaming
bin dev lib NOTICE repl target
build docs LICENSE NOTICE-binary resource-managers
tools
common examples LICENSE-binary pom.xml sbin
conf external licenses project scalastyle-config.xml
CONTRIBUTING.md graphx licenses-binary python scalastyle-oncompile.generated.xml56
```

案例所处文件夹：

```
/opt/hadoop/git/spark/examples/src/main
内部已有JAVA， PYTHON， R 和 SCALA 原代码
-bash-4.2$ ls
java python r resources scala
resources 文件夹中包含样本数据集：
-bash-4.2$ cd resources
-bash-4.2$ ls
employees.json full_user.avsc kv1.txt people.csv people.json
people.txt user.avsc users.avro users.parquet
-bash-4.2$
```
我们会着重于已有程序： PYTHON和SCALA57
```
/opt/hadoop/git/spark/examples/src/main/scala/org/apache/spark/examples
BroadcastTest.scala LocalFileLR.scala pythonconverters
SparkPi.scala
DFSReadWriteTest.scala LocalKMeans.scala
SimpleSkewedGroupByTest.scala SparkRemoteFileTest.scala
DriverSubmissionTest.scala LocalLR.scala SkewedGroupByTest.scala
SparkSQLExample.scala
ExceptionHandlingTest.scala LocalPi.scala SparkALS.scala
SparkTC.scala
graphx LogQuery.scala SparkHdfsLR.scala sql
GroupByTest.scala ml SparkKMeans.scala streaming
HdfsTest.scala mllib SparkLR.scala
LocalALS.scala MultiBroadcastTest.scala SparkPageRank.scala
```

# K-means算法编辑

K-means算法是最为经典的基于划分的聚类方法， 是十大经典数据挖掘算法之
一。 K-means算法的基本思想是： 以空间中k个点为形心进行聚类， 对最靠近他们
的对象归类。 通过迭代的方法， 逐次更新各簇的形心的值， 直至得到最好的聚类
结果。 （形心可以是实际的点、 或者是虚拟点）
假设要把样本集分为c个簇， 算法描述如下：

（1） 适当选择c个簇的初始形心；

（2） 在第k次迭代中， 对任意一个样本， 求其到c个形心的欧氏距离或曼哈顿距离，
将该样本归类到距离最小的形心所在的簇；

（3） 利用均值等方法更新该簇的形心值；

（4） 对于所有的c个簇形心， 如果利用（2） （3） 的迭代法更新后， 当形心更新

稳定或误差平方和最小时， 则迭代结束， 否则继续迭代。 （误差平方和即簇内所
有点到形心的距离之和）
该算法的最大优势在于简洁和快速。 算法的关键在于初始中心的选择和距离公式。60
算法流程编辑
首先从n个数据对象任意选择 k 个对象作为初始聚类中心； 而对于所剩下其它对象，
则根据它们与这些聚类中心的相似度（距离） ， 分别将它们分配给与其最相似的（聚
类中心所代表的） 聚类； 然后再计算每个所获新聚类的聚类中心（该聚类中所有对象
的均值） ； 不断重复这一过程直到标准测度函数开始收敛为止。 一般都采用均方差作
为标准测度函数. k个聚类具有以下特点： 各聚类本身尽可能的紧凑， 而各聚类之间尽
可能的分开。
具体流程编辑
输入： k, data[n];

（1） 选择k个初始中心点， 例如c[0]=data[0],…c[k-1]=data[k-1];

（2） 对于data[0]….data[n], 分别与c[0]…c[k-1]比较， 假定与c[i]差值最少， 就标记为i;

（3） 对于所有标记为i点， 重新计算c[i]={ 所有标记为i的data[j]之和}/标记为i的个数；

（4） 重复(2)(3),直到所有c[i]值的变化小于给定阈值。


K-means算法编辑
K-means算法是最为经典的基于划分的聚类方法， 是十大经典数据挖掘算法之
一。 K-means算法的基本思想是： 以空间中k个点为形心进行聚类， 对最靠近他们
的对象归类。 通过迭代的方法， 逐次更新各簇的形心的值， 直至得到最好的聚类
结果。 （形心可以是实际的点、 或者是虚拟点）
假设要把样本集分为c个簇， 算法描述如下：
（1） 适当选择c个簇的初始形心；
（2） 在第k次迭代中， 对任意一个样本， 求其到c个形心的欧氏距离或曼哈顿距离，
将该样本归类到距离最小的形心所在的簇；
（3） 利用均值等方法更新该簇的形心值；
（4） 对于所有的c个簇形心， 如果利用（2） （3） 的迭代法更新后， 当形心更新
稳定或误差平方和最小时， 则迭代结束， 否则继续迭代。 （误差平方和即簇内所
有点到形心的距离之和）
该算法的最大优势在于简洁和快速。 算法的关键在于初始中心的选择和距离公式。60
算法流程编辑
首先从n个数据对象任意选择 k 个对象作为初始聚类中心； 而对于所剩下其它对象，
则根据它们与这些聚类中心的相似度（距离） ， 分别将它们分配给与其最相似的（聚
类中心所代表的） 聚类； 然后再计算每个所获新聚类的聚类中心（该聚类中所有对象
的均值） ； 不断重复这一过程直到标准测度函数开始收敛为止。 一般都采用均方差作
为标准测度函数. k个聚类具有以下特点： 各聚类本身尽可能的紧凑， 而各聚类之间尽
可能的分开。
具体流程编辑
输入： k, data[n];
（1） 选择k个初始中心点， 例如c[0]=data[0],…c[k-1]=data[k-1];

（2） 对于data[0]….data[n], 分别与c[0]…c[k-1]比较， 假定与c[i]差值最少， 就标记为i;

（3） 对于所有标记为i点， 重新计算c[i]={ 所有标记为i的data[j]之和}/标记为i的个数；

（4） 重复(2)(3),直到所有c[i]值的变化小于给定阈值。

现成SPARK程序已有， 路径在：
/opt/hadoop/git/spark/examples/src/main/scala/org/apache/spark/examples
/m/KMeansExample.scala


## Naive Bayes

Naive Bayes (朴素贝叶斯)分类器是一类简单的概率分类器， 它基于贝叶斯定理应用特征之间的强（天真）独立假设。 spark.ml实现目前支持多项式朴素贝叶斯和伯努利朴素贝叶斯。 可以在MLlib的Naive Bayes部分找到。

原始数据 （这是已发生的）：

![image](https://user-images.githubusercontent.com/16236428/61437222-1c228880-a96f-11e9-996b-4958369d9a5e.png)

![image](https://user-images.githubusercontent.com/16236428/61437242-28a6e100-a96f-11e9-91f5-a90a1ce063be.png)

假定我们有新的天气组合：

![image](https://user-images.githubusercontent.com/16236428/61437277-3c524780-a96f-11e9-82da-84fd80f95f9e.png)


提示： 

1. 根据原始数据，算出每个参数的概率
2. 同等对待每个参数的概率 

P 去玩= (2/9 ) * (3/9)*（3/9）* (3/9) = 0.0082 

P 不去玩 = (3/5) * (1/5) * (4/5) * (3/5) = 0.0577

![image](https://user-images.githubusercontent.com/16236428/61437325-5f7cf700-a96f-11e9-9381-ce76047be2c9.png)


基于贝叶斯规则，该规则说：如果有假设h和数据D与假设有关，那么： 
(1) 贝叶斯规则：

![image](https://user-images.githubusercontent.com/16236428/61437377-81767980-a96f-11e9-85e2-381f90a6d26c.png)

- P(h)： h的独立概率：先验概率 
- P(D)： D的独立概率 
- P(D|h)： 假定h已发生条件下， D发生的概率， 
- P(h|D)： 那么，假定D已发生条件下， h发生的概率， （后置概率）

/usr/spark- 2.3.1/examples/src/main/scala/org/apache/spark/examples/ml/NaiveBaye sExample.scala


## 课后观看：
https://v.youku.com/v_show/id_XMjU3MDkxNjQwNA==.html?spm=a2h
0k.11417342.soresults.dtitle

学生课后阅读：

分类和回归 

https://spark.apache.org/docs/2.2.0/ml-classification- regression.html#naive-bayes 

后期查询有中文版本参考： 

2.0.2的中文文档对应的网址： 

http://cwiki.apachecn.org/pages/viewpage.action?pageId=9406543

学生课后阅读：Spark SQL, DataFrames and Datasets Guide 

https://spark.apache.org/docs/latest/sql-programming-guide.html 

后期查询有中文版本参考： 

http://spark.apachecn.org/docs/cn/2.2.0/sql-programming-guide.html