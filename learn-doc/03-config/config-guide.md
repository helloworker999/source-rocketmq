# 配置文件详解

## 配置文件清单

| 文件 | 格式 | 用途 |
|------|------|------|
| `distribution/conf/broker.conf` | Properties | Broker 运行时配置 |
| `distribution/conf/namesrv.conf` | Properties | NameServer 配置 |
| `distribution/conf/logback_xxx.xml` | XML | 日志配置 |

## 配置加载机制

RocketMQ 配置加载采用 **多层优先级** 机制：

1. **代码默认值** → `Config.java` 类中的字段默认值
2. **配置文件** → `distribution/conf/*.conf`
3. **命令行参数** → 启动时传入 `-c config.conf`
4. **环境变量** → 通过 `System.getProperty()` 读取
5. **编程注入** → 通过 setter 方法动态设置

核心配置加载代码位置：
- `broker/src/main/java/org/apache/rocketmq/broker/BrokerController.java:300-450`
- `store/src/main/java/org/apache/rocketmq/store/config/MessageStoreConfig.java:27-100`

## 配置项详解

### Broker 配置组

| 配置项 | 类型 | 默认值 | 必填 | 说明 | 代码位置 |
|--------|------|--------|------|------|---------|
| `brokerClusterName` | String | DefaultCluster | 是 | Broker 集群名称 | `broker.conf:16` |
| `brokerName` | String | - | 是 | Broker 名称 | `broker.conf:17` |
| `brokerId` | long | 0 | 是 | Broker ID (0=Master) | `broker.conf:18` |
| `deleteWhen` | String | 04 | 否 | 几点删除文件 | `broker.conf:19` |
| `fileReservedTime` | int | 48 | 否 | 文件保留时间(小时) | `broker.conf:20` |
| `brokerRole` | String | ASYNC_MASTER | 否 | 角色(ASYNC_MASTER/SLAVE) | `broker.conf:21` |
| `flushDiskType` | String | ASYNC_FLUSH | 否 | 刷盘类型 | `broker.conf:22` |

### MessageStore 配置组

| 配置项 | 类型 | 默认值 | 必填 | 说明 | 代码位置 |
|--------|------|--------|------|------|---------|
| `storePathRootDir` | String | ~/store | 是 | 存储根目录 | `MessageStoreConfig.java:33` |
| `storePathCommitLog` | String | null | 否 | CommitLog 目录 | `MessageStoreConfig.java:37` |
| `mappedFileSizeCommitLog` | int | 1GB | 否 | 单个 CommitLog 文件大小 | `MessageStoreConfig.java:52` |
| `timerWheelEnable` | boolean | true | 否 | 是否启用定时消息 | `MessageStoreConfig.java:84` |
| `timerPrecisionMs` | int | 1000 | 否 | 定时精度(毫秒) | `MessageStoreConfig.java:71` |

## 环境变量

| 变量名 | 默认值 | 说明 | 代码位置 |
|--------|--------|------|---------|
| `ROCKETMQ_HOME` | - | RocketMQ 安装目录 | 启动脚本 |
| `NAMESRV_ADDR` | - | NameServer 地址 | `mqnamesrv` 脚本 |
| `rocketmq.broker.multiPathSplitter` | , | 多路径分隔符 | `MessageStoreConfig.java:29` |

## 配置验证逻辑

Broker 配置在启动时会被验证：

```java
// broker/src/main/java/org/apache/rocketmq/broker/BrokerController.java:420
if (StringUtils.isEmpty(brokerConfig.getBrokerClusterName())) {
    throw new IllegalArgumentException("brokerClusterName is empty");
}
```

## 示例配置

### broker.conf 完整示例

```properties
# 集群配置
brokerClusterName = DefaultCluster
brokerName = broker-a
brokerId = 0

# 存储配置
deleteWhen = 04
fileReservedTime = 48
storePathRootDir = /data/rocketmq/store

# 角色配置
brokerRole = ASYNC_MASTER
flushDiskType = ASYNC_FLUSH

# 网络配置
listenPort = 10911
haListenPort = 10912

# 消费配置
maxOffset = 1000000
```

---

> 基于 commit b5da00ad0 分析