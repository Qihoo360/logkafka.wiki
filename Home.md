## logkafka - Apache Kafka的日志收集代理

logkafka是一个日志收集代理，可以按行收集日志文件并发送到kafka 0.8，每行为一条消息。

在生产环境部署之前请查看一下[FAQ](https://github.com/Qihoo360/logkafka/wiki/FAQ)。

![logkafka](https://github.com/Qihoo360/logkafka/blob/master/docs/imgs/logkafka.png?raw=true "logkafka")

[![Gitter](https://badges.gitter.im/Join%20Chat.svg)](https://gitter.im/Qihoo360/logkafka?utm_source=badge&utm_medium=badge&utm_campaign=pr-badge)

## 特性

* 通过zookeeper来管理日志收集相关配置
* 支持[[包含时间格式的日志路径|Log]]
* 日志文件轮转
* 批量发送
* 压缩 (none, gzip, snappy)
* [[消息正则过滤器|Filter]]
* [[用户自定义分隔符]Line Delimiter]
* [[用户自定义监控|Monitor]]

## 与其他日志聚合&监控工具的区别
与**flume**, **fluentd**, **logstash**区别：

* 日志收集配置和状态的管理: 

  flume, fluentd, logstash需要在日志所在机器添加日志收集配置项，并在本地启动服务，用于管理日志配置项和状态。
  
  logkafka将日志收集配置和收集状态保存在zookeeper节点中：logkafka监控相应的节点，当配置变动时，logkafka会自动拉取最新的日志配置项；logkafka会将所收集文件内的当前偏移记录在本地文件中，并定期将收集的状态信息上传到zookeeper。

* 日志收集的顺序性

  flume, fluentd, logstash的INPUT类型中都包含'tail'插件，但这些插件都是对扫描到的所有文件同时进行收集，不会考虑日志文件在时间上的顺序性。
  
  logkafka会按时间顺序扫描新的文件。

## 使用

此部分大部分为命令，所以请参考[英文文档](https://github.com/Qihoo360/logkafka#users-of-logkafka)。
  