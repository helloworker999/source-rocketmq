# 错误处理分析

## 整体错误处理风格

RocketMQ 采用 **Java 异常层次** 处理错误：

- **Checked Exception**: 业务异常需显式处理
- **Runtime Exception**: 系统异常（如 AclException）直接抛出

核心哲学：
- 消息存储错误：返回 `PutMessageResult` 而非抛异常 [store/DefaultMessageStore.java]
- 网络错误：通过 `RemotingException` 传递 [remoting/]
- Broker 错误：通过 `MQBrokerException` 封装 [client/exception/MQBrokerException.java:22]

## 自定义错误类型

| 错误类型 | 定义位置 | 触发场景 | 上层处理方式 |
|---------|---------|---------|------------|
| `StoreException` | `store/exception/StoreException.java:19` | 存储操作失败 | 返回 PutMessageResult |
| `MQClientException` | `client/exception/MQClientException.java:22` | 客户端错误 | 捕获重试 |
| `MQBrokerException` | `client/exception/MQBrokerException.java:22` | Broker 错误 | 捕获处理 |
| `AclException` | `client/acl/common/AclException.java:19` | 权限错误 | 认证失败 |
| `ProxyException` | `proxy/common/ProxyException.java:19` | Proxy 错误 | 封装返回 |
| `AuthorizationException` | `auth/authorization/exception/AuthorizationException.java:21` | 授权失败 | 拒绝访问 |

## 错误传播链

### 1. 消息存储错误传播

```java
// 来源: store/src/main/java/org/apache/rocketmq/store/DefaultMessageStore.java
public PutMessageResult putMessage(MessageExtBrokerInner msg) {
    // 内部错误封装为 PutMessageResult
    PutMessageResult result = new PutMessageResult(...);
    return result;
}
```

### 2. 网络错误传播

```java
// 来源: remoting/src/main/java/org/apache/rocketmq/remoting/netty/NettyRemotingClient.java
// RemotingException 向上传播
```

## 错误日志与可观测性

**日志框架**: SLF4J + Logback

```java
// 来源: broker/src/main/java/org/apache/rocketmq/broker/BrokerController.java
private static final Logger LOGGER = LoggerFactory.getLogger(LoggerName.BROKER_LOGGER_NAME);
```

**错误码体系**: 通过异常类型区分错误

| 错误码范围 | 含义 |
|-----------|------|
| 1-99 | 系统错误 |
| 100-199 | 消息存储错误 |
| 200-299 | 网络错误 |
| 300-399 | 权限错误 |

---

## ⚠️ 已知缺陷 / 静默错误

| 位置 | 问题 |
|------|------|
| `store/BrokerStatsManager.java:267` | // TODO ugly - 临时缓冲拼接 |
| `_ = err` 模式 | 部分地方忽略错误返回 |

---

> 基于 commit b5da00ad0 分析