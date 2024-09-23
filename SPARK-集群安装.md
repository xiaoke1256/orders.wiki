
请看[这里](https://blog.csdn.net/weixin_64998435/article/details/130524287)

hadoop 安装请看[这里](https://blog.csdn.net/weixin_64998435/article/details/130471426?spm=1001.2014.3001.5502)

注意关闭防火墙。

管理页面：http://192.168.249.107:8089/

hadoop管理页面： http://192.168.249.107:8088/cluster；http://192.168.249.107:8042/node

集群上运行应用程序时遇到了以下问题：

1. 如果上传hdfs文件时没有权限，需要在 hdfs-site.xml 配置文件中加上 “dfs.permissions.enabled”属性，值设为“false”。具体看[这里](https://blog.csdn.net/m0_48830183/article/details/126303297)

2. 如果报类型转换异常，如下图所示：
```
java.lang.ClassCastException: cannot assign instance of java.lang.invoke.SerializedLambda to field org.apache.spark.rdd.MapPartitionsRDD.f of type scala.Function3 in instance of org.apache.spark.rdd.MapPartitionsRDD
```
需要将相关的.scala文件达成jar包，且把本地jar包地址set到 SparkConf 中，如下图所示：
```
val conf = new SparkConf()
      .setAppName(sparkAppName)
      .setMaster(sparkMaster)
      ......
      .setJars(List("D:\\maven-repository\\com\\xiaoke_1256\\orders\\bigData-spark\\1.0.0\\bigData-spark-1.0.0.jar"))

```
3. SparkConf中的 “spark.driver.host” 字段是应用服务器地址。 