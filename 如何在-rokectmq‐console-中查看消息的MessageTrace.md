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


