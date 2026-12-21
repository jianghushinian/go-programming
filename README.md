<p align="center">
  <img src="./assets/imgs/cover.png" width="220" alt="《Go语言程序设计——基础·技巧·应用》封面">
</p>

<h1 align="center">《Go语言程序设计——基础·技巧·应用》</h1>

<p align="center">书籍配套源码 · 清华大学出版社出版</p>

<p align="center">王佳兴（<a href="https://jianghushinian.cn/about/">@江湖十年</a>）、孔令飞 编著</p>

<p align="center">
  <a href="https://github.com/jianghushinian/go-programming"><img src="https://img.shields.io/badge/GitHub-go--programming-181717?logo=github&logoColor=white" alt="GitHub 仓库"></a>
  <img src="https://img.shields.io/badge/Go-1.27-00ADD8?logo=go&logoColor=white" alt="Go 1.27">
  <img src="https://img.shields.io/badge/release-v0.0.1-blue" alt="v0.0.1">
  <a href="./LICENSE"><img src="https://img.shields.io/badge/license-MIT-green" alt="MIT License"></a>
</p>

## 关于本书

《Go语言程序设计——基础·技巧·应用》是一本面向 Go 语言学习者和一线开发者的实践指南，内容涵盖语言基础、错误处理、并发编程、数据库操作、日志处理、测试工程实践、常用设计模式与工程实践。

## 章节目录

| 章节 | 源码目录 | 主要内容 |
| --- | --- | --- |
| 第 1 章 深入 Go 语言 | [`ch1/`](./ch1) | 结构体内存对齐、空结构体惯用法、go:embed、go:linkname、迭代器、GOMAXPROCS、context |
| 第 2 章 错误处理 | [`ch2/`](./ch2) | 异常与错误模型、defer / panic / recover、错误处理实践、pkg/errors |
| 第 3 章 并发编程 | [`ch3/`](./ch3) | sync.Mutex / sync.RWMutex、sync.Cond、sync.Once、sync.WaitGroup、sync/atomic、sync.Map、sync.Pool、errgroup.Group、singleflight.Group、semaphore.Weighted |
| 第 4 章 操作数据库 | [`ch4/`](./ch4) | database/sql、sqlx、GORM |
| 第 5 章 日志处理 | [`ch5/`](./ch5) | 标准库 log、logrus、zap、slog |
| 第 6 章 测试工程实践 | [`ch6/`](./ch6) | 单元 / 基准 / 示例 / 模糊 / 并发测试（synctest）、测试覆盖率、gotests、HTTP / MySQL / Redis / 文件依赖、可测试的代码 |
| 第 7 章 Go 常用设计模式 | [`ch7/`](./ch7) | 单例、装饰器、选项、适配器、建造者 |
| 第 8 章 工程实践 | [`ch8/`](./ch8) | 项目布局、pflag、Viper、Cobra、优雅退出、cron、Redsync、CronX 分布式任务系统 |

## 配套资源

| 资源 | 位置 |
| --- | --- |
| 源码仓库 | <https://github.com/jianghushinian/go-programming> |
| 各章示例源码 | `ch1/` ~ `ch8/` |
| 各章配套 PPT | [`assets/ppt/`](./assets/ppt) |
| 书籍封面 | [`assets/imgs/cover.png`](./assets/imgs/cover.png) |

本书第一版对应的源码版本为 `v0.0.1`。

## 快速开始

### 环境要求

- Go 1.27.0 及以上，以 [`go.mod`](./go.mod) 为准
- Docker（第 4 章数据库示例、第 8 章 CronX 项目）
- MySQL / Redis（第 6 章部分集成测试）

### 验证环境

```shell
$ go run main.go
《Go语言程序设计——基础·技巧·应用》
```

### 运行示例

每章的示例以子目录为单位组织。包含 `main` 函数的示例可直接运行，例如书中第一个示例：

```shell
$ go run ch1/struct/struct_size.go
T1 size: 32
T2 size: 24
```

其余示例为库代码或测试，可进入对应目录运行测试：

```shell
$ cd chN/xxx/
$ go test ./...
```

部分章节需要先启动依赖服务：

```shell
# 第 4 章：启动 MariaDB
$ cd ch4
$ docker compose up -d

# 第 6 章：数据库 / Redis 相关测试需要对应的服务
```

第 8 章的 CronX 是一个完整的分布式任务系统，拥有独立的 `go.mod`，需要单独进入目录运行：

```shell
$ cd ch8/cronx
$ make help   # 查看可用命令
$ make build
```

更详细的本地调试与 Kubernetes 部署说明见 [`ch8/cronx/README.md`](./ch8/cronx/README.md)。

## 勘误

由于时间和个人知识所限，书籍和源码中难免存在疏漏与错误，期待读者朋友们的反馈。接受任何批评、指正和认可，与君同行，共同进步。

提交勘误请[新建 Issue](https://github.com/jianghushinian/go-programming/issues/new?template=errata.md)，并尽量注明**章节、页码、原文与建议更正**，方便定位和确认。

以下为勘误列表：

| 章节 | 页码 | 原文 | 更正 | 反馈者 |
| --- | --- | --- | --- | --- |
| - | - | - | - | - |

## 交流与反馈

欢迎关注公众号「Go编程世界」，也欢迎添加作者微信。添加时请备注「加群」，我会拉你进书籍交流群。

<p align="center">
  <img src="./assets/imgs/wechat-official-account.png" height="260" alt="公众号：Go编程世界">
  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
  <img src="./assets/imgs/wechat-personal-padded.png" height="260" alt="作者微信：江湖十年">
</p>

<p align="center">公众号　｜　作者微信</p>

## 支持作者

用爱发电。本书及配套源码，皆为「古法写作」，纯手工打造。

如果你觉得这本书物超所值，或者你看了盗版书并觉得有帮助，欢迎小额赞赏，请作者喝杯咖啡。

<p align="center">
  <img src="./assets/imgs/wechat-reward.png" width="240" alt="微信赞赏码：请作者喝杯咖啡">
  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
  <img src="./assets/imgs/alipay-card.png" width="240" alt="支付宝付款码">
</p>

<p align="center">微信赞赏　｜　支付宝</p>

## 许可证

本项目基于 [MIT License](./LICENSE) 开源。

## 致谢

在此感谢本书写作过程中所有帮助过我的人。
