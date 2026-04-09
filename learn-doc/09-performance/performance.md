# 性能优化分析

## 优化策略总览

| 优化类型 | 具体手段 | 代码位置 | 效果 |
|---------|---------|---------|------|
| **内存映射** | MappedByteBuffer 直接映射文件 | `store/MappedFile.java` | 零拷贝 |
| **顺序写** | CommitLog 顺序写入磁盘 | `store/CommitLog.java` | 写入性能最大化 |
| **内存池** | TransientStorePool 预分配堆外内存 | `store/TransientStorePool.java:31` | 减少 GC 抖动 |
| **分段锁** | TopicQueueLock 分段锁 | `store/TopicQueueLock.java:25` | 减少写竞争 |
| **并发消费** | 多线程并行消费 | `client/impl/consumer/DefaultMQPushConsumerImpl.java` | 提升消费吞吐 |
| **批量处理** | 批量消息发送/消费 | `store/DefaultMessageStore.java:209` | 减少网络开销 |
| **预热** | MappedFile 预热 | `store/MappedFile.java` | 避免缺页中断 |

---

## 详细分析

### 1. 内存映射文件 (MappedByteBuffer)

**位置**: `store/src/main/java/org/apache/rocketmq/store/MappedFile.java`

**问题**: 传统 IO 需要在内核空间和用户空间之间拷贝数据

**方案**: 使用 `FileChannel.map()` 将文件直接映射到内存

```java
// 来源: store/src/main/java/org/apache/rocketmq/store/MappedFile.java
this.mappedByteBuffer = channel.map(FileChannel.MapMode.READ_WRITE, 0, fileSize);
```

**效果**: 写入时直接写内存，由操作系统异步刷盘

---

### 2. 顺序写 CommitLog

**位置**: `store/src/main/java/org/apache/rocketmq/store/CommitLog.java`

**问题**: 随机写磁盘性能差

**方案**: 所有消息追加到同一个 CommitLog 文件，顺序写入

```java
// 来源: store/src/main/java/org/apache/rocketmq/store/CommitLog.java
// 消息顺序写入
```

**效果**: 顺序写速度接近内存随机写

---

### 3. 内存池 TransientStorePool

**位置**: `store/src/main/java/org/apache/rocketmq/store/TransientStorePool.java:31`

**问题**: 频繁分配/释放堆外内存导致 GC 开销

**方案**: 预分配固定数量 (poolSize) 的堆外内存池

```java
// 来源: store/src/main/java/org/apache/rocketmq/store/TransientStorePool.java:31
public class TransientStorePool {
    private final int poolSize;
    private final int fileSize;
    private final EnergeticMemoryPool pool;
}
```

**效果**: 减少 GC 暂停，提升写入延迟

---

### 4. 分段锁 TopicQueueLock

**位置**: `store/src/main/java/org/apache/rocketmq/store/TopicQueueLock.java:25`

**问题**: 全局锁限制并发

**方案**: 按 Topic+Queue 分段加锁

```java
// 来源: store/src/main/java/org/apache/rocketmq/store/TopicQueueLock.java:25
public class TopicQueueLock {
    private final List<Lock> lockList;

    public Lock getLock(final String topicQueueKey) {
        return this.lockList.get((topicQueueKey.hashCode() & 0x7fffffff) % this.size);
    }
}
```

**效果**: 同一 Broker 内多个 Topic 可并发写入

---

### 5. 批量消息处理

**位置**: `store/src/main/java/org/apache/rocketmq/store/DefaultMessageStore.java:209`

```java
private final ConcurrentLinkedQueue<BatchDispatchRequest> batchDispatchRequestQueue = new ConcurrentLinkedQueue<>();
```

**方案**: 支持批量发送、批量消费

**效果**: 减少网络往返次数

---

## 并发模型

RocketMQ 采用 **Producer → Broker → Consumer** 三层架构：

- **Broker**: 多线程处理请求
  - `SendMessageProcessor` 处理发送
  - `PullMessageProcessor` 处理拉取
- **Consumer**: 线程池并行消费
- **NameServer**: 无状态路由服务

---

## I/O 策略

| 操作 | 策略 | 代码位置 |
|------|------|---------|
| 消息写入 | 内存映射 + 异步刷盘 | `MappedFile.java` |
| 消息读取 | 直接读内存映射 | `DefaultMessageStore.getMessage()` |
| 网络传输 | Netty 异步 IO | `remoting/netty/NettyRemotingServer.java` |
| 磁盘刷盘 | 异步/同步可选 | `broker.conf:flushDiskType` |

---

## Benchmark

项目中包含基准测试：

```bash
# 运行 JMH 基准测试
mvn test -pl namesrv -Dtest=*Benchmark*
```

基准测试位置: `namesrv/src/test/java/org/apache/rocketmq/namesrv/`

---

## 已知性能瓶颈 / TODO

| 位置 | 问题描述 |
|------|---------|
| `store/ConsumeQueue.java:1230` | 重启后 min offset 可能被错误设置为 0 |
| `store/CommitLog.java:360` | 可考虑预加载更多 commit-log 文件到内存 |
| `broker/SendMessageProcessor.java:535` | 批量消息部分失败处理待完善 |
| `client/DefaultMQPushConsumerImpl.java:533` | Pop 模式顺序消费待实现 |

---

> 基于 commit b5da00ad0 分析