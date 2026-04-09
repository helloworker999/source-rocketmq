# 代码组织总览

## 目录结构

```
项目根/
├── auth/                 # 认证授权模块
├── broker/               # Broker 核心模块
│   └── src/main/java/org/apache/rocketmq/broker/
│       ├── BrokerController.java   # Broker 控制器
│       ├── processor/              # 处理器(请求处理)
│       └── transaction/            # 事务消息
├── client/               # 客户端模块
│   └── src/main/java/org/apache/rocketmq/client/
│       ├── impl/                   # 实现类
│       │   ├── consumer/            # 消费者实现
│       │   └── producer/            # 生产者实现
│       └── consumer/                # 消费者接口
├── common/               # 公共模块
│   └── src/main/java/org/apache/rocketmq/common/
│       ├── message/                 # 消息模型
│       └── utils/                   # 工具类
├── controller/           # Controller 模块 (DLedger)
├── namesrv/              # NameServer 模块
├── proxy/                # Proxy 模块 (gRPC)
├── remoting/             # 远程通信模块
│   └── src/main/java/org/apache/rocketmq/remoting/
│       ├── protocol/
│       │   ├── header/              # 请求头定义
│       │   └── body/                # 响应体定义
│       └── netty/                   # Netty 实现
├── store/                # 消息存储模块
│   └── src/main/java/org/apache/rocketmq/store/
│       ├── config/                  # 存储配置
│       ├── queue/                    # 队列实现
│       └── DefaultMessageStore.java # 存储核心
├── tieredstore/          # 消息存储分层 (冷热分离)
├── container/             # Broker 容器
├── filter/               # 消息过滤
├── srvutil/              # 工具类
├── tools/                # 管理工具
├── example/              # 示例代码
├── distribution/         # 发行包
│   ├── bin/              # 启动脚本
│   └── conf/            # 配置文件
└── docs/                # 文档
```

## 文件职责速查表

| 文件路径 | 核心功能 | 关键类/函数 |
|---------|---------|-----------|
| `broker/BrokerController.java` | Broker 生命周期管理 | `start()`, `shutdown()` |
| `broker/processor/*.java` | 处理各类请求 | `RequestProcessor` 接口 |
| `store/DefaultMessageStore.java` | 消息存储核心 | `putMessage()`, `getMessage()` |
| `store/queue/*.java` | 队列存储实现 | `ConsumeQueue`, `CommitLog` |
| `client/impl/producer/DefaultMQProducer.java` | 生产者实现 | `send()`, `sendMessage()` |
| `client/impl/consumer/DefaultMQPullConsumer.java` | 拉取消费者 | `pull()` |
| `client/impl/consumer/DefaultMQPushConsumer.java` | 推送消费者 | `consumeMessage()` |
| `remoting/netty/NettyRemotingServer.java` | Netty 服务端 | `registerProcessor()` |
| `remoting/netty/NettyRemotingClient.java` | Netty 客户端 | `invokeAsync()` |
| `namesrv/NamesrvController.java` | NameServer 控制器 | `start()`, `registerBroker()` |
| `controller/Controller.java` | Controller 实现 | `becomeLeader()` |
| `common/message/MessageExt.java` | 消息扩展 | 消息属性封装 |

## 代码分层架构

```mermaid
graph TB
    subgraph Client Layer
        Producer[Producer]
        Consumer[Consumer]
    end

    subgraph Protocol Layer
        Remoting[rocketmq-remoting]
        gRPC[gRPC]
    end

    subgraph Broker Layer
        Broker[rocketmq-broker]
        Filter[rocketmq-filter]
        Auth[rocketmq-auth]
    end

    subgraph Storage Layer
        Store[rocketmq-store]
        TieredStore[rocketmq-tieredstore]
    end

    subgraph Controller Layer
        Controller[rocketmq-controller]
    end

    subgraph Namesrv Layer
        Namesrv[rocketmq-namesrv]
    end

    subgraph Common Layer
        Common[rocketmq-common]
    end

    Producer --> Remoting
    Consumer --> Remoting
    Remoting --> Broker
    Broker --> Store
    Broker --> Controller
    Broker --> Namesrv
    gRPC --> Proxy
    Proxy --> Broker
```

## 模块间依赖关系

```mermaid
graph LR
    Client[Client] --> Remoting
    Remoting --> Broker
    Remoting --> Namesrv
    Broker --> Store
    Broker --> Common
    Broker --> Controller
    Common --> Remoting
    Proxy --> Broker
    Proxy --> Client
```

---

> 基于 commit b5da00ad0 分析