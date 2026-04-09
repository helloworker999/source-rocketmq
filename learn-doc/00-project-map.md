# 项目全景地图

## 项目概述

**Apache RocketMQ 5.4.0** 是分布式消息队列 + 流处理平台。

### 是什么

RocketMQ 是一个**分布式消息队列**，主要用于：

| 功能 | 说明 |
|------|------|
| **消息发送/接收** | 生产者发送消息，消费者订阅消费 |
| **消息持久化** | 消息存储到磁盘，保证不丢失 |
| **消息订阅发布** | 支持 Topic 模式，一对多/多对多 |
| **顺序消息** | 按发送顺序消费 |
| **事务消息** | 支持分布式事务（半消息 + 回查） |
| **延迟/定时消息** | 支持指定时间投递 |
| **消息过滤** | 服务端 Tag/SQL 过滤 |
| **负载均衡** | 多消费者负载消费 |

### 典型使用场景

- **异步解耦**: 订单系统 → 消息队列 → 库存/物流/通知
- **削峰填谷**: 流量高峰时消息堆积，平滑处理
- **分布式事务**: 跨服务的数据一致性
- **日志收集**: ELK 中的消息通道
- **事件驱动**: 事件驱动的微服务架构

同类产品：Kafka、RabbitMQ

---

## 系统架构图

```
┌─────────────────────────────────────────────────────────────────┐
│                         客户端层                                 │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────────┐ │
│  │   Producer  │  │   Consumer  │  │      Console           │ │
│  │   (生产者)   │  │   (消费者)   │  │    (管理控制台)         │ │
│  └─────────────┘  └─────────────┘  └─────────────────────────┘ │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                      Remoting 通信层                             │
│              (Netty 4.1.119 + 自定义协议)                         │
└─────────────────────────────────────────────────────────────────┘
                              │
              ┌───────────────┼───────────────┐
              ▼               ▼               ▼
┌─────────────────┐ ┌─────────────┐ ┌─────────────────┐
│   NameServer    │ │   Broker    │ │   Controller    │
│   (路由中心)     │ │  (存储节点)  │ │  (主从选举)      │
│   无状态         │ │  有状态       │ │  DLedger/JRaft  │
└─────────────────┘ └─────────────┘ └─────────────────┘
              │               │               │
              │        ┌──────┴──────┐        │
              │        ▼             ▼        │
              │  ┌─────────┐  ┌─────────┐    │
              │  │  Store  │  │ Filter  │    │
              │  │ (存储)   │  │ (过滤)   │    │
              │  └─────────┘  └─────────┘    │
              │        │                      │
              │  ┌─────────┐  ┌─────────┐    │
              │  │ CommitLog│  │ConsumeQ │    │
              │  │ (消息本体)│  │(消费队列)│    │
              │  └─────────┘  └─────────┘    │
              │                              │
              └──────────────────────────────┘
```

### 组件说明

| 组件 | 目录 | 职责 |
|------|------|------|
| **Producer** | `client/` | 消息生产者 |
| **Consumer** | `client/` | 消息消费者 |
| **Console** | - | 管理控制台 |
| **Remoting** | `remoting/` | Netty 网络通信 |
| **NameServer** | `namesrv/` | 路由注册中心，无状态 |
| **Broker** | `broker/` | 消息存储节点，有状态 |
| **Controller** | `controller/` | 主从选举 (DLedger/JRaft) |
| **Store** | `store/` | 消息持久化存储 |
| **CommitLog** | `store/` | 消息本体，顺序写 |
| **ConsumeQueue** | `store/` | 消费索引文件 |
| **Filter** | `filter/` | 服务端消息过滤 |

---

## 各组件职责

### 1. NameServer (路由中心)

```
位置: namesrv/
入口: NamesrvStartup.main()

职责:
├── Broker 注册与发现
├── 路由信息管理 (Topic -> Broker 映射)
└── 心跳检测 (Broker 存活状态)
```

**特点**: 无状态，可部署多个，客户端本地缓存路由

### 2. Broker (存储节点)

```
位置: broker/
入口: BrokerStartup.main()
核心: BrokerController.java

职责:
├── 消息存储 (CommitLog)
├── 消息索引 (ConsumeQueue)
├── 消息收发处理
├── 消费者管理 (Offset)
├── 消息过滤
└── 事务消息处理
```

**存储结构**:
```
Broker/
├── CommitLog/        # 消息本体（顺序写）
│   └── 0000000000...00000
├── ConsumeQueue/    # 消费队列索引
│   └── topic/queue/
├── Index/           # 消息索引（按 key 查找）
└── abort            # 是否异常停止标记
```

### 3. Client (客户端)

```
位置: client/

Producer:
├── DefaultMQProducer      # 同步发送
├── TransactionMQProducer  # 事务消息
└── OnewayProducer        # 单向发送

Consumer:
├── DefaultMQPushConsumer  # 推模式（自动拉取）
├── DefaultMQPullConsumer  # 拉模式（手动拉取）
└── MQConsumerInner        # 内部接口
```

### 4. Controller (主从控制)

```
位置: controller/
实现: DLedger / JRaft

职责:
├── Controller 选举
├── 主从切换 (Master/Slave)
├── 集群状态管理
└── 数据同步协调
```

### 5. Proxy (协议代理)

```
位置: proxy/
协议: gRPC

职责:
├── 多协议兼容
├── 协议转换
└── 流量管控
```

---

## 核心流程

### 消息发送流程
```
Producer.send()
    │
    ▼
NameServer 获取路由
    │
    ▼
Remoting 发送到 Broker
    │
    ├── 写入 TransientStorePool (内存)
    ├── 写入 CommitLog (磁盘)
    ├── 分发到 ConsumeQueue
    └── 返回结果
```

### 消息消费流程
```
Consumer 订阅 Topic
    │
    ▼
NameServer 获取路由
    │
    ▼
从 Broker 拉取消息 (Pull)
    │
    ├── 读取 ConsumeQueue (索引)
    ├── 读取 CommitLog (消息本体)
    └── 投递到消费线程池
```

---

## 高可用机制

| 机制 | 实现 |
|------|------|
| **NameServer 高可用** | 多实例，无状态 |
| **Broker 高可用** | 主从复制 (同步/异步) |
| **Controller 高可用** | DLedger Raft 选举 |
| **消息不丢失** | 同步刷盘 + 主从复制 |

---

## 性能数据

| 指标 | 数值 | 条件 |
|------|------|------|
| **写入吞吐** | 100W+ QPS | 单 Broker，顺序写 + 内存映射 |
| **读取吞吐** | 50W+ QPS | 并发读取 |
| **延迟** | 1-3ms | 异步刷盘，本地读取 |
| **单文件** | 1GB | CommitLog 单文件大小 |

### 性能关键设计

```
┌─────────────────────────────────────────────────────────┐
│  写入路径优化                                            │
├─────────────────────────────────────────────────────────┤
│  1. 顺序写 → 磁盘顺序追加，接近内存速度                   │
│  2. 内存映射 → MappedByteBuffer，零拷贝                 │
│  3. 内存池 → TransientStorePool，预分配减少 GC           │
│  4. 分段锁 → TopicQueueLock，不同 Topic 并发写入          │
│  5. 异步刷盘 → 先写内存，后台异步刷盘                     │
└─────────────────────────────────────────────────────────┘
```

### 扩容方式

```
水平扩容（加 Broker） → 提升吞吐
垂直扩容（升配置）    → 提升单机性能
分区（增加 Queue）   → 提升并发能力
```

---

## 分析规模与策略

| 指标 | 值 |
|------|---|
| 源文件数 | ~2100 Java 文件 |
| 代码量 | 大型项目 |
| 分析策略 | 聚焦核心模块 (broker, store, client, remoting) |

---

## 各维度关键发现

### 维度 01：技术栈
- Netty 4.1.119 网络通信
- SLF4J + Logback 日志
- JRaft 分布式共识
- 内存映射文件存储

### 维度 02：构建
- Maven 多模块构建
- GitHub Actions CI/CD
- `mvn -Prelease-all -DskipTests clean install`

### 维度 03：配置
- `distribution/conf/broker.conf` 配置文件
- 支持命令行参数覆盖
- 环境变量 + System.getProperty() 读取

### 维度 04：代码结构
- 20+ 子模块
- Broker/Store/Client/Remoting/Namesrv/Controller/Proxy

### 维度 05：设计模式
- 策略模式 (压缩算法)
- 责任链模式 (消息分发)
- 工厂模式 (MessageStore)
- 模板方法 (AbstractOMSProducer)

### 维度 06：核心概念
- Message / MessageExt / MessageQueue
- CommitLog / ConsumeQueue
- Topic / Tag / Key

### 维度 07：模块划分
- Broker: 消息存储/转发
- Store: 持久化存储
- Client: 生产者/消费者
- Remoting: 网络通信

### 维度 08：数据结构
- MappedFileQueue (内存映射队列)
- TransientStorePool (内存池)
- TopicQueueLock (分段锁)

### 维度 09：性能
- 顺序写 + 内存映射
- 预分配内存池
- 分段锁减少竞争

### 维度 10：学习点
- 消息存储架构
- DLedger 高可用
- 多层存储扩展

### 维度 11：错误处理
- 异常层次: RuntimeException / Exception
- PutMessageResult 封装结果
- 完善的异常类型体系

---

## 文档导航索引

| 文档 | 内容 |
|------|------|
| `01-tech-stack/tech-and-deps.md` | 技术栈与依赖 |
| `02-build-run-deploy/build-run-deploy.md` | 构建运行部署 |
| `03-config/config-guide.md` | 配置详解 |
| `04-code-structure/overview.md` | 代码组织 |
| `05-design-patterns/patterns.md` | 设计模式 |
| `06-core-concepts/concepts.md` | 核心概念 |
| `07-modules/modules-overview.md` | 模块划分 |
| `08-data-structures/data-structures.md` | 数据结构 |
| `09-performance/performance.md` | 性能优化 |
| `10-learning-points/highlights.md` | 值得学习的设计点 |
| `11-error-and-testing/error-handling.md` | 错误处理 |
| `11-error-and-testing/testing-strategy.md` | 测试体系 |

---

## 推荐源码阅读顺序

1. **`common/message/Message.java`** — 消息模型
2. **`store/CommitLog.java`** — 存储核心
3. **`store/DefaultMessageStore.java`** — 存储门面
4. **`broker/BrokerController.java`** — Broker 核心
5. **`remoting/netty/NettyRemotingServer.java`** — 网络通信
6. **`client/impl/producer/DefaultMQProducer.java`** — 生产者

---

> 基于 commit b5da00ad0 分析
> 分析时间: 2026-03-21
> 分析工具: c-learn-code skill