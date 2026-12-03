<p align="center">
  <img src="app/FastShell/Assets.xcassets/AppIcon.appiconset/AppIcon-128.png" alt="FastShell 图标" width="96" height="96">
</p>

<h1 align="center">FastShell</h1>
<p align="center"><strong>一个不止 Shell 的 Shell 工具</strong></p>
<p align="center">Apple Silicon · macOS 14+ · <a href="README_US.md">English</a></p>

把本地终端、SSH、SFTP、数据库和 Windows 远程桌面放进同一个 macOS 工作台。从终端排查服务，到编辑远端配置、查询数据库，不必来回切换应用。

## 同一个工作台，五种用法

| 你要做的事 | FastShell 提供什么 |
| --- | --- |
| **打开本地终端** | 多标签、左右分屏和终端查找。把本地命令与远端会话并排放在手边。 |
| **管理 SSH 服务器** | 密码或 OpenSSH 私钥登录、SSH 跳板、本地端口转发，以及 Linux 服务器的 CPU、内存、磁盘和网络概况。 |
| **传输或编辑远端文件** | 双栏 SFTP、拖放与批量传输、独立传输中心。双击文本可直接编辑，无后缀文本也能识别；可同时打开多个文件，较大的文件按段编辑。 |
| **查询和编辑数据库** | 支持 MySQL、MariaDB、PostgreSQL 和 SQLite。浏览库表与结构，按数据库方言补全 SQL，筛选和排序数据，直接在格内打开长文本或 JSON。 |
| **操作 Windows 远程桌面** | 支持键鼠输入和常用 Windows 组合键，Mac 与 Windows 之间可双向复制粘贴纯文本和文件。全屏桌面在独立窗口打开，主窗口仍可操作。 |

## 向量数据库工作台（Milvus / Qdrant / Weaviate / pgvector / Elasticsearch）

- **Milvus**：RESTful API v2，兼容自建部署与 Zilliz Cloud，支持数据库切换、集合浏览、过滤查询、向量检索、建表与写入/删除。
- **Qdrant**：REST API，支持单向量与多命名向量、游标分页、JSON Filter 与点位增删改查。
- **Weaviate**：REST + GraphQL API，兼容 1.24+ `vectorConfig`、租户（Tenant）与多命名向量检索。
- **pgvector**：原生 Swift PostgreSQL v3 线协议（支持 STARTTLS 与 SCRAM-SHA-256 / MD5 / Cleartext / Trust），自动发现含 `vector` / `halfvec` / `sparsevec` 列的数据表与 HNSW / IVFFlat 索引。
- **Elasticsearch**：8+/9+ REST 与原生 `knn` 检索、NDJSON `_bulk` 写入，支持 Basic 与 ApiKey 认证。

## 0.5.x 预览：Redis、MQTT 与 Kafka

- **Redis**：以 TCP 或 TLS 连接独立实例（支持 ACL），连上后再选库。查看各库键数、服务器版本、内存和连接统计，浏览或编辑键和值，也可在当前库运行单条数据命令。
- **MQTT**：通过 TCP、TLS、WS 或 WSS 使用 MQTT 3.1、3.1.1 或 5.0。订阅主题和 QoS 保存在本地，下次手动连接时恢复；发布支持 QoS 和 Retain，消息记录仅保留在当前标签。
- **Kafka**：支持 SSL / mTLS、SASL PLAIN、SCRAM-SHA-256 和 SCRAM-SHA-512。浏览 Broker、主题、分区、配置和消费组；按分区、日期时间或偏移量开始接收，可暂停、续读、按键和值筛选，并自动格式化 JSON；不加入消费组也不提交偏移量。支持单条发布、创建或删除主题，以及查看消费组成员和 Lag。
- Redis / MQTT 无需额外驱动；Kafka 与数据库的驱动均**按需下载**，不捆绑 Broker。功能范围、认证组合和验证方法见[服务工作台说明](docs/service-workbench-0.5.md)。

## 几个常用操作

- **整理连接**：把 SSH、数据库、RDP、Redis、MQTT 和 Kafka 放入多级分组，给连接和分组选择图标。悬停可预览主机和端口，也可用快速搜索找到已保存的连接。
- **看完整的数据库值**：拖动表头调整各列宽度，横向滚动查看更多列。双击单元格后在格内滚动长文本；`Enter` 保存、`Shift+Enter` 换行、`Esc` 取消。只有能安全定位和核对原行时才会写回数据库；SQLite 文件以只读模式打开。
- **在 Mac 和 Windows 之间移动内容**：在远程会话中使用剪贴板操作或工具栏菜单传递文字和文件。Windows 端需允许剪贴板重定向。
- **迁移已有连接**：通过「配置导入与迁移」预览并导入 OpenSSH 配置或 Navicat NCX。导入不会连接服务器，也不会覆盖现有连接。选择保存的密码在本机加密，复制密码需要主动操作。

## 下载与安装（macOS Apple Silicon）

- 前往 [GitHub Releases](https://github.com/ya22334455/fast-shell-ppxl/releases/latest) 下载最新的 `FastShell-*-macos-arm64.dmg`（或 `.zip`）。
- 双击 `.dmg` 并将 `FastShell.app` 拖入「应用程序（Applications）」。
- 由于开源自动构建产物使用 Ad-hoc 签名（未经 Apple 付费公证），首次打开若提示“无法验证开发者”或“已损坏”，在终端运行一次即可正常打开：
  ```bash
  xattr -cr /Applications/FastShell.app
  ```

## 快速开始

1. 在 **Apple Silicon Mac（macOS 14 或更新版本）** 上打开 FastShell。若使用 `.dmg`，将 `FastShell.app` 拖入「应用程序」。
2. 按 `⌘T` 打开本地终端，或用连接侧栏的 `+` 新建连接。打开 Redis、MQTT 或 Kafka 配置时只显示标签，点击标签内的「连接」才上线；「断开」不关闭标签。SSH / RDP 可双击打开。
3. 在侧栏筛选菜单打开「驱动管理」，按「数据库」「消息服务」「共享运行时」查看并按需安装组件；也可以从 Kafka 标签直接进入「消息服务」。Redis 和 MQTT 无需安装。连接 RDP 前，请确认 Windows 已启用远程桌面与网络级别身份验证（NLA）。

<details>
<summary>从源码构建</summary>

准备 Xcode 26.2+、Rust 1.100.0 工具链和 ARM64 JDK 21，在项目根目录运行：

```bash
FASTSHELL_EXPERIMENTAL_SSH=1 bash scripts/build-macos.sh Release
```

构建结果位于 `build/macos-ssh/Build/Products/Release/FastShell.app`。本地构建未经过 Apple 公证。

</details>

## 反馈与联系

欢迎在 [GitHub Issues](https://github.com/LYX9527/fast-shell/issues) 提交建议或问题，也可邮件联系 [fp4u5h7k@gmail.com](mailto:fp4u5h7k@gmail.com)。反馈时请附上 FastShell 版本和复现步骤，并移除服务器地址、账号、密码等敏感信息。
