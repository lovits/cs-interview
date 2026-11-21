# 面试官：Kafka 百万消息积压如何处理？

![图片](../../%E5%85%AC%E5%85%B1%E9%85%8D%E5%9B%BE/wx_58c391afb30f6c280541f4f3.png)

图解学习网站：[https://xiaolincoding.com](https://mp.weixin.qq.com/s?__biz=MzUxODAzNDg4NQ==&mid=2247507000&idx=1&sn=c045101b45dd70ec37f9b81361b09f14&scene=21#wechat_redirect)

大家在日常开发中，是否处理过**大批量消息积压的问题**呢？

> 它一般由于**代码bug（比如消费逻辑处理有误）**、或者生产者的生产速度大于消费者的消费速度（如大促、抢购等活动期间导致消息数量激增，**或者消费者处理速度极慢**），就可能导致生产环境出现百万、甚至千万的消息积压。

![图片](../../%E5%85%AC%E5%85%B1%E9%85%8D%E5%9B%BE/wx_75b11feaddc5b9eed4911c36.png)

那么，假设发生kafka百万消息堆积，如何解决呢？

* 先排查是不是bug，如果是，要快速修复
* 优化消费者代码逻辑
* 临时紧急扩容，新建临时topic

## 1. 先排查是不是bug，如果是，要快速修复

遇到消息积压问题时，我们需要先排查，**是不是有bug产生了**,比如消费者未正确提交偏移量（Offset）。

> 消费者在处理完消息后未提交偏移量，导致重复消费或消费停滞。进而形成大量消息积压。

给个**伪代码反例**：

```
while (true) {  
    ConsumerRecords<String, String> records = consumer.poll(Duration.ofMillis(100));  
    for (ConsumerRecord<String, String> record : records) {  
        process(record);  
        // 未提交偏移量  
    }  
}
```

在处理完消息后，要正确提交偏移量。

```
while (true) {  
    ConsumerRecords<String, String> records = consumer.poll(Duration.ofMillis(100));  
    for (ConsumerRecord<String, String> record : records) {  
        process(record);  
    }  
    //提交偏移量  
    consumer.commitSync();  
}
```

## 2. 优化消费者代码逻辑

如果不是bug，那就可能是消费者速度不给力，导致的消息积压。我们可以优化一下消费者代码逻辑。

![图片](../../%E5%85%AC%E5%85%B1%E9%85%8D%E5%9B%BE/wx_0fbc47ec3e6f5760e0c4803e.png)

图片

可以使用**多线程处理**，可以减少每条消息的处理时间（比如减少不必要的计算），从而提高消息处理速度。

假设消费者有**两台**机器，消费者代码优化前是，1秒处理100条消息。代码优化后，**l秒可以处理消息500条**。

一个小时，可以处理消息：2\* 500 \* 3600 = 3600 000

可以发现，如果累积了3百多万消息的话，处理完也要一个小时。如果是生产环境，一些**比较敏感或者特殊**的业务，**是不允许很长的时间延迟的。**

## 3. 临时紧急扩容，新建临时topic

业务紧急的话，我们可以临时紧急扩容，新建临时topic。

比如原来的topic 只有两个partition分区，因为**消费者处理很耗时等操作**，导致了百万消息积压，这时候需要紧急快速处理。

这时候，消费者的代码，我们可以做一些调整，就是不再处理其他业务操作。而是**新建临时的topic**，把消息转发到临时的topic，并且partition 分区增加到原来的 10倍

![图片](../../%E5%85%AC%E5%85%B1%E9%85%8D%E5%9B%BE/wx_514c85371eb6a1e89fcc41c1.png)

然后我们原来消费者业务逻辑处理的代码，放在新的临时消息那里处理。

![图片](../../%E5%85%AC%E5%85%B1%E9%85%8D%E5%9B%BE/wx_f1eea76d58df47c720321b00.png)

等快速消费完积压数据之后，得恢复原先部署的架构，下掉临时消费者，重新用原先的 consumer 机器来消费消息。

## 最后

对于线上kafka 消息大量积压的问题，我总结了这几点：

* 我们要做好监控和告警，**当消息积压到一定程度的时候，就要告警，通知负责人**，提前处理。
* 不要上来就新建临时topic，去快速处理大量积压问题。**应该先排查是不是bug，优化消费者的代码**。
* 如果消息设置了超时时间，因为百万消息积压，**没来得及处理就过期清理，可以设置定时任务拉起来重发一下**。

**推荐阅读：**

[面试官：Kafka 会丢消息吗？](http://mp.weixin.qq.com/s?__biz=MzUxODAzNDg4NQ==&mid=2247534617&idx=2&sn=d5bdcbd608d8d15d5330714c032df8fa&chksm=f98d0cb3cefa85a5fa983b06063b9702e2df5406c4870a84c3a2913ce5f3a342956fad4d8203&scene=21#wechat_redirect)

[面试官：RocketMQ 和 Kafka 有什么区别？](http://mp.weixin.qq.com/s?__biz=MzUxODAzNDg4NQ==&mid=2247535325&idx=2&sn=bcab1f79880ea654c753aebe2c0006a7&chksm=f98d0e77cefa876168f11f59af88ffdd13bacfbd719f805b36de7a7f8aabb458af278db1fda0&scene=21#wechat_redirect)

[面试官：RocketMQ 为什么性能不如 Kafka？](http://mp.weixin.qq.com/s?__biz=MzUxODAzNDg4NQ==&mid=2247540667&idx=2&sn=5843f9659d91ba28cf05126672548ebe&chksm=f98d1b11cefa920738aeca7c435415e408a1b3f806628bdc21a7fa5077d30fe1f466c90e58c3&scene=21#wechat_redirect)

[面试官：你说说 Kafka 为什么是高性能的？](http://mp.weixin.qq.com/s?__biz=MzUxODAzNDg4NQ==&mid=2247534717&idx=2&sn=804859d964b7415325c7fe265692a04a&chksm=f98d0cd7cefa85c11b29ef8715e9e4d681929e01bc6d3bc12d8524dd073f8a544804327acc61&scene=21#wechat_redirect)