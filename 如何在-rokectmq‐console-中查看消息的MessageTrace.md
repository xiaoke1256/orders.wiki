在 broker.conf 中打开以下配置：

```
enableMsgTracePlugin = true
traceTopicEnable = true
traceRoleNames = PRODUCER,CONSUMER
```

然后在应用中（客户端）配置
```
rocketmq.producer.enable-msg-trace=true
```
消费端代码这样写：
```
@RocketMQMessageListener(topic = "3rdPay_post_payment", consumerGroup = "3rdPayPostPaymentGroup", enableMsgTrace=true)
```

消费轨迹中 traceType 字段取值如下：

1. Pub： 从生产者发送到Broker的轨迹
2. SubBefore：消息被消费者拉取后，执行业务逻辑前的轨迹
3. SubAfter：消息消费完成后（包括成功或失败）的轨迹。




