# 编译、运行、部署指南

## 环境要求

- **JDK**: JDK 8 或更高版本 (1.8+)
- **Maven**: 3.6.0+ (推荐)
- **操作系统**: macOS / Linux / Windows

> 来源: `README.md:40`, `pom.xml:93`

## 本地开发

### 安装依赖

```bash
# 克隆项目
git clone https://github.com/apache/rocketmq.git
cd rocketmq
```

### 编译构建

```bash
# 完整构建（跳过测试）
mvn -Prelease-all -DskipTests -Dspotbugs.skip=true clean install -U
# 来源: .github/workflows/push-ci.yml:33

# 仅编译打包
mvn -Prelease -DskipTests clean package -U
# 来源: .github/workflows/push-ci.yml:228
```

### 运行

#### 1. 启动 NameServer

```bash
# Linux/macOS
bash distribution/bin/mqnamesrv

# Windows
cmd distribution/bin/mqnamesrv.cmd
```

#### 2. 启动 Broker

```bash
# Linux/macOS
bash distribution/bin/mqbroker -n localhost:9876

# Windows
cmd distribution/bin/mqbroker.cmd -n localhost:9876
```

#### 3. 发送/接收消息测试

```bash
# 设置 ROCKEYMQ_HOME
export ROCKETMQ_HOME=$(pwd)/distribution

# 生产消息
bash distribution/bin/tools.sh org.apache.rocketmq.example.quickstart.Producer

# 消费消息
bash distribution/bin/tools.sh org.apache.rocketmq.example.quickstart.Consumer
```

### 运行测试

```bash
# 单元测试
mvn test

# 集成测试
mvn verify

# 运行特定模块测试
mvn test -pl broker -am

# 运行 Benchmark (性能测试)
mvn test -pl namesrv -Dtest=*Benchmark*
```

## 构建产物

### 产出目录

| 模块 | 产物位置 | 说明 |
|------|---------|------|
| broker | `broker/target/` | broker 模块 jar |
| store | `store/target/` | 存储模块 jar |
| client | `client/target/` | 客户端 jar |
| common | `common/target/` | 公共模块 jar |
| namesrv | `distribution/` | 完整发行包 |

### 发行包结构

```
distribution/
├── bin/
│   ├── mqbroker        # Broker 启动脚本
│   ├── mqnamesrv       # NameServer 启动脚本
│   ├── mqadmin        # 管理工具
│   └── tools.sh       # 示例工具
├── conf/
│   ├── broker.conf    # Broker 配置
│   ├── logback_xxx.xml # 日志配置
│   └── namesrv.conf   # NameServer 配置
└── target/
    └── rocketmq-all-5.4.0/
```

## Docker 部署

⚠️ **注意**: RocketMQ 5.4.0 源码中未包含 Dockerfile，需要使用官方镜像或从 `rocketmq-docker` 仓库构建。

```bash
# 官方镜像部署示例
docker run -d -p 9876:9876 -p 10911:10911 \
  --name rocketmq \
  apache/rocketmq:5.4.0 \
  sh mqnamesrv

docker run -d -p 10911:10911 -p 10909:10909 \
  --name rocketmq-broker \
  --link rocketmq:namesrv \
  -e "NAMESRV_ADDR=namesrv:9876" \
  apache/rocketmq:5.4.0 \
  sh mqbroker
```

## CI/CD 流水线

### GitHub Actions 工作流

| 工作流 | 触发条件 | 关键任务 |
|--------|---------|---------|
| `push-ci.yml` | push to develop | 编译、单元测试、E2E 测试 |
| `pr-ci.yml` | PR | 代码检查、编译、单元测试 |
| `integration-test.yml` | 定时/手动 | 集成测试 |
| `coverage.yml` | 定时 | 覆盖率报告 |
| `e2e-test.yml` | PR/手动 | E2E 测试 |

### 编译命令 (CI)

```bash
# CI 标准构建
mvn -Prelease-all -DskipTests -Dspotbugs.skip=true clean install -U
# 来源: .github/workflows/push-ci.yml:33
```

### 代码质量检查

```bash
# SpotBugs
mvn spotbugs:check

# Checkstyle
mvn checkstyle:check

# Rat License Check
mvn rat:check
```

---

> 基于 commit b5da00ad0 分析