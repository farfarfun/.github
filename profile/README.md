<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)"
            srcset="https://farfarfun.com/brand/png/lockup-on-dark/farfarfun-256.png">
    <img src="https://farfarfun.com/brand/png/lockup/farfarfun-256.png"
         height="80" alt="farfarfun">
  </picture>
</p>

## 🚀 关于 farfarfun

[farfarfun](https://farfarfun.com) 是一个专注于实用开发者工具与开源应用的组织，围绕 **Python / Rust 基础工具链**、**云存储**、**跨平台阅读器**、**uTools 桌面效率插件**与 **AI Agent Skill 治理体系**持续打磨高质量、开箱即用的工具库和产品。

- 🏗️ **129 个主组织公开仓库**（全矩阵 8 个组织共 212 个公开仓库）
- 📦 **20+ 活跃 PyPI 包 & Rust 原生 CLI** — 同时提供统一的 APT / Homebrew 包源 [`packages`](https://github.com/farfarfun/packages)
- 🧰 **双层结构** — 主组织孵化并维护 `far*` 基础库与 `fun*` 领域应用库，成熟方向独立为子组织

---

## 🗂️ 组织矩阵

本组织是 farfarfun 的主组织，新项目默认在此孵化；当某一方向的仓库数量与功能完整度达到一定规模后，即从本组织毕业、独立为子组织（原 `farfarfun/<repo>` 链接自动重定向）。规划阶段已确定为独立产品线或基础设施的，则直接建立子组织。

| 组织 | 方向 | 定位与核心产物 | 公开仓库 |
|------|------|----------------|----------|
| <img src="https://farfarfun.com/brand/png/icon/farfarfun-64.png" alt="" width="24"> **[farfarfun](https://github.com/farfarfun)**（本组织） | 通用工具链 / 孵化 | `far*` 基础库、`fun*` 领域库、Rust CLI（`fundeploy` / `funsecret` / `funget`）、统一包源 `packages` 与新项目孵化 | 129 |
| <img src="https://farfarfun.com/brand/png/icon/drive-64.png" alt="" width="24"> [farfarfun-drive](https://github.com/farfarfun-drive) | 网盘 / 云存储 | `fundrive` 统一接口框架、5 个独立网盘驱动（阿里云盘 / 百度 / 蓝奏 / 夸克 / 115）与蓝奏云 SDK/客户端 | 13 |
| <img src="https://farfarfun.com/brand/png/icon/funread-64.png" alt="" width="24"> [farfarfun-read](https://github.com/farfarfun-read) | 阅读 / 书源 | FunRead（趣读）Android 原生独立阅读器、自托管全栈阅读服务（API / Web / Flutter 全端）与书源快照分发 | 8 |
| <img src="https://farfarfun.com/brand/png/icon/utools-64.png" alt="" width="24"> [farfarfun-utools](https://github.com/farfarfun-utools) | uTools 插件 / 启动器 | 15 款本地优先 uTools 效率插件、Orbit 跨平台桌面启动器与 FunMobile Android 伴侣应用 | 22 |
| <img src="https://farfarfun.com/brand/png/icon/skill-64.png" alt="" width="24"> [farfarfun-skill](https://github.com/farfarfun-skill) | AI Agent Skill（源头） | 自研 AI Agent Skill 的源头仓库，覆盖项目治理、服务工程与多语言开发规范，PR / Issue 请提交至此 | 7 |
| <img src="https://farfarfun.com/brand/png/icon/skills-64.png" alt="" width="24"> [farfarfun-skills](https://github.com/farfarfun-skills) | Skill 聚合镜像 | 汇集 21 个社区热门 Skill fork 与 4 个自研 Skill 镜像，每小时与上游同步并镜像至 Gitee | 27 |
| <img src="https://farfarfun.com/brand/png/icon/action-64.png" alt="" width="24"> [farfarfun-action](https://github.com/farfarfun-action) | GitHub Actions / 工具 | 跨平台仓库镜像（`mirror-repo`）、fork 同步（`sync-forks`）与 uTools UPXS 打包工具链（`utools-devtools`） | 4 |
| <img src="https://farfarfun.com/brand/png/icon/game-64.png" alt="" width="24"> [farfarfun-game](https://github.com/farfarfun-game) | 游戏产品线 | FunGame 多端客户端封装壳（iOS / Android / macOS / Linux）与游戏生态 | 2 |

> **如何快速找到目标仓库**：通用工具与 CLI 看本组织；网盘驱动看 `farfarfun-drive`；阅读器与书源看 `farfarfun-read`；uTools 插件与 Orbit 启动器看 `farfarfun-utools`；提交 Skill PR / Issue 看 `farfarfun-skill`，批量安装 Skill 看 `farfarfun-skills`；复用 GitHub Actions 看 `farfarfun-action`；FunGame 客户端看 `farfarfun-game`。

---

## 🆕 近期活跃项目

| 项目 | 所属组织 | 用途 | 交付 |
|------|----------|------|------|
| [fundeploy](https://github.com/farfarfun/fundeploy) | `farfarfun` | 一条命令管理开发工具链、本机服务与包镜像源（Rust 静态单二进制） | [Releases](https://github.com/farfarfun/fundeploy/releases) · [packages](https://github.com/farfarfun/packages) |
| <img src="https://farfarfun.com/brand/png/icon/funsecret-64.png" alt="" width="24"> [funsecret](https://github.com/farfarfun/funsecret) | `farfarfun` | 本地优先加密密钥管理，支持 SQLite / MySQL / PostgreSQL 双向同步（Rust CLI + 零依赖 Python 扩展） | [![PyPI](https://img.shields.io/pypi/v/funsecret?style=flat-square)](https://pypi.org/project/funsecret/) |
| [packages](https://github.com/farfarfun/packages) | `farfarfun` | 统一的 APT 仓库与 Homebrew tap，一次配置即可 `apt install` / `brew install` 组织内全部包 | [farfarfun.github.io/packages](https://farfarfun.github.io/packages/) |
| <img src="https://farfarfun.com/brand/png/icon/funclash-64.png" alt="" width="24"> [funclash](https://github.com/farfarfun/funclash) | `farfarfun` | 基于 mihomo 的跨平台代理客户端（Android / Windows / macOS / Linux），开源无广告 | [Releases](https://github.com/farfarfun/funclash/releases) |
| <img src="https://farfarfun.com/brand/png/icon/funread-64.png" alt="" width="24"> [funread-app](https://github.com/farfarfun-read/funread-app) | `farfarfun-read` | FunRead（趣读）Android 原生独立阅读器，支持自定义书源、本地多格式电子书与朗读听书 | [![Release](https://img.shields.io/github/v/release/farfarfun-read/funread-app?style=flat-square)](https://github.com/farfarfun-read/funread-app/releases) |
| [orbit-launcher](https://github.com/farfarfun-utools/orbit-launcher) | `farfarfun-utools` | Electron + Rust（`napi-rs`）跨平台桌面启动器与本地 uTools 插件宿主 | [Releases](https://github.com/farfarfun-utools/orbit-launcher/releases) |

---

## 🧱 核心基础设施与工具链

面向工程基建的一组小而专的工具库与原生 CLI，互相解耦、可单独使用：

| 项目 | 用途 | 交付 |
|------|------|------|
| [fundeploy](https://github.com/farfarfun/fundeploy) | Rust 单二进制环境与服务管理工具：统一管理开发工具链、常驻服务、镜像源与 `skills-sync` | [Releases](https://github.com/farfarfun/fundeploy/releases) |
| [packages](https://github.com/farfarfun/packages) | 组织共用 APT 源与 Homebrew tap，各项目发版自动重建索引与 formula | [文档](https://farfarfun.github.io/packages/) |
| <img src="https://farfarfun.com/brand/png/icon/funbuild-64.png" alt="" width="24"> [funbuild](https://github.com/farfarfun/funbuild) | Python / 前端 / Rust / Flutter 多栈构建发布工具：自动匹配 UV / Poetry / npm / maturin / Cargo | [![PyPI](https://img.shields.io/pypi/v/funbuild?style=flat-square)](https://pypi.org/project/funbuild/) |
| <img src="https://farfarfun.com/brand/png/icon/funsecret-64.png" alt="" width="24"> [funsecret](https://github.com/farfarfun/funsecret) | Rust 原生 CLI + 零依赖 Python 扩展：多级分类加密密钥管理与多数据库同步 | [![PyPI](https://img.shields.io/pypi/v/funsecret?style=flat-square)](https://pypi.org/project/funsecret/) |
| <img src="https://farfarfun.com/brand/png/icon/funget-64.png" alt="" width="24"> [funget](https://github.com/farfarfun/funget) | Rust 原生 CLI + 零依赖 Python 扩展：Range 并发下载、断点续传与 HTTP 上传 | [![PyPI](https://img.shields.io/pypi/v/funget?style=flat-square)](https://pypi.org/project/funget/) |
| [farcache](https://github.com/farfarfun/farcache) | 轻量 Python 函数缓存装饰器：内存 / 磁盘 / Pickle 策略，原生支持 `async` | [![PyPI](https://img.shields.io/pypi/v/farcache?style=flat-square)](https://pypi.org/project/farcache/) |
| [farlog](https://github.com/farfarfun/farlog) | 基于 Loguru 的轻量日志库：按名称拆分日志文件，内置按日轮转、gzip 压缩与保留策略 | [![PyPI](https://img.shields.io/pypi/v/farlog?style=flat-square)](https://pypi.org/project/farlog/) |
| [funfile](https://github.com/farfarfun/funfile) | 文件、归档与序列化实用工具库 | [![PyPI](https://img.shields.io/pypi/v/funfile?style=flat-square)](https://pypi.org/project/funfile/) |

---

## 📈 核心 Python 包统计

|    | title                                               | stars                                                                                                               | forks                                                                                                               | watchers                                                                                                                  | download                                                                                                                                                                                                | version                                                    | format                                                         | pypi                                                                                                                  |
|---:|:----------------------------------------------------|:--------------------------------------------------------------------------------------------------------------------|:--------------------------------------------------------------------------------------------------------------------|:--------------------------------------------------------------------------------------------------------------------------|:------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------|:---------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------|
|  0 | [fundrive](https://github.com/farfarfun-drive/fundrive)   | <img alt="Stars" src="https://img.shields.io/github/stars/farfarfun-drive/fundrive?style=flat-square&labelColor=black"/>  | <img alt="Forks" src="https://img.shields.io/github/forks/farfarfun-drive/fundrive?style=flat-square&labelColor=black"/>  | <img alt="Watchers" src="https://img.shields.io/github/watchers/farfarfun-drive/fundrive?style=flat-square&labelColor=black"/>  | [![fundrive](https://static.pepy.tech/personalized-badge/fundrive?period=total&units=international_system&left_color=black&right_color=red&left_text=Downloads)](https://pepy.tech/project/fundrive)    | ![PyPI - Version](https://img.shields.io/pypi/v/fundrive)  | ![PyPI - Format](https://img.shields.io/pypi/format/fundrive)  | [![PyPi](https://img.shields.io/badge/PyPi-black?style=flat-square&logo=pypi)](https://pypi.org/project/fundrive)  |
|  1 | [funrec](https://github.com/farfarfun/funrec)       | <img alt="Stars" src="https://img.shields.io/github/stars/farfarfun/funrec?style=flat-square&labelColor=black"/>    | <img alt="Forks" src="https://img.shields.io/github/forks/farfarfun/funrec?style=flat-square&labelColor=black"/>    | <img alt="Watchers" src="https://img.shields.io/github/watchers/farfarfun/funrec?style=flat-square&labelColor=black"/>    | [![funrec](https://static.pepy.tech/personalized-badge/funrec?period=total&units=international_system&left_color=black&right_color=red&left_text=Downloads)](https://pepy.tech/project/funrec)          | ![PyPI - Version](https://img.shields.io/pypi/v/funrec)    | ![PyPI - Format](https://img.shields.io/pypi/format/funrec)    | [![PyPi](https://img.shields.io/badge/PyPi-black?style=flat-square&logo=pypi)](https://pypi.org/project/funrec)    |
|  2 | [fundata](https://github.com/farfarfun/fundata)     | <img alt="Stars" src="https://img.shields.io/github/stars/farfarfun/fundata?style=flat-square&labelColor=black"/>   | <img alt="Forks" src="https://img.shields.io/github/forks/farfarfun/fundata?style=flat-square&labelColor=black"/>   | <img alt="Watchers" src="https://img.shields.io/github/watchers/farfarfun/fundata?style=flat-square&labelColor=black"/>   | [![fundata](https://static.pepy.tech/personalized-badge/fundata?period=total&units=international_system&left_color=black&right_color=red&left_text=Downloads)](https://pepy.tech/project/fundata)       | ![PyPI - Version](https://img.shields.io/pypi/v/fundata)   | ![PyPI - Format](https://img.shields.io/pypi/format/fundata)   | [![PyPi](https://img.shields.io/badge/PyPi-black?style=flat-square&logo=pypi)](https://pypi.org/project/fundata)   |
|  3 | [funbuild](https://github.com/farfarfun/funbuild)   | <img alt="Stars" src="https://img.shields.io/github/stars/farfarfun/funbuild?style=flat-square&labelColor=black"/>  | <img alt="Forks" src="https://img.shields.io/github/forks/farfarfun/funbuild?style=flat-square&labelColor=black"/>  | <img alt="Watchers" src="https://img.shields.io/github/watchers/farfarfun/funbuild?style=flat-square&labelColor=black"/>  | [![funbuild](https://static.pepy.tech/personalized-badge/funbuild?period=total&units=international_system&left_color=black&right_color=red&left_text=Downloads)](https://pepy.tech/project/funbuild)    | ![PyPI - Version](https://img.shields.io/pypi/v/funbuild)  | ![PyPI - Format](https://img.shields.io/pypi/format/funbuild)  | [![PyPi](https://img.shields.io/badge/PyPi-black?style=flat-square&logo=pypi)](https://pypi.org/project/funbuild)  |
|  4 | [funcoin](https://github.com/farfarfun/funcoin)     | <img alt="Stars" src="https://img.shields.io/github/stars/farfarfun/funcoin?style=flat-square&labelColor=black"/>   | <img alt="Forks" src="https://img.shields.io/github/forks/farfarfun/funcoin?style=flat-square&labelColor=black"/>   | <img alt="Watchers" src="https://img.shields.io/github/watchers/farfarfun/funcoin?style=flat-square&labelColor=black"/>   | [![funcoin](https://static.pepy.tech/personalized-badge/funcoin?period=total&units=international_system&left_color=black&right_color=red&left_text=Downloads)](https://pepy.tech/project/funcoin)       | ![PyPI - Version](https://img.shields.io/pypi/v/funcoin)   | ![PyPI - Format](https://img.shields.io/pypi/format/funcoin)   | [![PyPi](https://img.shields.io/badge/PyPi-black?style=flat-square&logo=pypi)](https://pypi.org/project/funcoin)   |
|  5 | [funread](https://github.com/farfarfun-read/funread) | <img alt="Stars" src="https://img.shields.io/github/stars/farfarfun-read/funread?style=flat-square&labelColor=black"/> | <img alt="Forks" src="https://img.shields.io/github/forks/farfarfun-read/funread?style=flat-square&labelColor=black"/> | <img alt="Watchers" src="https://img.shields.io/github/watchers/farfarfun-read/funread?style=flat-square&labelColor=black"/> | [![funread](https://static.pepy.tech/personalized-badge/funread?period=total&units=international_system&left_color=black&right_color=red&left_text=Downloads)](https://pepy.tech/project/funread) | ![PyPI - Version](https://img.shields.io/pypi/v/funread) | ![PyPI - Format](https://img.shields.io/pypi/format/funread) | [![PyPi](https://img.shields.io/badge/PyPi-black?style=flat-square&logo=pypi)](https://pypi.org/project/funread) |
|  6 | [funget](https://github.com/farfarfun/funget)       | <img alt="Stars" src="https://img.shields.io/github/stars/farfarfun/funget?style=flat-square&labelColor=black"/>    | <img alt="Forks" src="https://img.shields.io/github/forks/farfarfun/funget?style=flat-square&labelColor=black"/>    | <img alt="Watchers" src="https://img.shields.io/github/watchers/farfarfun/funget?style=flat-square&labelColor=black"/>    | [![funget](https://static.pepy.tech/personalized-badge/funget?period=total&units=international_system&left_color=black&right_color=red&left_text=Downloads)](https://pepy.tech/project/funget)          | ![PyPI - Version](https://img.shields.io/pypi/v/funget)    | ![PyPI - Format](https://img.shields.io/pypi/format/funget)    | [![PyPi](https://img.shields.io/badge/PyPi-black?style=flat-square&logo=pypi)](https://pypi.org/project/funget)    |
|  7 | [funutil](https://github.com/farfarfun/funutil)     | <img alt="Stars" src="https://img.shields.io/github/stars/farfarfun/funutil?style=flat-square&labelColor=black"/>   | <img alt="Forks" src="https://img.shields.io/github/forks/farfarfun/funutil?style=flat-square&labelColor=black"/>   | <img alt="Watchers" src="https://img.shields.io/github/watchers/farfarfun/funutil?style=flat-square&labelColor=black"/>   | [![funutil](https://static.pepy.tech/personalized-badge/funutil?period=total&units=international_system&left_color=black&right_color=red&left_text=Downloads)](https://pepy.tech/project/funutil)       | ![PyPI - Version](https://img.shields.io/pypi/v/funutil)   | ![PyPI - Format](https://img.shields.io/pypi/format/funutil)   | [![PyPi](https://img.shields.io/badge/PyPi-black?style=flat-square&logo=pypi)](https://pypi.org/project/funutil)   |
|  8 | [funtable](https://github.com/farfarfun/funtable)   | <img alt="Stars" src="https://img.shields.io/github/stars/farfarfun/funtable?style=flat-square&labelColor=black"/>  | <img alt="Forks" src="https://img.shields.io/github/forks/farfarfun/funtable?style=flat-square&labelColor=black"/>  | <img alt="Watchers" src="https://img.shields.io/github/watchers/farfarfun/funtable?style=flat-square&labelColor=black"/>  | [![funtable](https://static.pepy.tech/personalized-badge/funtable?period=total&units=international_system&left_color=black&right_color=red&left_text=Downloads)](https://pepy.tech/project/funtable)    | ![PyPI - Version](https://img.shields.io/pypi/v/funtable)  | ![PyPI - Format](https://img.shields.io/pypi/format/funtable)  | [![PyPi](https://img.shields.io/badge/PyPi-black?style=flat-square&logo=pypi)](https://pypi.org/project/funtable)  |
|  9 | [funimage](https://github.com/farfarfun/funimage)   | <img alt="Stars" src="https://img.shields.io/github/stars/farfarfun/funimage?style=flat-square&labelColor=black"/>  | <img alt="Forks" src="https://img.shields.io/github/forks/farfarfun/funimage?style=flat-square&labelColor=black"/>  | <img alt="Watchers" src="https://img.shields.io/github/watchers/farfarfun/funimage?style=flat-square&labelColor=black"/>  | [![funimage](https://static.pepy.tech/personalized-badge/funimage?period=total&units=international_system&left_color=black&right_color=red&left_text=Downloads)](https://pepy.tech/project/funimage)    | ![PyPI - Version](https://img.shields.io/pypi/v/funimage)  | ![PyPI - Format](https://img.shields.io/pypi/format/funimage)  | [![PyPi](https://img.shields.io/badge/PyPi-black?style=flat-square&logo=pypi)](https://pypi.org/project/funimage)  |
| 10 | [funserver](https://github.com/farfarfun/funserver) | <img alt="Stars" src="https://img.shields.io/github/stars/farfarfun/funserver?style=flat-square&labelColor=black"/> | <img alt="Forks" src="https://img.shields.io/github/forks/farfarfun/funserver?style=flat-square&labelColor=black"/> | <img alt="Watchers" src="https://img.shields.io/github/watchers/farfarfun/funserver?style=flat-square&labelColor=black"/> | [![funserver](https://static.pepy.tech/personalized-badge/funserver?period=total&units=international_system&left_color=black&right_color=red&left_text=Downloads)](https://pepy.tech/project/funserver) | ![PyPI - Version](https://img.shields.io/pypi/v/funserver) | ![PyPI - Format](https://img.shields.io/pypi/format/funserver) | [![PyPi](https://img.shields.io/badge/PyPi-black?style=flat-square&logo=pypi)](https://pypi.org/project/funserver) |
| 11 | [funpush](https://github.com/farfarfun/funpush)     | <img alt="Stars" src="https://img.shields.io/github/stars/farfarfun/funpush?style=flat-square&labelColor=black"/>   | <img alt="Forks" src="https://img.shields.io/github/forks/farfarfun/funpush?style=flat-square&labelColor=black"/>   | <img alt="Watchers" src="https://img.shields.io/github/watchers/farfarfun/funpush?style=flat-square&labelColor=black"/>   | [![funpush](https://static.pepy.tech/personalized-badge/funpush?period=total&units=international_system&left_color=black&right_color=red&left_text=Downloads)](https://pepy.tech/project/funpush)       | ![PyPI - Version](https://img.shields.io/pypi/v/funpush)   | ![PyPI - Format](https://img.shields.io/pypi/format/funpush)   | [![PyPi](https://img.shields.io/badge/PyPi-black?style=flat-square&logo=pypi)](https://pypi.org/project/funpush)   |

---

## 🌟 更多领域库

主组织其余公开项目按领域分类：

### ☁️ 存储与数据
- **[funtable](https://github.com/farfarfun/funtable)** - SQLite / TinyDB / SQLModel 的统一表存储抽象
- **[fardb](https://github.com/farfarfun/fardb)** - 基于 SQLAlchemy 的轻量数据库工具库
- **[fundataworks](https://github.com/farfarfun/fundataworks)** - 数据处理工作流与管道
- **[funseries](https://github.com/farfarfun/funseries)** - 时间序列数据处理与分析
- **[funstock](https://github.com/farfarfun/funstock)** - 股票数据获取、分析与处理

### 🤖 AI & 机器学习
- **[funrec](https://github.com/farfarfun/funrec)** - 推荐系统算法与开发工具
- **[funai](https://github.com/farfarfun/funai)** - 基于 OpenAI 兼容接口的大模型统一调用封装
- **[funkeras](https://github.com/farfarfun/funkeras)** - Keras 深度学习增强功能与实用工具
- **[funmodel](https://github.com/farfarfun/funmodel)** - 机器学习模型训练、部署与管理
- **[fartts](https://github.com/farfarfun/fartts)** - 统一接口的多引擎文本转语音（TTS）工具库
- **[funpaper](https://github.com/farfarfun/funpaper)** - 学术论文检索、下载与管理

### 🎨 多媒体处理
- **[funimage](https://github.com/farfarfun/funimage)** - 图像格式转换与处理
- **[funvideo](https://github.com/farfarfun/funvideo)** - 视频编辑、转换与处理
- **[funmedia](https://github.com/farfarfun/funmedia)** - 音视频与图像的综合处理
- **[funvtk](https://github.com/farfarfun/funvtk)** - VTK 3D 与科学计算可视化

### 🌐 网络、代理与服务
- **[funclash](https://github.com/farfarfun/funclash)** / **[funclash-dev](https://github.com/farfarfun/funclash-dev)** - 基于 mihomo 的跨平台代理客户端与联调总仓
- **[funserver](https://github.com/farfarfun/funserver)** - 跨平台服务器应用管理框架
- **[funapi](https://github.com/farfarfun/funapi)** - OpenAPI 转换与 Python API 客户端生成封装
- **[funfake](https://github.com/farfarfun/funfake)** - 真实 HTTP 请求头生成
- **[funproxy](https://github.com/farfarfun/funproxy)** - 代理池的管理与使用
- **[funpush](https://github.com/farfarfun/funpush)** - 钉钉、微信等多平台机器人消息推送

### 🔐 安全与运维
- **[funsecret](https://github.com/farfarfun/funsecret)** - 本地优先加密密钥管理与多库双向同步
- **[funauth](https://github.com/farfarfun/funauth)** - 可复用的登录注册与权限底座
- **[funshell](https://github.com/farfarfun/funshell)** - 轻量 Shell 执行与进程管理工具
- **[funmirror](https://github.com/farfarfun/funmirror)** / **[funpub](https://github.com/farfarfun/funpub)** - 仓库镜像与多渠道制品发布工具
- **[fartask](https://github.com/farfarfun/fartask)** - Slurm 集群作业提交与追踪工具

---

## 🔭 子组织产物精选

### ☁️ 网盘 / 云存储 → [farfarfun-drive](https://github.com/farfarfun-drive)
- **[fundrive](https://github.com/farfarfun-drive/fundrive)** - 统一网盘操作接口框架，一套 API 打通 20+ 服务
- **[fundrive-alipan](https://github.com/farfarfun-drive/fundrive-alipan)** / **[-baidu](https://github.com/farfarfun-drive/fundrive-baidu)** / **[-lanzou](https://github.com/farfarfun-drive/fundrive-lanzou)** / **[-quark](https://github.com/farfarfun-drive/fundrive-quark)** / **[-pan115](https://github.com/farfarfun-drive/fundrive-pan115)** - 5 个独立网盘驱动包
- **[funlanzou](https://github.com/farfarfun-drive/funlanzou)** - 蓝奏云 Python SDK 与 PyQt6 桌面客户端

### 📖 阅读 / 书源 → [farfarfun-read](https://github.com/farfarfun-read)
- **[funread-app](https://github.com/farfarfun-read/funread-app)** - FunRead（趣读）Android 原生独立阅读器（离线书源引擎、多格式电子书、听书、WebDAV 同步）
- **[funread](https://github.com/farfarfun-read/funread)** / **[funread-api](https://github.com/farfarfun-read/funread-api)** / **[funread-web](https://github.com/farfarfun-read/funread-web)** / **[funread-client](https://github.com/farfarfun-read/funread-client)** - 自托管全栈阅读核心库、后端、B 端源管理与 Flutter 全端阅读器
- **[funread-cache](https://github.com/farfarfun-read/funread-cache)** - 书源与 RSS 快照分发仓库

### 🧩 uTools 插件与启动器 → [farfarfun-utools](https://github.com/farfarfun-utools)
- **15 款本地优先 uTools 插件**：涵盖 AI 对话（`utools-funchat`）、文档（`utools-fundoc`）、导航（`utools-funlink`）、密钥与验证（`utools-funotp`、`utools-funsecret`）、日历/时间/计算（`utools-funcalendar`、`utools-funtime`、`utools-funcalc`）、二维码与媒体（`utools-funqr`、`utools-funimage`、`utools-funvideo`、`utools-funmeme`）及开发工作台（`utools-funjson`、`utools-fundata`、`utools-funcolor`）
- **[orbit-launcher](https://github.com/farfarfun-utools/orbit-launcher)** / **[utools-mobile](https://github.com/farfarfun-utools/utools-mobile)** - Electron + Rust 跨平台启动器（本地 uTools 插件宿主）与 FunMobile Android 伴侣应用

### 🧠 AI Agent Skill → [farfarfun-skill](https://github.com/farfarfun-skill) & [farfarfun-skills](https://github.com/farfarfun-skills)
- **[farfarfun-skill](https://github.com/farfarfun-skill)**（源头）：`project-manager`、`service-governance`、`lang-spec-hub`、`paperclip-governance` 及路由表 `skill-router`
- **[farfarfun-skills](https://github.com/farfarfun-skills)**（镜像）：聚合 21 个社区热门 Skill fork 与 4 个自研 Skill 镜像，每小时与上游同步并镜像至 Gitee，可通过 `fundeploy tool skills-sync` 批量安装

### ⚙️ GitHub Actions 与游戏 → [farfarfun-action](https://github.com/farfarfun-action) & [farfarfun-game](https://github.com/farfarfun-game)
- **[farfarfun-action](https://github.com/farfarfun-action)**：`mirror-repo`（跨平台仓库镜像）、`sync-forks`（组织 fork 上游同步）、`utools-devtools`（uTools `.upxs` 打包与校验工具）
- **[farfarfun-game](https://github.com/farfarfun-game)**：`fungame-client`（FunGame 的 iOS / Android / macOS / Linux 多端封装壳）

---

## 🚀 快速开始

```bash
# 安装 Python 工具包
pip install fundrive funtable funget farcache funsecret

# 或使用统一的 APT / Homebrew 包源安装原生 CLI（详见 farfarfun/packages）
brew tap farfarfun/packages https://github.com/farfarfun/packages
brew install fundeploy
```

## 📞 联系

- 🌐 **官网**：[farfarfun.com](https://farfarfun.com)
- 📧 **Email**：farfarfun@qq.com
- 🐙 **GitHub**：[@farfarfun](https://github.com/farfarfun)
- 📦 **PyPI**：[niuliangtao](https://pypi.org/user/niuliangtao/)

---

<div align="center">

**🎯 活到老，学到老，玩到老，老牛老牛了 🎯**

**让编程更简单，让开发更高效！**

<br/>
<a href="https://farfarfun.com">
    <img src="https://img.shields.io/badge/Website-farfarfun.com-red?style=flat-square">
</a>
<a href="mailto:farfarfun@qq.com">
    <img src="https://img.shields.io/badge/Email-farfarfun@qq.com-red?style=flat-square&logo=gmail&logoColor=white">
</a>
<a href="https://pypi.org/user/niuliangtao/">
    <img src="https://img.shields.io/badge/PyPi-niuliangtao-blue?style=flat-square&logo=pypi&logoColor=white">
</a>
<br/>

[![Visitors](https://api.visitorbadge.io/api/visitors?path=https%3A%2F%2Fgithub.com%2Ffarfarfun&label=Profile%20Views&countColor=%23263759&style=flat)](https://visitorbadge.io/status?path=https%3A%2F%2Fgithub.com%2Ffarfarfun)

</div>
