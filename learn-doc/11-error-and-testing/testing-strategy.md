# 测试体系分析

## 测试分层与规模

| 层次 | 目录 | 文件数 | 框架 | 说明 |
|------|------|--------|------|------|
| 单元测试 | `*/src/test/java/` | 数百个 | JUnit 4 + Mockito | 各模块独立测试 |
| 集成测试 | `test/src/test/java/` | 数十个 | JUnit 4 | 跨模块集成测试 |
| E2E 测试 | - | - | - | 通过 GitHub Actions 运行 |

**测试框架版本**:
- JUnit: 4.13.2 [pom.xml:147]
- Mockito: 4.11.0 [pom.xml:150]

## 如何运行测试

```bash
# 单元测试
mvn test

# 跳过单元测试
mvn -DskipTests clean install

# 集成测试
mvn verify

# 运行特定模块测试
mvn test -pl broker -am

# 运行特定测试类
mvn test -Dtest=CommitLogTest
```

## Mock / Stub 策略

RocketMQ 使用 **Mockito** 进行 Mock：

```java
// 来源: broker/src/test/java/org/apache/rocketmq/broker/BrokerControllerTest.java
@Mock
private MessageStore messageStore;

@Before
public void init() {
    MockitoAnnotations.initMocks(this);
}
```

**外部依赖隔离方式**：
- 使用 `@Mock` 模拟 `MessageStore`, `RemotingServer`
- 使用 `MQMock` 模拟 MQ 组件

## 典型测试用例解读

### 1. CommitLog 测试

**位置**: `store/src/test/java/org/apache/rocketmq/store/CommitLogTest.java`

测试消息写入和读取的完整性

### 2. BrokerController 测试

**位置**: `broker/src/test/java/org/apache/rocketmq/broker/BrokerControllerTest.java`

测试 Broker 启动、关闭、请求处理

## 测试数据管理

- 使用临时目录作为测试数据目录
- 使用 `FileTestUtil` 创建测试文件

## 覆盖率目标与 CI 门禁

通过 GitHub Actions 自动运行：

```yaml
# 来源: .github/workflows/coverage.yml
- name: Coverage
  run: mvn jacoco:report
```

CI 触发条件：
- Push 到 develop 分支
- Pull Request

---

> 基于 commit b5da00ad0 分析