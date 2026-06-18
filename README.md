<div align="center">

<img src="docs/logo.png" alt="chinese-poetry" height="100px">

<h2>墨韵诗海 — 中国古诗词学习平台</h2>

[![Go Report Card](https://goreportcard.com/badge/github.com/Xy-lyp/Chinese_poetry_learning-API)](https://goreportcard.com/report/github.com/Xy-lyp/Chinese_poetry_learning-API)
[![License](https://img.shields.io/github/license/Xy-lyp/Chinese_poetry_learning-API)](https://github.com/Xy-lyp/Chinese_poetry_learning-API/blob/main/LICENSE)

基于 Go 语言的高性能中国古诗词 API 服务，配套水墨风格 Web 学习界面，支持 REST 和 GraphQL 接口，提供简体/繁体中文切换。

</div>

## ✨ 特性

- 🎨 **水墨风 Web 界面**: 内置中国水墨画风格前端页面，支持诗词浏览、搜索、随机推荐、诗人画廊
- 🚀 **高性能**: Go 语言编写，支持并发处理，简繁转换 ~300ns/op
- 📚 **海量数据**: 收录唐诗、宋词、元曲等 37 万余首诗词，13,000 余位作者
- 🔍 **多种搜索**: 支持全文搜索，按标题/内容/作者分类搜索
- 🌏 **双语支持**: 同一数据库同时存储简体和繁体中文，通过 `?lang=` 参数切换
- 🎯 **双接口**: REST API 和 GraphQL 双接口支持
- 🛡️ **限流保护**: 内置 IP 限流，防止滥用
- 🐳 **容器化**: 支持 Docker 部署，多架构兼容（amd64/arm64）

## 🚀 快速开始

### 使用 Docker

```bash
docker run -d -p 1279:1279 palemoky/chinese-poetry-api:latest
```

启动后访问 `http://localhost:1279` 即可使用 Web 界面。

### 从源码构建

```bash
# 克隆仓库（包含诗词数据子模块）
git clone --recurse-submodules --depth=1 https://github.com/Xy-lyp/Chinese_poetry_learning-API.git
cd Chinese_poetry_learning-API

# 安装依赖
make deps

# 构建
make build

# 处理数据（生成 SQLite 数据库）
make process-data

# 启动服务
make run-server
```

启动后访问：
- Web 界面：`http://localhost:1279`
- REST API：`http://localhost:1279/api/v1`
- GraphQL：`http://localhost:1279/graphql`

## 🎨 Web 界面

项目内置水墨画风格前端页面，主要功能：

| 功能 | 说明 |
|------|------|
| 诗词浏览 | 分页浏览全部诗词，支持调整每页数量 |
| 搜索诗词 | 按标题、内容、作者进行全文搜索 |
| 随机推荐 | 随机抽取诗词，可按朝代/作者/类型筛选 |
| 诗人画廊 | 展示李白、杜甫、苏轼等诗人画像，点击即可搜索其作品 |
| 朝代统计 | 各朝代诗词数量与作者分布一览 |
| 简繁切换 | 一键切换简体/繁体中文 |

## 📡 API 接口

### 多语言支持

所有接口支持 `lang` 参数切换简繁体：

|  参数值   |   说明   |
| :-------: | :------: |
| `zh-Hans` | 简体中文（默认） |
| `zh-Hant` | 繁体中文 |

### REST API

```bash
# 诗词列表
curl "http://localhost:1279/api/v1/poems?page=1&page_size=10"

# 随机诗词
curl "http://localhost:1279/api/v1/poems/random"

# 随机诗词（带过滤）
curl "http://localhost:1279/api/v1/poems/random?author=李白&dynasty=唐"

# 搜索诗词
curl "http://localhost:1279/api/v1/poems/search?q=静夜思&type=title"

# 作者列表
curl "http://localhost:1279/api/v1/authors?page=1&page_size=20"

# 朝代列表
curl "http://localhost:1279/api/v1/dynasties"

# 统计信息
curl "http://localhost:1279/api/v1/stats"

# 健康检查
curl "http://localhost:1279/api/v1/health"
```

### GraphQL API

端点：`http://localhost:1279/graphql`

```graphql
query {
  poems(lang: ZH_HANS, pageSize: 10) {
    edges { node { title content author { name } } }
    totalCount
  }
}
```

## 🔍 搜索功能

| 类型 | 说明 | 示例 |
| :---: | :---: | :---: |
| `all` | 全文搜索（默认） | `?q=月` |
| `title` | 标题搜索 | `?q=静夜思&type=title` |
| `content` | 内容搜索 | `?q=床前明月光&type=content` |
| `author` | 作者搜索 | `?q=李白&type=author` |

## 📖 数据集

本项目基于 [chinese-poetry](https://github.com/chinese-poetry/chinese-poetry) 数据集：

| 分类 | 数量 | 分类 | 数量 |
| :---: | :---: | :---: | :---: |
| 七言绝句 | 85,032 | 七言律诗 | 69,028 |
| 五言律诗 | 71,400 | 宋词 | 21,369 |
| 五言绝句 | 18,895 | 元曲 | 10,905 |
| 乐府诗 | 9,315 | 其他 | 96,232 |

## 🙏 致谢

- 数据来源：[chinese-poetry](https://github.com/chinese-poetry/chinese-poetry)
- 简繁转换：[gocc](https://github.com/liuzl/gocc)
