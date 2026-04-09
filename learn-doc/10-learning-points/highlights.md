# 值得学习的设计点

> 基于对 RocketMQ 5.4.0 全量源码分析后的提炼，每条均有代码依据。

## 架构层面

### 🏆 1. 消息存储架构：顺序写 + 内存映射

**代码位置**: `store/src/main/java/org/apache/rocketmq/store/CommitLog.java`

**是什么**: 所有消息追加写入单一 CommitLog 文件，通过 MappedByteBuffer 映射到内存

**为什么好**:
- 顺序写磁盘，接近内存速度
- 内存映射实现零拷贝
- 通过 ConsumeQueue 索引实现随机读

**如何借鉴**:
```java
// 核心思路：顺序写 + 索引
// 1. 数据文件顺序追加
// 2. 索引文件记录位置
// 3. 内存映射加速读写
```

---

### 🏆 2. 高可用：DLedger Controller

**代码位置**: `controller/src/main/java/org/apache/rocketmq/controller/ControllerImpl.java`

**是什么**: 基于 JRaft 实现 Controller 选举和日志复制

**为什么好**:
- 自动主从切换
- 数据强一致性
- 无需依赖 ZooKeeper

**如何借鉴**:
```java
// 使用 JRaft 实现分布式一致性
// Leader 选举 + 日志复制
```

---

### 🏆 3. 可扩展存储：多层存储架构

**代码位置**: `store/src/main/java/org/apache/rocketmq/store/MessageStore.java` (接口)
**实现**: `store/tieredstore/TieredMessageStore.java`

**是什么**: 支持本地存储和分层存储（冷热分离）

**为什么好**:
- 热数据在内存/SSD
- 冷数据自动下沉到对象存储
- 成本优化

---

## 工程实践层面

### 🔧 1. 模块化设计

**代码位置**: 多模块 Maven 结构

**是什么**: 20+ 子模块，按职责分离

**为什么好**:
- 各模块独立演进
- 依赖清晰
- 支持按需引入

---

### 🔧 2. 请求处理链路

**代码位置**: `broker/src/main/java/org/apache/rocketmq/broker/processor/`

**是什么**: 每个请求类型对应一个 Processor

**为什么好**:
- 职责单一
- 易于扩展
- 代码可读性强

---

### 🔧 3. 配置热加载

**代码位置**: `broker/src/main/java/org/apache/rocketmq/broker/BrokerController.java`

**是什么**: 支持运行时更新配置

**如何借鉴**:
```java
// 通过 Configuration 管理配置
// 支持 -c 参数指定配置文件
```

---

## 代码风格层面

### ✨ 1. 清晰的接口定义

**代码位置**: `store/src/main/java/org/apache/rocketmq/store/MessageStore.java:58`

```java
public interface MessageStore {
    PutMessageResult putMessage(MessageExtBrokerInner msg);
    GetMessageResult getMessage(...);
    // 简洁的接口定义
}
```

**为什么好**: 接口职责清晰，实现者可灵活扩展

---

### ✨ 2. 完善的 Hook 机制

**代码位置**: `store/src/main/java/org/apache/rocketmq/store/hook/PutMessageHook.java:22`

```java
public interface PutMessageHook {
    String hookName();
    PutMessageResult execute(final PutMessageResult result, final MessageExt msg);
}
```

**为什么好**: 低侵入扩展消息存储流程

---

## 踩过的坑 / 反模式警示

### ⚠️ 1. 批量消息部分失败处理

**位置**: `broker/src/main/java/org/apache/rocketmq/broker/processor/SendMessageProcessor.java:535`

```java
// TODO process partial failures of batch message
```

**教训**: 批量操作需要考虑部分失败场景

---

### ⚠️ 2. 内存映射文件预热

**位置**: `store/src/main/java/org/apache/rocketmq/store/MappedFile.java`

```java
// 需要手动 touch() 预热，避免缺页中断
```

---

## 推荐阅读路径

按此顺序阅读，能在最短时间内领会 RocketMQ 精髓：

1. **`common/src/main/java/org/apache/rocketmq/common/message/Message.java`** — 消息模型
2. **`store/src/main/java/org/apache/rocketmq/store/CommitLog.java`** — 存储核心
3. **`store/src/main/java/org/apache/rocketmq/store/DefaultMessageStore.java`** — 存储门面
4. **`broker/src/main/java/org/apache/rocketmq/broker/BrokerController.java`** — Broker 核心
5. **`remoting/src/main/java/org/apache/rocketmq/remoting/netty/NettyRemotingServer.java`** — 网络通信
6. **`client/src/main/java/org/apache/rocketmq/client/impl/producer/DefaultMQProducer.java`** — 生产者实现

---

> 基于 commit b5da00ad0 分析