# 面试官：Kafka 会丢消息吗？

![图片](../../%E5%85%AC%E5%85%B1%E9%85%8D%E5%9B%BE/wx_58c391afb30f6c280541f4f3.png)

图解学习网站：[https://xiaolincoding.com](https://mp.weixin.qq.com/s?__biz=MzUxODAzNDg4NQ==&mid=2247507000&idx=1&sn=c045101b45dd70ec37f9b81361b09f14&scene=21#wechat_redirect)

Kafka 会丢失信息吗？

许多开发人员普遍认为，Kafka 的设计本身就能保证不会丢失消息。然而，**Kafka 架构和配置的细微差别会导致消息的丢失**。我们需要了解它如何以及何时可能丢失消息，并防止此类情况的发生。

下图显示了消息在 Kafka 的生命周期中可能丢失的场景。

![图片](../../%E5%85%AC%E5%85%B1%E9%85%8D%E5%9B%BE/wx_c77cef85fd9aba7afbaf432b.gif)

## 01 生产者（Producer）

当我们调用 producer.send() 发送消息时，消息不会直接发送到代理。

消息发送过程涉及**两个线程和一个队列**：

1. 应用程序线程
2. 消息累加器
3. 发送线程（I/O 线程）

我们需要为生产者配置适当的 "acks "和 "retries"，以确保消息被发送到代理。

## 02 消息代理（Broker）

当代理集群正常运行时，它不应该丢失消息。但是，我们需要了解哪些极端情况可能会导致消息丢失：

1. 为了提高 I/O 吞吐量，消息通常会异步刷到磁盘上，因此如果实例在刷新之前宕机，消息就会丢失。
2. Kafka 集群中的副本需要正确配置，以保持数据的有效副本。数据同步的确定性非常重要。

## 03 消费者（Consumer）

Kafka 提供了不同的提交消息的方式。自动提交可能会在实际处理记录之前确认对记录的处理。当消费者在处理过程中宕机时，有些记录可能永远不会被处理。

一个好的做法是将同步提交和异步提交结合起来，在处理消息的循环中使用**异步提交**以提高吞吐量，在异常处理中使用**同步提交**以确保最后的偏移始终被提交。

下图是这个方法的伪代码：

```
try {  
    while (true) {  
    ConsumerRecords<String, String> records = consumer.poll(Duration.ofMillis(1000));  
  
    for (ConsumerRecord<String, String> record : records) {  
        // process records one by one  
    }  
  
    consumer.commitAsync();  
    }  
} catch (Exception e){  
    // exception handling   
} finally {  
    try {  
        consumer.commitSync();  
    } finally {  
        consumer.close();  
    }        
}
```

*-------- 往期阅读 --------*

[真香！想冲得物去了！](http://mp.weixin.qq.com/s?__biz=MzUxODAzNDg4NQ==&mid=2247534598&idx=1&sn=10509d797fbf49c561d5253a957b090f&chksm=f98d0caccefa85baacc4e9eff7721a7748294249f8faf382961090071b7a526946871bc38572&scene=21#wechat_redirect)

[阿里二面凉了，难蹦。。。](http://mp.weixin.qq.com/s?__biz=MzUxODAzNDg4NQ==&mid=2247534394&idx=1&sn=5b05aecf7c914104ba8c44a0dd56940f&chksm=f98d0390cefa8a860d1ab94ad961c054ca7f0807226c0a58eca19dc278f95521a0106510cbe6&scene=21#wechat_redirect)

[泪崩，中厂一面也要输了。。。](http://mp.weixin.qq.com/s?__biz=MzUxODAzNDg4NQ==&mid=2247534553&idx=1&sn=1191c9fd4f802f4365df39b4b3d17779&chksm=f98d0373cefa8a65daa7075ce3485c1722bf9e8dbe79d4bb44074f6e263a22632baf9d85bb44&scene=21#wechat_redirect)