# Taskflow

一个基于 Cloudflare Workers、Hono、D1 和 Vue 3 的轻量级任务管理应用。

用户可以注册和登录账号，在自己的工作台中创建、编辑、完成和删除任务。任务数据按用户隔离，并通过 HttpOnly Session Cookie 进行登录态管理。

## 功能特性

- 邮箱和密码注册、登录、退出登录
- 登录态查询与 Session 过期控制
- 用户级任务数据隔离
- 创建任务、编辑任务标题、标记完成状态和删除任务
- 按全部、进行中、已完成筛选任务
- 展示任务总数、待完成数量、已完成数量和完成率
- Cloudflare D1 本地和远程迁移
- Cloudflare Worker 定时任务示例
- Vue 单页应用部署到 Cloudflare Workers Static Assets

## 技术栈

| 部分 | 技术 |
| --- | --- |
| 前端 | Vue 3、Vite、TypeScript |
| 后端 | Cloudflare Workers、Hono |
| 数据库 | Cloudflare D1、SQLite |
| ORM | Drizzle ORM、Drizzle Kit |
| 部署工具 | Wrangler |
| 鉴权 | HttpOnly Cookie、Web Crypto API、PBKDF2 |
| AI 能力 | Cloudflare Workers AI |

## 环境要求

- Node.js 18 或更高版本
- npm
- Cloudflare 账号（仅远程部署需要）
- 已安装并登录 Wrangler，或使用 `npx wrangler login` 登录

检查 Node.js 和 npm：

```bash
node --version
npm --version
```

## 安装

```bash
npm install
```

## 本地开发

### 方式一：直接运行 Worker

先应用本地 D1 迁移：

```bash
npm run db:migrate:local
npm run build
```

启动 Wrangler 本地开发服务器：

```bash
npm run dev
```

默认服务地址通常为：

```text
http://localhost:8787
```

`npm run dev` 会持久化本地 Worker 和 D1 数据到 `.wrangler-local-v3` 目录。

### 方式二：前后端分开开发

终端一启动 Worker：

```bash
npm run start
```

终端二启动 Vite 前端：

```bash
npm run dev:client
```

Vite 开发服务器会将 `/api` 和 `/health` 请求代理到 `http://127.0.0.1:8787`。前端地址通常为：

```text
http://localhost:5173
```

## 数据库迁移

项目使用 `drizzle/` 目录保存 D1 SQL 迁移文件。

生成迁移文件：

```bash
npm run db:generate
```

应用到本地 D1：

```bash
npm run db:migrate:local
```

应用到远程 D1：

```bash
npm run db:migrate:remote
```

当前数据库包含以下表：

- `users`：用户账号
- `sessions`：登录会话
- `tasks`：任务数据

## Workers AI：自然语言创建任务

项目已配置 Workers AI Binding，并新增自然语言任务接口。用户登录后可以输入类似下面的描述：

```text
明天下午整理项目文档并发给团队
```

Workers AI 会将描述转换成简洁的任务标题，然后保存到当前用户的任务列表中。

`wrangler.jsonc` 中的配置如下：

```jsonc
{
  "ai": {
    "binding": "AI",
    "remote": true
  }
}
```

后端使用的模型为 `@cf/google/gemma-4-26b-a4b-it`，可以在 `src/index.ts` 中的 `TASK_TITLE_MODEL` 常量进行替换。

### AI 接口

```http
POST /api/tasks/natural-language
Content-Type: application/json

{
  "input": "明天下午整理项目文档并发给团队"
}
```

该接口需要登录，并返回创建后的任务对象。Workers AI 会访问 Cloudflare 账户中的模型，即使本地开发也可能产生用量费用；首次运行本地 Worker 前请先执行：

```bash
npx wrangler login
```

然后启动：

```bash
npm run dev
```

## Cloudflare D1 配置

`wrangler.jsonc` 中已经配置了 D1 绑定：

```jsonc
{
  "d1_databases": [
    {
      "binding": "DB",
      "database_name": "task-app-db",
      "migrations_dir": "drizzle"
    }
  ]
}
```

应用代码通过 `env.DB` 访问数据库，因此部署环境中的 D1 数据库名称需要与配置保持一致。

如果是首次创建 Cloudflare D1 数据库，可以使用 Wrangler 创建数据库，然后根据命令输出将数据库 ID 补充到 `wrangler.jsonc`：

```bash
npx wrangler d1 create task-app-db
```

## 构建

构建 Vue 前端：

```bash
npm run build
```

构建产物输出到：

```text
dist/client
```

Worker 通过 `ASSETS` 绑定托管该目录，并将未匹配的前端路径交给单页应用入口处理。

## 部署

先登录 Cloudflare：

```bash
npx wrangler login
```

首次部署或数据库结构有更新时，直接执行：

```bash
npm run deploy
```

`npm run deploy` 会依次执行：

1. 构建前端
2. 应用远程 D1 迁移
3. 执行 `wrangler deploy`

如果希望将迁移和部署分开执行：

```bash
npm run db:migrate:remote
npx wrangler deploy
```

## API 接口

### 健康检查

```text
GET /health
GET /health/db
```

示例：

```json
{
  "status": "ok",
  "database": "task-app-db",
  "tables": ["tasks", "users", "sessions"]
}
```

### 认证接口

注册：

```http
POST /api/auth/register
Content-Type: application/json

{
  "email": "user@example.com",
  "password": "your-password"
}
```

登录：

```http
POST /api/auth/login
Content-Type: application/json

{
  "email": "user@example.com",
  "password": "your-password"
}
```

当前用户：

```http
GET /api/auth/me
```

退出登录：

```http
POST /api/auth/logout
```

注册和登录成功后，服务端会设置名为 `taskflow_session` 的 HttpOnly Cookie。任务接口需要携带该 Cookie，也支持通过以下请求头传递 Bearer Token：

```http
Authorization: Bearer <session-token>
```

密码长度要求至少为 8 个字符，邮箱会在服务端统一转换为小写并校验格式。

### 密码修改与重置

登录后修改密码：

```http
POST /api/auth/change-password
Content-Type: application/json

{
  "currentPassword": "old-password",
  "newPassword": "new-password"
}
```

忘记密码：

```http
POST /api/auth/forgot-password
Content-Type: application/json

{
  "email": "user@example.com",
  "newPassword": "new-password"
}
```

该接口直接重置 Taskflow 账号密码，不涉及 Cloudflare 账号，也不需要邮件服务。由于没有邮箱验证，它适合本地或内部系统使用；公开生产环境应增加额外身份校验。

修改或重置密码后，用户的全部登录会话都会失效，需要重新登录。

### 任务接口

获取当前用户的任务：

```http
GET /api/tasks
```

创建任务：

```http
POST /api/tasks
Content-Type: application/json

{
  "title": "完成项目文档"
}
```

更新任务标题或完成状态：

```http
PATCH /api/tasks/:id
Content-Type: application/json

{
  "title": "完成项目 README"
}
```

或：

```json
{
  "completed": true
}
```

删除任务：

```http
DELETE /api/tasks/:id
```

成功响应统一使用 `data` 字段，例如：

```json
{
  "data": {
    "id": 1,
    "title": "完成项目文档",
    "completed": false,
    "createdAt": "2026-11-24T00:00:00.000Z",
    "updatedAt": "2026-11-24T00:00:00.000Z"
  }
}
```

任务接口只会返回和操作当前登录用户关联的数据。

## 项目结构

```text
task-app/
├─ frontend/
│  ├─ src/
│  │  ├─ App.vue          # Vue 主页面和交互逻辑
│  │  ├─ main.ts          # 前端入口
│  │  └─ styles.css       # 页面样式
│  └─ index.html
├─ src/
│  ├─ index.ts            # Hono Worker、API 路由和定时任务
│  ├─ auth.ts             # 密码处理、Session 和鉴权中间件
│  └─ db/
│     ├─ index.ts         # Drizzle D1 初始化
│     └─ schema.ts        # users、sessions、tasks 表结构
├─ drizzle/
│  ├─ 0000_nosy_spirit.sql
│  ├─ 0001_auth_and_task_ownership.sql
│  └─ meta/               # Drizzle 迁移元数据
├─ dist/client/           # Vite 构建产物
├─ wrangler.jsonc         # Worker、D1 和静态资源配置
├─ vite.config.ts         # Vite 前端和本地代理配置
├─ drizzle.config.ts      # Drizzle Kit 配置
└─ package.json
```

## 定时任务

`wrangler.jsonc` 配置了每分钟执行一次的 Cron Trigger：

```jsonc
{
  "triggers": {
    "crons": ["* * * * *"]
  }
}
```

当前定时处理器会请求 Cloudflare IP 接口并输出执行结果日志，主要用于验证定时任务是否正常触发。

## 常用命令

| 命令 | 用途 |
| --- | --- |
| `npm install` | 安装依赖 |
| `npm run dev` | 启动 Wrangler 本地开发服务 |
| `npm run start` | 启动 Worker 本地服务 |
| `npm run dev:client` | 启动 Vite 前端开发服务 |
| `npm run build` | 构建前端静态资源 |
| `npm run deploy` | 构建、迁移并部署 Worker |
| `npm run db:generate` | 生成 Drizzle 迁移 |
| `npm run db:migrate:local` | 应用本地 D1 迁移 |
| `npm run db:migrate:remote` | 应用远程 D1 迁移 |
| `npm run cf-typegen` | 根据 Wrangler 配置生成类型 |

## 相关文档

- [Cloudflare Workers](https://developers.cloudflare.com/workers/)
- [Cloudflare D1](https://developers.cloudflare.com/d1/)
- [Cloudflare Workers AI](https://developers.cloudflare.com/workers-ai/)
- [Wrangler 命令](https://developers.cloudflare.com/workers/wrangler/commands/)
- [Hono](https://hono.dev/)
- [Drizzle ORM](https://orm.drizzle.team/)
- [Vue](https://vuejs.org/)
