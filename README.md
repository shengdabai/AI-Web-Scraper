# AI信息抓取 — 开发者友好的网页数据提取 API

> **一行代码提取任意网页的结构化数据** — 基于 Firecrawl 的智能网页抓取服务，提供 RESTful API + Chrome 扩展。

[![CI](https://github.com/shengdabai/ai-web-scraper/actions/workflows/ci.yml/badge.svg)](https://github.com/shengdabai/ai-web-scraper/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-green)](LICENSE)
[![Node](https://img.shields.io/badge/node-%5E22.13.0%20%7C%7C%20%3E%3D24-brightgreen)]()

## 产品简介

AI信息抓取是一个基于 Firecrawl SDK 封装的 REST API 服务，为开发者和内容创作者提供开箱即用的网页数据提取能力。支持单页抓取、整站爬取、批量提取、智能搜索和站点地图发现。

**适合谁用：**
- 独立开发者：快速集成网页抓取能力到自己的应用
- 内容创作者：批量提取竞品网站内容用于分析
- 数据分析师：结构化采集公开网页数据
- 研究人员：追踪网站变化和监控信息更新

## 核心功能

### API 端点

| 端点 | 功能 | 说明 |
|------|------|------|
| `POST /api/firecrawl/scrape` | 单页抓取 | 指定 URL 抓取内容，支持 Markdown/HTML 输出 |
| `POST /api/firecrawl/extract-text` | 文字提取 | 自动清理网页噪音，提取纯文本 |
| `POST /api/firecrawl/crawl` | 整站爬取 | 自动发现并抓取目标网站所有页面 |
| `GET /api/firecrawl/crawl/:jobId` | 任务状态 | 查询异步爬取任务进度 |
| `POST /api/firecrawl/batch-extract` | 批量提取 | 一次提交最多 50 个 URL |
| `POST /api/firecrawl/search` | 智能搜索 | 基于关键词搜索相关网页 |
| `POST /api/firecrawl/map` | 站点地图 | 发现网站所有可访问的 URL |
| `GET /api/firecrawl/health` | 健康检查 | 服务状态探针 |

### Chrome 扩展

附带 NotebookLM 笔记下载器 Chrome 扩展(MV3)，一键导出 NotebookLM 笔记到本地。

## 快速开始

### 先验证本地服务（不需要 API Key）

建议使用 Node.js 24。在一个终端启动：

```bash
git clone https://github.com/shengdabai/AI-Web-Scraper.git
cd AI-Web-Scraper
npm ci
npm run dev
```

在另一个终端执行：

```bash
curl --fail http://localhost:3000/api/firecrawl/health
```

返回 `success: true` 表示本地 API 已启动。健康检查不会联系 Firecrawl，也不会验证密钥或消耗 Firecrawl 额度。只在可信开发环境运行，不要把开发端口直接暴露到公网。

### 再试真实抓取（会使用 Firecrawl 额度）

如果还没有 `.env`，从仓库根目录执行 `cp .env.example .env`。在本地 `.env` 填入 `FIRECRAWL_API_KEY` 后重启开发服务，不要提交该文件。以下示例假定服务使用默认端口 `3000`，且从本机直连、未配置 `SCRAPER_API_TOKEN`。

抓取请求会把目标 URL 或搜索词及相关选项发送给 Firecrawl，并使用密钥所属账户的额度。首次试用请用公开测试地址，不要发送带访问凭据的链接。

```bash
# 单页抓取
curl -X POST http://localhost:3000/api/firecrawl/scrape \
  -H "Content-Type: application/json" \
  -d '{"url": "https://example.com", "options": {"formats": ["markdown"]}}'

# 批量提取
curl -X POST http://localhost:3000/api/firecrawl/batch-extract \
  -H "Content-Type: application/json" \
  -d '{"urls": ["https://example1.com", "https://example2.com"]}'
```

## 技术架构

```
API (Express 5.1 + TypeScript strict)
  ↓
Service Layer (Firecrawl SDK 封装)
  ↓
Firecrawl Cloud API
```

- TypeScript 5.9 + 12 项严格检查
- Express 5.1 + Helmet 安全头 + CORS + Morgan 日志
- 分层架构：routes → services → utils
- Chrome Extension MV3

## 定价计划

| 计划 | 价格 | 功能 |
|------|------|------|
| 免费版 | ¥0 | 每日 100 次 API 调用，单页抓取 |
| 专业版 | ¥99/月 | 每日 5000 次，批量提取 + 整站爬取 |
| 企业版 | ¥499/月 | 无限调用 + 优先支持 + 私有部署 |

> 当前为开源免费使用阶段，定价计划在验证用户规模后生效。

## 开发

```bash
# 类型检查
npm run check

# 代码检查
npm run lint

# 运行测试
npm test

# 构建
npm run build

# 生产启动
npm start
```

## 部署指南

### Vercel（前端 Landing Page）

```bash
vercel --prod
```

### Railway（后端 API）

1. 在 Railway 创建新项目
2. 连接 GitHub 仓库
3. Railway 自动检测 `railway.json` 和 `Dockerfile`
4. 设置环境变量 `FIRECRAWL_API_KEY`
5. 设置环境变量 `SCRAPER_API_TOKEN`（至少 24 个随机字符）。所有抓取接口都要求 `Authorization: Bearer <token>`；
   未设置时服务只接受本机直连请求（回环地址、`Host` 为 localhost/127.0.0.1/[::1]、无转发头），其余一律返回 503，
   避免服务端 Firecrawl 额度被匿名消耗。设置了但短于 24 字符视为配置错误，所有抓取接口返回 503。
   **经反向代理部署（含同机 nginx/Caddy）必须配置 token**：不添加转发头的同机代理在应用层无法与本机客户端区分。
6. 可选：`SCRAPER_RATE_LIMIT_PER_MINUTE`（默认 30）与 `SCRAPER_DAILY_BUDGET`（默认 500）按请求成本限额
  （批量按 URL 数、crawl 按 `limit` 计）。计数保存在进程内存中，重启清零、多实例不共享。
   单次成本超过容量的请求（例如默认配置下 crawl `limit` > 30）返回 400 `COST_EXCEEDS_LIMIT`，需调高额度或减小请求。
5. 部署后 Railway 提供公网 URL

### Docker

```bash
docker build -t ai-web-scraper .
docker run -p 3000:3000 -e FIRECRAWL_API_KEY=your_key ai-web-scraper
```

## 项目结构

```
AI信息抓取/
├── api/
│   ├── routes/firecrawl.ts     # 8 个 API 端点
│   ├── services/firecrawlService.ts
│   └── server.ts               # Express 入口
├── extension/                  # Chrome 扩展 (MV3)
├── public/                     # Landing Page (SEO + OG)
├── docs/
│   └── firecrawl-guide.md      # 详细使用指南
├── __tests__/                  # 单元测试 + 集成测试
├── examples/                   # 调用示例
├── Dockerfile                  # 生产镜像
├── railway.json                # Railway 部署配置
├── LICENSE                     # MIT 开源许可证
└── .github/
    ├── FUNDING.yml             # GitHub 赞助
    └── workflows/ci.yml        # CI 自动化
```

## 环境要求

- Node.js ^22.13.0 or >= 24 (Node.js 24 recommended)
- TypeScript >= 5.0.0
- Firecrawl API Key (免费额度 500 次/月)

## 许可证

本项目采用 [MIT License](LICENSE) 开源。

## 支持项目

如果这个工具对你有帮助，欢迎 [赞助支持](https://github.com/sponsors/shengdabai) ☕

---

**AI信息抓取** — 一行代码提取任意网页的结构化数据
