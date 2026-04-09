# 特殊数据结构分析

## 自定义数据结构

### 1. MappedFileQueue (映射文件队列)

**位置**: `store/src/main/java/org/apache/rocketmq/store/MappedFileQueue.java:40`
**类型**: 队列 + 内存映射

```java
public class MappedFileQueue implements Swappable {
    private final String storePath;
    private final int mappedFileSize;
    private final CopyOnWriteArrayList<MappedFile> mappedFiles;
    private final MappedFileAllocationService allocationService;
}
```

**设计动机**: 使用内存映射文件 (MappedByteBuffer) 实现高效顺序读写，避免传统 IO 的内核/用户空间拷贝

**时间复杂度**:
- 写入: O(1)
- 读取: O(1) 通过 offset 直接定位

**使用场景**: CommitLog、ConsumeQueue 存储

---

### 2. MappedFile (映射文件)

**位置**: `store/src/main/java/org/apache/rocketmq/store/MappedFile.java`
**类型**: 内存映射文件封装

```java
public class MappedFile extends ReferenceObject {
    private static final int OS_PAGE_SIZE = 1024 * 4;
    private final ByteBuffer writeBuffer;  // 写缓冲
    private final ByteBuffer readBuffer;   // 读缓冲（内存映射）
    private final MappedByteBuffer mappedByteBuffer;
    private long fileFromOffset;           // 文件起始偏移
    private long position;                 // 当前写位置
}
```

**设计动机**: 封装 JDK MappedByteBuffer，提供统一的读写接口，支持预热、锁竞争优化

---

### 3. TransientStorePool (瞬态存储池)

**位置**: `store/src/main/java/org/apache/rocketmq/store/TransientStorePool.java:31`
**类型**: 内存池

```java
public class TransientStorePool {
    private final int poolSize;
    private final int fileSize;
    private final EnergeticMemoryPool pool;
}
```

**设计动机**: 预先分配堆外内存池，避免 GC 抖动，提升写入性能

---

### 4. TopicQueueLock (主题队列锁)

**位置**: `store/src/main/java/org/apache/rocketmq/store/TopicQueueLock.java:25`
**类型**: 分段锁

```java
public class TopicQueueLock {
    private final List<Lock> lockList;
    private final int size;

    public Lock getLock(final String topicQueueKey) {
        return this.lockList.get((topicQueueKey.hashCode() & 0x7fffffff) % this.size);
    }
}
```

**设计动机**: 分段锁减少同一 Broker 内多 Topic 写入竞争

**时间复杂度**: O(1)

---

### 5. SelectMappedBufferResult

**位置**: `store/src/main/java/org/apache/rocketmq/store/SelectMappedBufferResult.java:22`
**类型**: 缓冲区结果封装

```java
public class SelectMappedBufferResult {
    private long startOffset;
    private ByteBuffer byteBuffer;
    private int size;
    private MappedFile mappedFile;
}
```

**使用场景**: 消息读取时返回的缓冲区引用

---

## 并发数据结构

### 1. PutMessageSpinLock (自旋锁)

**位置**: `store/src/main/java/org/apache/rocketmq/store/PutMessageSpinLock.java:24`

```java
public class PutMessageSpinLock implements PutMessageLock {
    private AtomicBoolean putMessageSpinLock = new AtomicBoolean(true);
}
```

**用途**: 消息写入锁，可选择自旋锁或重入锁

---

### 2. PutMessageReentrantLock (重入锁)

**位置**: `store/src/main/java/org/apache/rocketmq/store/PutMessageReentrantLock.java:24`

```java
public class PutMessageReentrantLock implements PutMessageLock {
    private ReentrantLock putMessageNormalLock = new ReentrantLock();
}
```

---

## 缓存结构

### 1. CommitLog 缓存

RocketMQ 使用 **MappedByteBuffer** 直接映射文件，无额外缓存层

### 2. ConsumeQueue 缓存

使用 `ByteBuffer` 作为读缓存

---

## 特殊设计：DLedger

**位置**: `store/dledger/DLedgerCommitLog.java`
**类型**: 分布式日志 + Raft 共识

DLedger (Distributed Ledger) 是 RocketMQ 的高可用组件：
- 基于 SOFA JRaft 实现
- 支持 Leader 选举
- 支持日志复制

---

## 性能关键点

1. **零拷贝**: 使用 `FileChannel.transferTo()` 或内存映射
2. **顺序写**: CommitLog 顺序写入
3. **并发读**: 多个消费者可同时读取同一消息
4. **分段锁**: 减少写竞争

---

> 基于 commit b5da00ad0 分析