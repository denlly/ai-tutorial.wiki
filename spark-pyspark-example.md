# 主要内容
- SPARK 案例,
- SPARK SQL 案例, 
- PYSPARK (PYTHON SPARK) 实用

阅读前先看文档

- https://databricks.com/blog/2018/07/19/simplify-advertising-analytics- click-prediction-with-databricks-unified-analytics-platform.html 

- 课后阅读：Spark SQL, DataFrames and Datasets Guide 
  https://spark.apache.org/docs/latest/sql-programming-guide.html 

- 后期查询有中文版本参考： http://spark.apachecn.org/docs/cn/2.2.0/sql-programming-guide.html


Get prestoDB PrestoDB是开放资源，由Facebook开发 docker container退出： 

```
wget https://repo1.maven.org/maven2/com/facebook/presto/presto-cli/0.183/presto-cli-0.183- executable.jar
mv presto-cli-0.183-executable.jar presto.jar 
chmod +x presto.jar 
./presto.jar --server localhost:8080 --catalog hive --schema default 

presto:default> select * from pokes limit 10; 
foo | bar 
-----+--------- 
238 | val_238
86 | val_86 
311 | val_311 
27 | val_27 
165 | val_165 
409 | val_409 
255 | val_255 
278 | val_278 
98 | val_98 
484 | val_484 
(10 rows)
```

## 安装Mysql 数据库:
打开网页： 
https://dev.mysql.com/downloads/repo/yum/ 
下载REDHEAD7 RPM 包

```
cd ~
// 下载RPM 包：
wget https://dev.mysql.com/get/mysql80-community-release-el7-1.noarch.rpm

// 安装RPM包：
sudo rpm -ivh mysql80-community-release-el7-1.noarch.rpm
// 关掉mysqld服务：
sudo service mysqld stop
// 设置所有用户都可登陆：

sudo systemctl set-environment MYSQLD_OPTS="--skip-grant-tables"
//开启mysqld服务：
sudo service mysqld start	5

-bash-4.2$ mysql
Welcome to the MySQL monitor. Commands end with ; or \g. Your MySQL connection id is 7
Server version: 8.0.12 MySQL Community Server - GPL

Copyright (c) 2000, 2018, Oracle and/or its affiliates. All rights reserved.

Oracle is a registered trademark of Oracle Corporation and/or its affiliates. Other names may be trademarks of their respective owners.
Type 'help;' or '\h' for help. Type '\c' to clear the current input statement. mysql> show databases;
+--------------------+
| Database	|
+--------------------+
| information_schema |
| mysql	|
| performance_schema |
| sys	|
+--------------------+
4 rows in set (0.00 sec)

mysql>
```

# 过程演示
资料
https://spark.apache.org/docs/latest/sql-programming-guide.html#sql

开始点：（如果用PySpark – Python)
每次用Spark， 必须以对话开始：

```
from pyspark.sql import SparkSession

spark = SparkSession \
.builder \
.appName("Python Spark SQL basic example") \
.config("spark.some.config.option", "some-value") \
.getOrCreate()
```

### RDD(弹性分布式数据集)
RDD是Spark中最基本的数据抽象，它代表一个不可变、可分区、里面的
元素可并行计算的集合，RDD是Spark Core的底层核心，Spark则是这个抽象方法的实现

### DataFrame
在Spark中，DataFrame是一种以RDD为基础的分布式数据集，类似于传统数据库中的二维表格。DataFrame与RDD的主要区别在于，前者带有schema元信息，即DataFrame所表示的二维表数据集的每一列都带有名称和类型。这使得Spark SQL得以洞察更多的结构信息，从而对藏于DataFrame背后的数据源以及作用于DataFrame之上的变换进行了针对性的优化，最终达到大幅提升运行时效率的目标。反观RDD，由于无从得知所存数据元素的具体内部结构， Spark Core只能在stage层面进行简单、通用的流水线优化。

![image](https://user-images.githubusercontent.com/16236428/61439781-ba651d00-a974-11e9-9225-49562302b593.png)

### Dataset: Dataset=RDD+schema
Dataset几乎就是一个RDD，除了它还包括一个schema，这个schema 很多时候也是自动推导出来的，最简单的schema是包含一个名为value的列，它的类型可以是String，Int…

创建DataFrame

使用SparkSession，应用程序可以从现有RDD，Hive表或Spark数据源创建
DataFrame。
以下内容基于JSON文件的内容创建DataFrame：

```
# spark是已有的SparkSession
df = spark.read.json("examples/src/main/resources/people.json")
#在stdout显示DataFrame内容df.show()
# +----+-------+
# | age|	name| 
# +----+-------+
# |null|Michael| 
# | 30|	Andy| # | 19| Justin|
# +----+-------+
```

无类型数据集操作（又名DataFrame操作）
DataFrames为Scala，Java，Python和R中的结构化数据操作提供特定于域的语言。

在Python中，可以通过attribute（df.age）或索引（df ['age']）访问
DataFrame的列。 虽然前者便于交互式数据探索，但强烈建议用户使用后一种形式，这是未来的证明，不会破坏也是DataFrame类属性的列名。

```
# spark, df 来自上面的例子
#以tree format打印schema df.printSchema()
# root
# |-- age: long (nullable = true)
# |-- name: string (nullable = true)


# 仅选择“名称”列
df.select("name").show()
# +-------+
# |	name| # +-------+
# |Michael| # |	Andy| # | Justin|
# +-------+	20


# 选择所有人，但是年龄都加1
df.select(df['name'], df['age'] + 1).show()
# +-------+---------+
# | name|(age + 1)| # +-------+---------+
# |Michael|	null| # |  Andy|		31|
# | Justin|	20|
# +-------+---------+

# 选择大于21岁的人
df.filter(df['age'] > 21).show()
# +---+----+
# |age|name| # +---+----+
# | 30|Andy| # +---+----+

# 按年龄统计人数
df.groupBy("age").count().show()
# +----+-----+
# | age|count| # +----+-----+
# | 19|	1|
# |null|	1|
# | 30|	1|	21
# +----+-----+
```

SparkSession上的sql函数使应用程序能够以编程方式运行SQL查询并将结果作为
DataFrame返回。

```
# 注册DataFrame作为SQL临时窗口
df.createOrReplaceTempView("people")

sqlDF = spark.sql("SELECT * FROM people") sqlDF.show()
# +----+-------+
# | age|	name| 
# +----+-------+
# |null|Michael| 
# | 30|	Andy| 
# |  19| Justin|  
# +----+-------+
```

Global Temporary View

Spark SQL中的Temporary View是会话范围的，如果创建它的会话终止，它将消失。如果您希望拥有一个在所有会话之间共享的临时视图并保持活动状态，直到Spark应用程序终止，您可以创建一个Global Temporary View。 Global Temporary View与系统保留的数据库global_temp绑定，我们必须使用限定名称来引用它，例如 SELECT * FROM global_temp.view1。

```
# 注册 DataFrame 作为全局临时窗口
df.createGlobalTempView("people")
# 全局临时视图与系统保留的数据库`global_temp`相关联
spark.sql("SELECT * FROM global_temp.people").show()
# +----+-------+
# | age| name| 
# +----+-------+
# |null|Michael| 
# |  30|  Andy| 
# |  19|  Justin| 
# +----+-------+
# 全局临时视图是跨会话
spark.newSession().sql("SELECT * FROM global_temp.people").show()
# +----+-------+
# | age| name| 
# +----+-------+
# |null|Michael| 
# |  30|  Andy| 
# |  19|  Justin| 
# +----+-------+
```

### 创建数据集

数据集与RDD类似，但是，它们不使用Java序列化，而是使用专门的编码器来序列化
对象以便通过网络进行处理或传输。 虽然编码器和标准序列化都负责将对象转换为字节， 但编码器是动态生成的代码，并使用一种格式，允许Spark执行许多操作，如过滤，排序和    散列，而无需将字节反序列化为对象。

```
case class Person(name: String, age: Long)
// 编码器是为案例类创建的
val caseClassDS = Seq(Person("Andy", 32)).toDS()
caseClassDS.show()
// +----+---+
// |name|age|
// +----+---+
// |Andy| 32|
// +----+---+
// 通过导入spark.implicits._自动提供常见类型的编码器
val primitiveDS = Seq(1, 2, 3).toDS()
primitiveDS.map(_ + 1).collect() // Returns: Array(2, 3, 4)

// 可以通过提供类将DataFrame转换为数据集。映射将按名称完成
val path = "examples/src/main/resources/people.json"
val peopleDS = spark.read.json(path).as[Person] peopleDS.show()
// +----+-------+
// | age|  name|
// +----+-------+
// |null|Michael|
// | 30|   Andy|	24
// | 19| Justin|
// +----+-------+
```

Spark SQL可以将Row对象的RDD转换为DataFrame，从而推断出数据类型。 通过将键/值对列表作为
kwargs传递给Row类来构造行。 此列表的键定义表的列名称，并通过对整个数据集进行采样来推断类型，类似于对JSON文件执行的推断。

```
from pyspark.sql import Row sc = spark.sparkContext
#加载文本文件并将每行转换为行。
lines = sc.textFile("examples/src/main/resources/people.txt")
parts = lines.map(lambda l: l.split(","))
people = parts.map(lambda p: Row(name=p[0], age=int(p[1])))

# Infer the schema，将DataFrame注册为表schemaPeople = spark.createDataFrame(people)
schemaPeople.createOrReplaceTempView("people")
#SQL在已注册为表的DataFrame运行
teenagers = spark.sql("SELECT name FROM people WHERE age >= 13 AND age <= 19")
# SQL查询的结果是Dataframe对象
# RDD将内容作为：class：`pyspark.RDD`返回：class：`Row`
teenNames = teenagers.rdd.map(lambda p: "Name: " + p.name).collect()
for name in teenNames: print(name)
# Name: Justin
```

当无法提前定义kwargs字典时（例如，记录结构以字符串形式编码，或者
文本数据集将被解析，字段将以不同方式为不同用户进行投影），可以使用编程方式创建DataFrame 三个步骤。

1. 从原始RDD创建元组(tuples)或列表 (list)的RDD;
2. 创建由StructType表示的模式(schema)，该模式与步骤1中创建的RDD中的元组(tuples)或列表(list)的结构相匹配。
3. 通过SparkSession提供的createDataFrame方法将模式(schema)应用于RDD。

```
#导入数据类型
from pyspark.sql.types import *	
sc = spark.sparkContext
# 加载文本文件并将每行转换为行
lines = sc.textFile("examples/src/main/resources/people.txt")
parts = lines.map(lambda l: l.split(","))
# 每一行都转换为元组
people = parts.map(lambda p: (p[0], p[1].strip()))

# schema以字符串形式编码schemaString = "name age"

fields = [StructField(field_name, StringType(), True) for field_name in schemaString.split()] schema = StructType(fields)
#将 schema 应用到 RDD.
schemaPeople = spark.createDataFrame(people, schema)
# 用DataFrame创建临时窗口
schemaPeople.createOrReplaceTempView("people")
# SQL在已注册为表的DataFrame运行
results = spark.sql("SELECT name FROM people")

results.show() 
# +-------+
# | name| 
# +-------+
# |Michael| 
# | Andy|
# | Justin|	27
# +-------+

```

## 聚合
内置的DataFrames函数提供了常见的聚合，例如count()，countDistinct()，
avg()，max()，min()等。虽然这些函数是为DataFrames设计的，但Spark SQL也有类型安全的版本 其中一些在Scala和Java中使用强类型数据集。 此外，用户不限于预定义的聚合函数，并且可以创建自己的聚合函数。

```
import org.apache.spark.sql.{Row, SparkSession}
import org.apache.spark.sql.expressions.MutableAggregationBuffer import org.apache.spark.sql.expressions.UserDefinedAggregateFunction import org.apache.spark.sql.types._

object MyAverage extends UserDefinedAggregateFunction {
// Data types of input arguments of this aggregate function
def inputSchema: StructType = StructType(StructField("inputColumn", LongType) :: Nil)
// Data types of values in the aggregation buffer def bufferSchema: StructType = {
StructType(StructField("sum", LongType) :: StructField("count", LongType) :: Nil)

}
// The data type of the returned value def dataType: DataType = DoubleType
// Whether this function always returns the same output on the identical input def deterministic: Boolean = true
// Initializes the given aggregation buffer. The buffer itself is a `Row` that in addition to
// standard methods like retrieving a value at an index (e.g., get(), getBoolean()), provides
// the opportunity to update its values. Note that arrays and maps inside the buffer are still
// immutable.
```
类型安全的用户定义聚合函数
强类型数据集的用户定义聚合围绕Aggregator抽象类。 例如，类型安全的用户定义平均值可能如下所示：

```
import org.apache.spark.sql.{Encoder, Encoders, SparkSession} import org.apache.spark.sql.expressions.Aggregator

case class Employee(name: String, salary: Long) case class Average(var sum: Long, var count: Long)

object MyAverage extends Aggregator[Employee, Average, Double] {
// A zero value for this aggregation. Should satisfy the property that any b + zero = b def zero: Average = Average(0L, 0L)
// Combine two values to produce a new value. For performance, the function may modify `buffer`
// and return it instead of constructing a new object
def reduce(buffer: Average, employee: Employee): Average = { buffer.sum += employee.salary
buffer.count += 1 buffer
}

// Merge two intermediate values
def merge(b1: Average, b2: Average): Average = { b1.sum += b2.sum
b1.count += b2.count b1
}
// Transform the output of the reduction
def finish(reduction: Average): Double = reduction.sum.toDouble / reduction.count
// Specifies the Encoder for the intermediate value type def bufferEncoder: Encoder[Average] = Encoders.product
// Specifies the Encoder for the final output value type
def outputEncoder: Encoder[Double] = Encoders.scalaDouble
}

val ds = spark.read.json("examples/src/main/resources/employees.json").as[Employee] ds.show()


// +-------+------+
// |	name|salary|
// +-------+------+
// |Michael| 3000|
// |	Andy| 4500|
// | Justin| 3500|
// |  Berta| 4000|
// +-------+------+

// Convert the function to a `TypedColumn` and give it a name
val averageSalary = MyAverage.toColumn.name("average_salary") val result = ds.select(averageSalary)
result.show()
// +--------------+
// |average_salary|
// +--------------+
// |	3750.0|
// +--------------+

在最简单的形式中，默认数据源（Parquet除非另外由spark.sql.sources.default
配置）将用于所有操作。

df = spark.read.load("examples/src/main/resources/users.parquet") df.select("name", "favorite_color").write.save("namesAndFavColors.parquet")
```