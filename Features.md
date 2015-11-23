# [[过滤器|Filters]]
# [[日志|Log]]

  
### Monitor

The Monitor will check collecting information periodically.

#### monitoring with ```Default``` Monitor

The ```Default``` will check for **Not Collecting** or **Lagging (collection were stuck or too slow)**, and print all alarming information to terminal.

* Monitor all configs

```
php tools/log_config.php --monitor --monitor_name=Default \
                         --zookeeper_connect=127.0.0.1:2181
```

* Monitor all configs with specified logkafka_id

```
php tools/log_config.php --monitor --monitor_name=Default \
                         --zookeeper_connect=127.0.0.1:2181 \
                         --logkafka_id=test.qihoo.net
```

* Monitor all configs with specified logkafka_id and log path

```
php tools/log_config.php --monitor --monitor_name=Default \
                         --zookeeper_connect=127.0.0.1:2181 \
                         --logkafka_id=test.qihoo.net \
                         --log_path=/usr/local/apache2/logs/access_log.%Y%m%d
```

#### How to write you won monitor

Create a file ```tools/plugin/Monitor<YourMonitorName>.php```

In this file, Add a class ```Monitor<YourMonitorName>```, extents ```Monitor```, and implements the function ```public function mon($zookeeper_connect, $logkafka_id, $path_pattern, $collectionInfo)```

Then, you can use it by command

```
php tools/log_config.php --monitor --monitor_name=<YourMonitorName> \
                         --zookeeper_connect=127.0.0.1:2181
```

#### Other Monitor Options

|   Option            |     Default      |    Description  |
|---------------------|------------------|-----------------|
| monitor_max_count   |        0         |  Specify checking max count, if setting it to 0, the monitor will keep checking |
| monitor_interval_ms |       3000       |  Specify checking interval.  |

Examples:

```
php tools/log_config.php --monitor --monitor_name=Default \
                         --monitor_max_count=3 \
                         --monitor_interval_ms=3000 \
                         --zookeeper_connect=127.0.0.1:2181
```