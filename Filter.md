## 正则过滤器

  目前，我们支持正则表达式过滤器。可以通过命令行工具或kafka-manager添加**regex\_filter\_pattern**，默认值为空，即，无过滤器。

  正则表达式遵循PCRE2。

  被过滤器丢弃的消息会被记录为debug日志。如果需要，我们会增加新的属性**regex\_filter\_log\_path**，丢弃的消息会记录到其对应的文件中。