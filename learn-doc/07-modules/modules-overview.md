# 功能模块划分

## 模块全景图

```mermaid
graph TB
    subgraph 客户端层
        Producer[Producer]
        PushConsumer[Push Consumer]
        PullConsumer[Pull Consumer]
    end

    subgraph 代理层
        Broker[Broker]
        Proxy[Proxy - gRPC]
    end

    subgraph 路由层
        Namesrv[NameServer]
        Controller[Controller]
    end

    subgraph 存储层
        Store[Store]
        TieredStore[TieredStore]
    end

    subgraph 公共层
        Common[Common]
        Remoting[Remoting]
    end

    Producer --> Remoting
    PushConsumer --> Remoting
    PullConsumer --> Remoting
    Remoting --> Broker
    Proxy --> Broker
    Broker --> Store
    Broker --> Namesrv
    Broker --> Controller
    Store --> TieredStore
```

## 各功能模块详情

### 1. Broker 模块
| 属性 | 内容 |
|------|------|
| **目录** | `broker/` |
| **职责** | 消息存储、转发、请求处理、消费者管理 |
| **对外接口** | `BrokerController`, `BrokerOuterAPI` |
| **依赖模块** | `store`, `remoting`, `common`, `client` |
| **关键文件** | `BrokerController.java`, `BrokerStartup.java` |
| **入口** | `BrokerStartup.main()` at `broker/src/main/java/org/apache/rocketmq/broker/BrokerStartup.java:42` |

**核心功能点**：
- 消息接收与存储：`BrokerController.putMessage()` [broker/BrokerController.java]
- 消息发送：`SendMessageProcessor` [broker/processor/SendMessageProcessor.java]
- 消息消费：`PullMessageProcessor`, `PushMessageProcessor` [broker/processor/]
- 消费者offset管理：`ConsumerOffsetManager` [broker/offset/ConsumerOffsetManager.java]
- 事务消息：`TransactionManager` [broker/transaction/]

---

### 2. Store 模块
| 属性 | 内容 |
|------|------|
| **目录** | `store/` |
| **职责** | 消息持久化存储、消息索引、消息检索 |
| **对外接口** | `MessageStore` 接口 |
| **依赖模块** | `common`, `remoting` |
| **关键文件** | `DefaultMessageStore.java`, `CommitLog.java`, `ConsumeQueue.java` |
| **入口** | `DefaultMessageStore.<init>()` at `store/src/main/java/org/apache/rocketmq/store/DefaultMessageStore.java:180` |

**核心功能点**：
- 消息写入：`putMessage()` [DefaultMessageStore.java:360]
- 消息读取：`getMessage()` [DefaultMessageStore.java:560]
- CommitLog 管理：`CommitLog.java`
- ConsumeQueue 管理：`queue/ConsumeQueue.java`

---

### 3. Client 模块
| 属性 | 内容 |
|------|------|
| **目录** | `client/` |
| **职责** | 生产者/消费者客户端实现 |
| **对外接口** | `DefaultMQProducer`, `DefaultMQPushConsumer` |
| **依赖模块** | `remoting`, `common` |
| **关键文件** | `impl/producer/DefaultMQProducer.java`, `impl/consumer/DefaultMQPushConsumer.java` |

**核心功能点**：
- 生产消息：`DefaultMQProducer.send()` [client/impl/producer/DefaultMQProducer.java]
- 拉取消息：`DefaultMQPullConsumer.pull()` [client/impl/consumer/DefaultMQPullConsumer.java]
- 推送消息：`DefaultMQPushConsumer.consumeMessage()` [client/impl/consumer/DefaultMQPushConsumerImpl.java]

---

### 4. Remoting 模块
| 属性 | 内容 |
|------|------|
| **目录** | `remoting/` |
| **职责** | 网络通信（Netty 实现）、协议编解码 |
| **对外接口** | `RemotingServer`, `RemotingClient` |
| **依赖模块** | `common` |
| **关键文件** | `netty/NettyRemotingServer.java`, `netty/NettyRemotingClient.java` |

**核心功能点**：
- Netty 服务端：`NettyRemotingServer` [remoting/netty/NettyRemotingServer.java]
- Netty 客户端：`NettyRemotingClient` [remoting/netty/NettyRemotingClient.java]
- 协议定义：`protocol/header/` [remoting/protocol/header/]

---

### 5. NameServer 模块
| 属性 | 内容 |
|------|------|
| **目录** | `namesrv/` |
| **职责** | 路由注册与发现、Broker 管理 |
| **对外接口** | `NamesrvController` |
| **依赖模块** | `common`, `remoting`, `controller` |
| **关键文件** | `NamesrvController.java`, `NamesrvStartup.java` |

**核心功能点**：
- Broker 注册：`registerBroker()` [namesrv/NamesrvController.java]
- 路由查询：`getRouteInfoByTopic()` [namesrv/route/RouteInfoManager.java]

---

### 6. Controller 模块
| 属性 | 内容 |
|------|------|
| **目录** | `controller/` |
| **职责** | Controller 选举、主从切换、DLedger 集成 |
| **对外接口** | `Controller` 接口 |
| **依赖模块** | `common`, `remoting`, `jraft` |
| **关键文件** | `ControllerImpl.java` |

**核心功能点**：
- Controller 选举
- 主从切换
- 集群状态管理

---

### 7. Proxy 模块
| 属性 | 内容 |
|------|------|
| **目录** | `proxy/` |
| **职责** | gRPC 协议代理、兼容多协议 |
| **对外接口** | `ProxyController` |
| **依赖模块** | `broker`, `client`, `grpc` |

---

### 8. Common 模块
| 属性 | 内容 |
|------|------|
| **目录** | `common/` |
| **职责** | 公共数据模型、工具类、配置 |
| **关键文件** | `message/Message.java`, `utils/` |

---

## 模块通信方式

| 通信方式 | 示例 |
|---------|------|
| **同步 RPC** | Remoting 模块的 `invokeSync()` |
| **异步 RPC** | Remoting 模块的 `invokeAsync()` |
| **单向** | OneWay 消息发送 |
| **事件通知** | 路由变更通知（观察者模式）|

---

## 可扩展点

1. **消息存储后端**: 实现 `MessageStore` 接口
2. **消息压缩**: 实现 `Compressor` 接口
3. **消息过滤**: 实现 `MessageFilter` 接口
4. **消息分发**: 实现 `CommitLogDispatcher` 接口
5. **存储钩子**: 实现 `PutMessageHook` 接口

---

> 基于 commit b5da00ad0 分析