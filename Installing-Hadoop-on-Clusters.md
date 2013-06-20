`hadoop-1.1.2` and `hbase-0.94.8`


除非运行在实现了持久化同步(sync)的HDFS上,HBase 将丢失所有数据。 Hadoop 0.20.2, Hadoop 0.20.203.0,及 Hadoop 0.20.204.0 不具有上述特性。当前Hadoop仅在Hadoop 0.20.205.x 或更高版本--包含hadoop 1.0.0 --具有持久化sync. Sync 必须显式开启。即 dfs.support.append 同时在客户端和服务器端设为真,客户端: hbase-site.xml ,服务器端: hdfs- site.xml


```
 	HBase-0.92.x	HBase-0.94.x	HBase-0.95
Hadoop-0.20.205	S	X	X
Hadoop-0.22.x 	S	X	X
Hadoop-1.0.0-1.0.2[a] 	S	S	X
Hadoop-1.0.3+	S	S	S
Hadoop-1.1.x 	NT	S	S
Hadoop-0.23.x 	X	S	NT
Hadoop-2.x 	X	S	S

[a] HBase requires hadoop 1.0.3 at a minimum; 
there is an issue where we cannot find KerberosUtil compiling against earlier versions of Hadoop.
```