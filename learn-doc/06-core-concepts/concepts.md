# 核心概念与领域模型

## 概念术语表

| 术语 | 定义 | 对应代码 | 说明 |
|------|------|---------|------|
| **Topic** | 消息主题，消息的第一级分类 | `common/message/Message.java:30` | 生产者发送、消费者订阅的基本单元 |
| **Tag** | 消息标签，Topic 下的二级分类 | `MessageConst.PROPERTY_TAGS` | 用于消息过滤 |
| **Key** | 消息索引键 | `MessageConst.PROPERTY_KEYS` | 用于消息检索 |
| **Queue** | 消息队列，Topic 的物理分片 | `common/message/MessageQueue.java` | 一个 Topic 可有多个 Queue |
| **Message** | 消息实体 | `common/message/Message.java:27` | 包含 topic, body, properties |
| **MessageExt** | 消息扩展 | `common/message/MessageExt.java` | 增加 queueId, offset, storeSize 等 |
| **Broker** | 消息存储节点 | `broker/BrokerController.java` | 负责消息存储、转发 |
| **NameServer** | 路由注册中心 | `namesrv/NamesrvController.java` | 管理 Broker 路由信息 |
| **Producer** | 消息生产者 | `client/impl/producer/DefaultMQProducer.java` | 发送消息到 Broker |
| **Consumer** | 消息消费者 | `client/impl/consumer/DefaultMQPushConsumer.java` | 从 Broker 拉取消息 |
| **CommitLog** | 消息存储文件 | `store/CommitLog.java` | 顺序写磁盘的消息文件 |
| **ConsumeQueue** | 消费队列 | `store/queue/ConsumeQueue.java` | 消息索引文件 |

## 核心数据模型

### Message (消息)

```java
// 来源: common/src/main/java/org/apache/rocketmq/common/message/Message.java:27
public class Message implements Serializable {
    private String topic;              // 主题
    private int flag;                  // 标志
    private Map<String, String> properties; // 属性
    private byte[] body;               // 消息体
    private String transactionId;      // 事务ID
}
```

**关键字段解释**：

| 字段 | 类型 | 含义 |
|------|------|------|
| topic | String | 消息主题 |
| flag | int | 消息标志位 |
| properties | Map | 扩展属性（tags, keys, delayTime 等） |
| body | byte[] | 消息内容 |

### MessageExt (消息扩展)

```java
// 来源: common/src/main/java/org/apache/rocketmq/common/message/MessageExt.java
public class MessageExt extends Message {
    private long queueOffset;          // 队列偏移量
    private long storeSize;            // 存储大小
    private long storeTimestamp;       // 存储时间
    private long bornTimestamp;        // 产生时间
    private String storeHost;          // 存储地址
    private String bornHost;           // 产生地址
    private int queueId;               // 队列ID
    private int commitLogOffset;       // CommitLog 偏移量
}
```

### MessageQueue (消息队列)

```java
// 来源: common/src/main/java/org/apache/rocketmq/common/message/MessageQueue.java
public class MessageQueue implements Comparable<MessageQueue>, Serializable {
    private String topic;
    private String brokerName;
    private int queueId;
    private long commitLogMinOffset;
    private long commitLogMaxOffset;
}
```

## 模型之间的关系

```mermaid
erDiagram
    Topic ||--o{ MessageQueue : "contains"
    MessageQueue ||--o{ MessageExt : "stores"
    MessageExt ||--o{ CommitLog : "indexed by"
    Broker ||--o{ MessageQueue : "hosts"
    Producer ||--o{ Topic : "sends to"
    Consumer ||--o{ Topic : "subscribes"
    Consumer ||--o{ MessageQueue : "pulls from"
```

## 项目的核心抽象

### MessageStore 接口

```java
// 来源: store/src/main/java/org/apache/rocketmq/store/MessageStore.java:58
public interface MessageStore {
    // 存储消息
    PutMessageResult putMessage(MessageExtBrokerInner msg);

    // 获取消息
    GetMessageResult getMessage(String group, String topic, int queueId, long offset, int maxMsgNums, MessageFilter messageFilter);

    // 获取消息总数
    long getMaxOffset(String topic, int queueId);

    // 获取最早消息时间戳
    long getEarliestMessageTime(String topic, int queueId);
}
```

**统领实现**：
- `DefaultMessageStore` - 本地存储
- `TieredMessageStore` - 分层存储

### RemotingServer 接口

```java
// 来源: remoting/src/main/java/org/apache/rocketmq/remoting/netty/NettyRemotingServer.java
public interface RemotingServer extends RemotingService {
    void registerProcessor(int requestCode, NettyRequestProcessor processor, ExecutorService executor);
}
```

## 领域边界

RocketMQ 专注 **消息队列** 领域：

- ✅ 消息发送/接收
- ✅ 消息持久化存储
- ✅ 消息订阅/发布
- ✅ 消息顺序性保证
- ✅ 消息事务
- ✅ 消息延迟/定时
- ✅ 消息过滤

- ❌ 不做：消息计算/处理（交由 Flink 等流处理框架）
- ❌ 不做：消息长期存储（归档）
- ❌ 不做：消息搜索/分析（ES 场景）

---

> 基于 commit b5da00ad0 分析