# 技术栈与依赖分析

## 语言与运行时

| 语言 | 版本要求 | 文件数 | 来源 |
|------|---------|--------|------|
| Java | JDK 8+ (1.8) | ~2100 | `pom.xml:93` |

> RocketMQ 5.4.0 要求 JDK 8 或更高版本 [README.md:40]

## 核心框架与库

### 网络通信

| 依赖 | 版本 | 用途 | 引用位置 |
|------|------|------|---------|
| netty-all | 4.1.119.Final | 高性能 NIO 网络通信 | `pom.xml:104,682-683` |
| netty-tcnative | 2.0.53.Final | OpenSSL 加速 | `pom.xml:105` |
| grpc-netty-shaded | - | gRPC 协议支持 | `common/pom.xml` |
| grpc-protobuf | - | Protobuf 序列化 | `proxy/pom.xml` |
| grpc-stub | - | gRPC Stub | `proxy/pom.xml` |

### 日志框架

| 依赖 | 版本 | 用途 | 引用位置 |
|------|------|------|---------|
| slf4j-api | 2.0.3 | 日志门面 | `pom.xml:119` |
| rocketmq-shaded-slf4j-api-bridge | 1.0.0 | SLF4J 桥接 | `pom.xml:120` |
| rocketmq-logback-classic | (阿里云 shaded) | Logback 实现 | `broker/pom.xml` |
| jul-to-slf4j | 2.0.6 | JDK 日志桥接 | `pom.xml:140` |

### 测试框架

| 依赖 | 版本 | 用途 | 引用位置 |
|------|------|------|---------|
| junit | 4.13.2 | 单元测试 | `pom.xml:147` |
| mockito-junit-jupiter | 4.11.0 | Mock 框架 | `pom.xml:150` |
| s3mock-junit4 | 2.11.0 | S3 模拟 | `pom.xml:154` |

### 序列化框架

| 依赖 | 版本 | 用途 | 引用位置 |
|------|------|------|---------|
| fastjson | 1.2.83 | JSON 序列化 | `pom.xml:107` |
| fastjson2 | 2.0.43 | JSON 序列化 V2 | `pom.xml:108` |
| jackson-databind | 2.13.4.2 | JSON 序列化 | `pom.xml:143` |
| protobuf-java | 3.20.1 | Protobuf 序列化 | `pom.xml:132` |

### 缓存

| 依赖 | 版本 | 用途 | 引用位置 |
|------|------|------|---------|
| caffeine | 2.9.3 | 高性能本地缓存 | `pom.xml:135` |
| concurrentlinkedhashmap-lru | - | LRU 缓存实现 | `broker/pom.xml` |

### 工具库

| 依赖 | 版本 | 用途 | 引用位置 |
|------|------|------|---------|
| guava | 32.0.1-jre | Google 工具库 | `store/pom.xml` |
| commons-lang3 | 3.12.0 | Apache 工具库 | `pom.xml:103` |
| commons-io | - | IO 工具 | `broker/pom.xml` |
| javassist | - | 字节码增强 | `broker/pom.xml` |
| bouncycastle | - | 加密库 | `broker/pom.xml` |

### 分布式组件

| 依赖 | 版本 | 用途 | 引用位置 |
|------|------|------|---------|
| jraft-core | (SOFA) | 分布式共识 Raft | `controller/pom.xml` |
| dledger | - | 分布式日志 | `store/pom.xml` |
| disruptor | (conversantmedia) | 高性能队列 | `store/pom.xml` |

### 压缩

| 依赖 | 版本 | 用途 | 引用位置 |
|------|------|------|---------|
| lz4-java | - | 快速压缩 | `common/pom.xml` |
| zstd-jni | - | 高压缩比 | `common/pom.xml` |

### 可观测性

| 依赖 | 版本 | 用途 | 引用位置 |
|------|------|------|---------|
| opentracing-api | - | 链路追踪 | `client/pom.xml` |
| opentelemetry | - | 指标/ tracing | `common/pom.xml` |

## 依赖分层图

```mermaid
graph TB
    subgraph 核心依赖
        JDK[JDK 8+]
    end

    subgraph 网络层
        Netty[netty 4.1.119]
        gRPC[gRPC]
    end

    subgraph 消息存储
        Store[rocketmq-store]
        DLedger[DLedger]
        Disruptor[Disruptor]
    end

    subgraph 分布式共识
        JRaft[jraft-core]
    end

    subgraph 通信层
        Remoting[rocketmq-remoting]
    end

    subgraph 业务层
        Broker[rocketmq-broker]
        Client[rocketmq-client]
        Namesrv[rocketmq-namesrv]
        Controller[rocketmq-controller]
        Proxy[rocketmq-proxy]
    end

    subgraph 工具层
        Log[slf4j/logback]
        JSON[fastjson/jackson]
        Cache[caffeine]
        Guava[guava]
    end

    subgraph 测试
        JUnit[junit 4.13]
        Mockito[mockito]
    end

    JDK --> Netty
    JDK --> Log
    Netty --> Remoting
    Netty --> gRPC
    Remoting --> Broker
    Remoting --> Client
    DLedger --> Store
    Disruptor --> Store
    JRaft --> Controller
    Store --> Broker
    Broker --> Proxy
    Client --> Proxy
    JSON --> Broker
    JSON --> Client
    Cache --> Broker
    Guava --> Store
    JUnit --> Broker
    JUnit --> Store
```

## 外部服务依赖

RocketMQ 核心系统**不依赖外部服务**，完全自包含：

- **存储**: 使用本地文件系统 + 内存映射 (MappedByteBuffer)
- **分布式共识**: 内置 DLedger / JRaft
- **缓存**: 内存 Caffeine/LinkedHashMap

⚠️ **可选依赖**（非必须）:
- **监控**: Prometheus (通过 OpenTelemetry)
- **追踪**: Jaeger / Zipkin (通过 OpenTracing)

## 依赖管理方式

### 多模块 Maven 项目

RocketMQ 采用 **Maven 多模块** 结构：

```
rocketmq-all (pom packaging)
├── auth/
├── broker/
├── client/
├── common/
├── container/
├── controller/
├── example/
├── filter/
├── namesrv/
├── openmessaging/
├── proxy/
├── remoting/
├── srvutil/
├── store/
├── tiered-store/
├── test/
└── tools/
```

### 版本管理

- 父 pom.xml 统一管理版本 [pom.xml:90-150]
- 子模块通过 `dependencyManagement` 引用 [pom.xml:577-674]
- 使用 `flatten-maven-plugin` 支持版本插值

---

> 基于 commit b5da00ad0 分析