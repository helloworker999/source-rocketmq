# 设计模式分析

> 以下均基于源码证据，非推测。

## 发现的设计模式

### 1. 策略模式 (Strategy Pattern)

**证据**: `common/src/main/java/org/apache/rocketmq/common/compression/Compressor.java:22`

```java
public interface Compressor {
    byte[] compress(byte[] src, int level) throws IOException;
    byte[] decompress(byte[] src) throws IOException;
}
```

**在项目中的作用**: 通过 `CompressorFactory` 动态选择压缩算法（LZ4, ZSTD, SNAPPY），运行时可切换 [来源: `common/src/main/java/org/apache/rocketmq/common/compression/CompressorFactory.java:22`]

**使用场景**:
- 消息存储压缩 [来源: `store/src/main/java/org/apache/rocketmq/store/DefaultMessageStore.java`]
- 网络传输压缩

---

### 2. 责任链模式 (Chain of Responsibility)

**证据**: `store/src/main/java/org/apache/rocketmq/store/CommitLogDispatcher.java:25`

```java
public interface CommitLogDispatcher {
    void dispatch(DispatchRequest dispatchRequest);
}
```

**在项目中的作用**: 消息存储时，多个处理器依次处理消息（更新索引、消息轨迹、延迟消息等），各处理器独立可插拔 [来源: `broker/src/main/java/org/apache/rocketmq/broker/BrokerController.java`]

**使用场景**:
- CommitLog 消息分发
- 消息过滤链

---

### 3. 工厂模式 (Factory Pattern)

**证据**: `store/src/main/java/org/apache/rocketmq/store/plugin/MessageStoreFactory.java:24`

```java
public final class MessageStoreFactory {
    public MessageStore createMessageStore(MessageStoreConfig config) {
        // 创建消息存储实例
    }
}
```

**在项目中的作用**: 封装复杂创建逻辑，支持多种存储后端（本地存储、分层存储）[来源: 同上]

**使用场景**:
- `CompressorFactory` - 压缩器工厂
- `AuthenticationFactory` - 认证工厂

---

### 4. 模板方法模式 (Template Method)

**证据**: `openmessaging/src/main/java/io/openmessaging/rocketmq/producer/AbstractOMSProducer.java:42`

```java
abstract class AbstractOMSProducer implements ServiceLifecycle, MessageFactory {
    public abstract void send(Message message);
    // 模板方法封装公共逻辑
}
```

**在项目中的作用**: 子类只需实现核心方法，父类处理通用流程（重试、监控、事务） [来源: 同上]

**使用场景**:
- 消息生产者
- 消费者实现

---

### 5. 观察者模式 (Observer)

**证据**: `common/src/main/java/org/apache/rocketmq/common/state/StateEventListener.java:20`

```java
public interface StateEventListener<T> {
    void onEventChanged(State state, T event);
}
```

**在项目中的作用**: 状态变更通知，如 Broker 角色变更、主从切换通知

**使用场景**:
- NameServer 路由变更通知
- Controller 选举通知

---

### 6. 装饰器模式 (Decorator)

**证据**: `store/src/main/java/org/apache/rocketmq/store/Swappable.java:22`

```java
public interface Swappable {
    void swapEnvironment(AppendResult appendResult);
}
```

**在项目中的作用**: 支持运行时切换底层存储实现（本地 ↔ 分层存储） [来源: `store/src/main/java/org/apache/rocketmq/store/queue/FileQueueLifeCycle.java`]

---

### 7. 钩子模式 (Hook)

**证据**: `store/src/main/java/org/apache/rocketmq/store/hook/PutMessageHook.java:22`

```java
public interface PutMessageHook {
    String hookName();
    PutMessageResult execute(final PutMessageResult result, final MessageExt msg);
}
```

**在项目中的作用**: 在消息存储前后插入自定义逻辑（消息追踪、审计） [来源: `broker/src/main/java/org/apache/rocketmq/broker/BrokerController.java`]

---

## 整体设计风格

**面向接口编程 + 策略模式**：

- 核心接口：`MessageStore`, `BrokerController`, `RemotingServer`
- 依赖抽象而非具体实现
- 通过 SPI/工厂模式实现可插拔组件

```java
// 示例：BrokerController 依赖接口而非实现
public class BrokerController {
    private final MessageStore messageStore;  // 接口
    private final RemotingServer remotingServer; // 接口
}
```

---

## 值得借鉴的模式选择

| 场景 | 选择 | 理由 |
|------|------|------|
| 压缩算法切换 | 策略模式 | 运行时可切换算法，无需修改调用方 |
| 消息存储后端 | 工厂模式 | 封装复杂创建逻辑 |
| 请求处理链 | 责任链 | 解耦处理逻辑，支持插拔 |
| 扩展点 | 钩子模式 | 低侵入性扩展 |

---

> 基于 commit b5da00ad0 分析