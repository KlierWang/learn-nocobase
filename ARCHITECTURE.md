# NocoBase 架构设计文档

> 本文档详细介绍了 NocoBase 项目的架构设计、技术选型、模块划分和扩展机制。

## 目录

- [1. 项目概述](#1-项目概述)
- [2. 技术栈](#2-技术栈)
- [3. 整体架构](#3-整体架构)
- [4. 核心模块](#4-核心模块)
- [5. 插件系统](#5-插件系统)
- [6. 数据层设计](#6-数据层设计)
- [7. 前端架构](#7-前端架构)
- [8. 后端架构](#8-后端架构)
- [9. 扩展机制](#9-扩展机制)
- [10. 部署架构](#10-部署架构)

---

## 1. 项目概述

### 1.1 项目简介

NocoBase 是一个开源的无代码/低代码开发平台，采用扩展性极强的插件化架构。它允许用户通过可视化界面构建企业级应用，无需编写代码或只需编写少量代码。

### 1.2 核心特性

- **插件化架构**：所有功能以插件形式存在，核心保持精简
- **数据驱动**：基于数据表结构的自动 UI 生成
- **工作流引擎**：强大的业务流程自动化能力
- **多数据库支持**：MySQL、PostgreSQL、SQLite、MariaDB
- **前后端分离**：独立的前后端架构，便于部署和扩展
- **可扩展性**：支持自定义插件、字段、组件等

### 1.3 项目结构

```
nocobase-main/
├── packages/                    # 核心包和插件
│   ├── core/                   # 核心功能模块
│   │   ├── acl/               # 访问控制列表
│   │   ├── actions/           # 操作处理
│   │   ├── app/               # 应用程序入口
│   │   ├── auth/              # 认证模块
│   │   ├── cache/             # 缓存管理
│   │   ├── cli/               # 命令行工具
│   │   ├── client/            # 客户端核心
│   │   ├── database/          # 数据库层
│   │   ├── resourcer/         # 资源管理器
│   │   ├── server/            # 服务器核心
│   │   └── utils/             # 工具函数
│   ├── plugins/               # 插件系统
│   │   └── @nocobase/         # 官方插件（60+）
│   └── presets/               # 预设配置
├── examples/                   # 示例代码
├── locales/                    # 国际化文件
├── storage/                    # 存储目录
├── docker/                     # Docker配置
└── package.json               # 根配置（Monorepo管理）
```

---

## 2. 技术栈

### 2.1 后端技术栈

| 技术 | 版本 | 用途 |
|------|------|------|
| Node.js | >=18 | 运行时环境 |
| Koa | - | Web 框架 |
| Sequelize | 6.26.0 | ORM 框架 |
| MySQL | - | 关系型数据库（主要） |
| PostgreSQL | - | 关系型数据库 |
| SQLite | - | 轻量级数据库 |
| MariaDB | - | 关系型数据库 |
| Redis | - | 缓存和会话存储 |
| i18next | - | 国际化 |
| Umzug | 3.1.1 | 数据库迁移工具 |

### 2.2 前端技术栈

| 技术 | 版本 | 用途 |
|------|------|------|
| React | 18.3.18 | UI 框架 |
| React Router | 6.28.1 | 路由管理 |
| Ant Design | 5.24.2 | UI 组件库 |
| Formily | 1.2.3 | 表单解决方案 |
| Day.js | 1.11.13 | 日期处理 |
| TypeScript | 5.1.3 | 类型系统 |
| WebSocket | - | 实时通信 |

### 2.3 开发工具

| 工具 | 用途 |
|------|------|
| Lerna | Monorepo 管理 |
| Yarn Workspaces | 依赖管理 |
| ESLint | 代码检查 |
| Vitest | 单元测试 |
| PM2 | 进程管理 |

---

## 3. 整体架构

### 3.1 架构分层

```
┌─────────────────────────────────────────────────────────┐
│                      前端层 (Client)                      │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  │
│  │  React UI    │  │  Formily     │  │  Ant Design  │  │
│  └──────────────┘  └──────────────┘  └──────────────┘  │
└─────────────────────────────────────────────────────────┘
                            ↕ HTTP/WebSocket
┌─────────────────────────────────────────────────────────┐
│                     网关层 (Gateway)                      │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  │
│  │   Router     │  │  Middleware  │  │   WebSocket  │  │
│  └──────────────┘  └──────────────┘  └──────────────┘  │
└─────────────────────────────────────────────────────────┘
                            ↕
┌─────────────────────────────────────────────────────────┐
│                    应用层 (Application)                   │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  │
│  │   Resourcer  │  │  ACL Manager │  │ Plugin Mgr   │  │
│  └──────────────┘  └──────────────┘  └──────────────┘  │
└─────────────────────────────────────────────────────────┘
                            ↕
┌─────────────────────────────────────────────────────────┐
│                    数据层 (Database)                      │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  │
│  │  Collection  │  │  Repository  │  │   Field      │  │
│  └──────────────┘  └──────────────┘  └──────────────┘  │
└─────────────────────────────────────────────────────────┘
                            ↕
┌─────────────────────────────────────────────────────────┐
│                     存储层 (Storage)                      │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  │
│  │   MySQL/PG   │  │    Redis     │  │    File      │  │
│  └──────────────┘  └──────────────┘  └──────────────┘  │
└─────────────────────────────────────────────────────────┘
```

### 3.2 Monorepo 架构

NocoBase 使用 **Lerna + Yarn Workspaces** 管理多包项目：

- **packages/core/**: 核心功能模块
- **packages/plugins/@nocobase/**: 官方插件
- **packages/presets/**: 预设配置

**优势**：
- 代码复用
- 统一版本管理
- 原子化发布
- 简化开发流程

---

## 4. 核心模块

### 4.1 Server 模块

**位置**: `packages/core/server/`

**职责**: 应用程序核心，负责启动、停止、生命周期管理

**核心类**:

```typescript
// packages/core/server/src/application.ts
class Application extends Koa {
  // 数据库实例
  db: Database;

  // 插件管理器
  pm: PluginManager;

  // 资源管理器
  resourcer: Resourcer;

  // ACL 权限管理
  acl: ACL;

  // 认证管理
  auth: AuthManager;

  // 缓存管理
  cache: CacheManager;

  // 事件队列
  eventQueue: EventQueue;

  // 生命周期钩子
  async init();
  async start();
  async stop();
}
```

**关键功能**:
- 应用初始化和启动
- 插件加载和管理
- 路由注册
- 中间件配置
- 事件系统

**生命周期**:
```
beforeLoad → load → afterLoad → install → upgrade → start → ready → stop → afterStop
```

### 4.2 Client 模块

**位置**: `packages/core/client/`

**职责**: 前端核心功能

**核心组件**:

```typescript
// packages/core/client/src/Application/index.tsx
class Application {
  // API 客户端
  api: APIClient;

  // 插件管理器
  pm: PluginManager;

  // 路由管理器
  router: RouterManager;

  // Schema 初始化器
  schemaInitializerManager: SchemaInitializerManager;

  // Schema 设置管理器
  schemaSettingsManager: SchemaSettingsManager;

  // 上下文提供者
  render(components);
}
```

**关键功能**:
- SPA 应用初始化
- 插件加载
- 路由管理
- 状态管理
- 组件渲染

### 4.3 Database 模块

**位置**: `packages/core/database/`

**职责**: 数据库抽象层，基于 Sequelize

**核心类**:

```typescript
// packages/core/database/src/database.ts
class Database extends EventEmitter {
  // Sequelize 实例
  sequelize: Sequelize;

  // 迁移管理器
  migrator: Umzug;

  // 字段类型注册表
  fieldTypes: Map<string, Field>;

  // 集合（表）注册表
  collections: Map<string, Collection>;

  // 模型注册表
  models: Map<string, Model>;

  // 操作符注册表
  operators: Map<string, OperatorFunc>;

  // 定义集合（表）
  define(collectionOptions: CollectionOptions): Collection;

  // 同步数据库结构
  sync(options?: SyncOptions);

  // 数据库迁移
  migrate(options);
}
```

**字段类型**:
- **基础字段**: StringField, NumberField, BooleanField, DateField
- **关系字段**: HasOneField, HasManyField, BelongsToField, BelongsToManyField
- **特殊字段**: JsonField, ArrayField, VirtualField, PasswordField
- **扩展字段**: FormulaField, SequenceField, ChinaRegionField

**Repository 模式**:
```typescript
// 数据仓库，提供 CRUD 操作
class Repository {
  create(options);
  find(options);
  update(options);
  destroy(options);
  count(options);
}
```

### 4.4 Resourcer 模块

**位置**: `packages/core/resourcer/`

**职责**: 资源管理器，处理 RESTful API

**核心功能**:
- 资源定义和路由生成
- 动作处理器注册
- 权限控制集成

**资源定义示例**:
```typescript
app.resourcer.define({
  name: 'posts',
  actions: {
    list: { ... },
    get: { ... },
    create: { ... },
    update: { ... },
    destroy: { ... },
  },
});
```

**生成的路由**:
- GET /api/posts:list
- GET /api/posts:get
- POST /api/posts:create
- POST /api/posts:update
- POST /api/posts:destroy

### 4.5 ACL 模块

**位置**: `packages/core/acl/`

**职责**: 访问控制列表

**核心功能**:
- 权限定义和管理
- 资源访问控制
- 角色管理

**权限配置示例**:
```typescript
{
  role: 'admin',
  actions: {
    'posts:create': true,
    'posts:update': true,
    'posts:destroy': true,
  },
  strategy: {
    actions: ['create', 'update', 'destroy'],
  }
}
```

### 4.6 Auth 模块

**位置**: `packages/core/auth/`

**职责**: 用户认证

**核心功能**:
- JWT Token 管理
- 用户登录/登出
- 密码加密
- 会话管理

---

## 5. 插件系统

### 5.1 插件架构

NocoBase 采用插件化架构，所有功能都以插件形式存在。

**插件类型**:
- **核心插件**: @nocobase/plugin-* 系列插件
- **自定义插件**: 用户开发的插件

**官方插件列表** (部分):

| 插件名 | 功能 |
|--------|------|
| plugin-acl | 访问控制 |
| plugin-auth | 用户认证 |
| plugin-workflow | 工作流引擎 |
| plugin-user | 用户管理 |
| plugin-file-manager | 文件管理 |
| plugin-charts | 数据可视化 |
| plugin-calendar | 日历 |
| plugin-kanban | 看板 |
| plugin-mobile | 移动端 |
| plugin-ui-schema-storage | UI Schema 存储 |

### 5.2 插件开发

**后端插件**:

```typescript
// packages/plugins/@nocobase/plugin-xxx/src/server/plugin.ts
import { Plugin } from '@nocobase/server';

export class MyPlugin extends Plugin {
  async load() {
    // 1. 注册数据表
    this.db.collection({
      name: 'myCollection',
      fields: [
        { type: 'string', name: 'title' },
      ],
    });

    // 2. 注册路由
    this.app.resource({
      name: 'myResource',
      actions: {
        myAction: async (ctx) => {
          ctx.body = 'Hello World';
        },
      },
    });

    // 3. 注册权限
    this.acl.registerSnippet({
      name: 'mySnippet',
      actions: ['myCollection:*'],
    });
  }
}
```

**前端插件**:

```typescript
// packages/plugins/@nocobase/plugin-xxx/src/client/plugin.ts
import { Plugin } from '@nocobase/client';

export class MyPluginClient extends Plugin {
  async load() {
    // 1. 注册组件
    this.app.addComponents({
      MyComponent,
    });

    // 2. 注册路由
    this.app.router.add('my-page', {
      path: '/my-page',
      component: MyPageComponent,
    });

    // 3. 注册 Schema 初始化器
    this.app.schemaInitializerManager.add(myInitializer);
  }
}
```

**插件配置**:

```json
// package.json
{
  "name": "@nocobase/plugin-xxx",
  "version": "1.0.0",
  "main": "./lib/server/index.js",
  "dependencies": {
    "@nocobase/server": "1.x",
    "@nocobase/client": "1.x"
  }
}
```

### 5.3 插件生命周期

```
install → load → afterLoad → start → ready → stop → afterStop → uninstall
```

**生命周期钩子**:
- `install()`: 插件安装时执行
- `load()`: 加载插件
- `afterLoad()`: 加载完成后
- `start()`: 启动插件
- `ready()`: 插件就绪
- `stop()`: 停止插件
- `afterStop()`: 停止后
- `uninstall()`: 卸载插件

### 5.4 插件依赖管理

**声明依赖**:

```typescript
export class MyPlugin extends Plugin {
  dependencies = ['plugin-acl', 'plugin-auth'];
}
```

**依赖解析**:
- 自动处理依赖顺序
- 循环依赖检测
- 版本兼容性检查

---

## 6. 数据层设计

### 6.1 Collection（集合）

Collection 是 NocoBase 中数据表的概念。

```typescript
db.collection({
  name: 'posts',
  fields: [
    { type: 'string', name: 'title' },
    { type: 'text', name: 'content' },
    { type: 'boolean', name: 'published' },
    {
      type: 'belongsTo',
      name: 'author',
      target: 'users',
      foreignKey: 'author_id',
    },
    {
      type: 'hasMany',
      name: 'comments',
      target: 'comments',
      foreignKey: 'post_id',
    },
  ],
});
```

### 6.2 Field（字段）

**字段类型**:

| 类型 | 说明 | 示例 |
|------|------|------|
| string | 字符串 | 标题、姓名 |
| text | 长文本 | 内容、描述 |
| integer | 整数 | 年龄、数量 |
| number | 数字 | 价格、评分 |
| boolean | 布尔值 | 是否发布 |
| date | 日期 | 生日 |
| json | JSON 对象 | 元数据 |
| array | 数组 | 标签列表 |

**关系字段**:

| 类型 | 说明 | 示例 |
|------|------|------|
| belongsTo | 多对一 | 文章属于作者 |
| hasOne | 一对一 | 用户有资料 |
| hasMany | 一对多 | 文章有评论 |
| belongsToMany | 多对多 | 文章有标签 |

### 6.3 Repository（仓库）

Repository 提供数据访问接口。

```typescript
// 创建数据
await db.getRepository('posts').create({
  values: {
    title: 'Hello NocoBase',
    content: 'This is my first post',
  },
});

// 查询数据
const posts = await db.getRepository('posts').find({
  filter: {
    published: true,
  },
  sort: ['-createdAt'],
  page: 1,
  pageSize: 10,
});

// 更新数据
await db.getRepository('posts').update({
  filter: {
    id: 1,
  },
  values: {
    published: true,
  },
});

// 删除数据
await db.getRepository('posts').destroy({
  filter: {
    id: 1,
  },
});
```

### 6.4 数据库迁移

```typescript
// 创建迁移文件
app.db.addMigrations({
  directory: '/path/to/migrations',
  namespace: 'my-plugin',
});

// 运行迁移
await app.db.migrate();
```

**迁移文件示例**:

```typescript
export default {
  async up(db) {
    await db.schema.createTable('posts', (table) => {
      table.increments('id');
      table.string('title');
      table.text('content');
      table.timestamps();
    });
  },
  async down(db) {
    await db.schema.dropTable('posts');
  },
};
```

---

## 7. 前端架构

### 7.1 组件架构

```
Application
  ├── SchemaComponent (Schema 驱动的组件)
  │   ├── BlockComponent (区块组件)
  │   ├── FormComponent (表单组件)
  │   └── TableComponent (表格组件)
  └── PluginComponent (插件组件)
```

### 7.2 Schema 驱动

NocoBase 使用 JSON Schema 描述 UI 结构。

```json
{
  "type": "void",
  "name": "page",
  "properties": {
    "table": {
      "type": "array",
      "title": "Posts",
      "x-component": "Table",
      "x-component-props": {
        "dataSource": "posts"
      },
      "properties": {
        "title": {
          "type": "string",
          "title": "Title",
          "x-component": "Table.Column"
        }
      }
    }
  }
}
```

### 7.3 路由管理

```typescript
// 注册路由
app.router.add('admin', {
  path: '/admin',
  component: AdminLayout,
  routes: [
    {
      path: '/posts',
      component: PostsPage,
    },
  ],
});

// 跳转路由
app.router.push('/posts');
```

### 7.4 状态管理

使用 React Context + Hooks 进行状态管理。

```typescript
// 使用上下文
const app = useApp();
const api = useAPIClient();
const collection = useCollection();
```

---

## 8. 后端架构

### 8.1 中间件系统

```typescript
app.use(async (ctx, next) => {
  // 前置处理
  await next();
  // 后置处理
});
```

**内置中间件**:
- bodyParser: 请求体解析
- cors: 跨域处理
- i18n: 国际化
- dataWrapping: 数据包装
- acl: 权限检查

### 8.2 路由系统

```typescript
// 定义资源
app.resource({
  name: 'posts',
  actions: {
    publish: {
      handler: async (ctx) => {
        ctx.body = { published: true };
      },
    },
  },
});

// 访问: POST /api/posts:publish
```

### 8.3 事件系统

```typescript
// 监听事件
app.on('posts.afterCreate', async (model) => {
  console.log('Post created:', model.id);
});

// 触发事件
app.emit('posts.afterCreate', model);
```

### 8.4 定时任务

```typescript
// 注册定时任务
app.cronManager.add({
  name: 'cleanup',
  cron: '0 0 * * *',
  handler: async () => {
    // 每天凌晨执行清理任务
  },
});
```

---

## 9. 扩展机制

### 9.1 自定义字段类型

```typescript
// 注册字段类型
import { Database } from '@nocobase/database';

class CustomField extends Field {
  getDataType() {
    return DataTypes.STRING;
  }

  setValue(value) {
    // 自定义值处理
  }
}

db.registerField('customField', CustomField);
```

### 9.2 自定义操作符

```typescript
// 注册操作符
db.registerOperator('like', (value, ctx) => {
  return { [Op.like]: `%${value}%` };
});
```

### 9.3 自定义 API

```typescript
// 注册自定义 API
app.resource({
  name: 'custom',
  actions: {
    myAction: {
      handler: async (ctx) => {
        ctx.body = { result: 'success' };
      },
    },
  },
});
```

### 9.4 自定义组件

```typescript
// 注册组件
import { registerComponent } from '@nocobase/client';

registerComponent(MyComponent);

// 在 Schema 中使用
{
  "x-component": "MyComponent",
  "x-component-props": {
    "prop": "value"
  }
}
```

---

## 10. 部署架构

### 10.1 开发环境

```bash
# 安装依赖
yarn install

# 启动开发服务器
yarn dev

# 启动后端服务
yarn dev-server
```

### 10.2 生产环境

```bash
# 构建项目
yarn build

# 启动生产服务
yarn start

# 使用 PM2 管理
yarn pm2 start
```

### 10.3 Docker 部署

```dockerfile
FROM node:18

# 安装依赖
COPY package.json yarn.lock ./
RUN yarn install

# 构建项目
COPY . .
RUN yarn build

# 启动服务
CMD ["yarn", "start"]
```

### 10.4 多进程部署

NocoBase 支持多进程部署：

- **主进程**: 应用程序主进程
- **工作进程**: 处理请求
- **Worker 分配**: 使用 WorkerIdAllocator 管理

```typescript
// 配置多进程
const supervisor = new AppSupervisor();
supervisor.run({
  workers: 4, // 4 个工作进程
});
```

---

## 11. 数据流图

### 11.1 请求处理流程

```
用户请求
  → Router (路由匹配)
  → Middleware (中间件链)
  → ACL (权限检查)
  → Resourcer (资源处理)
  → Action (动作执行)
  → Database (数据操作)
  → Response (响应返回)
```

### 11.2 数据变更流程

```
用户操作
  → Client UI (前端界面)
  → APIClient (API 调用)
  → Server Action (后端动作)
  → Repository (数据仓库)
  → Database (数据库)
  → Event (事件触发)
  → WebSocket (实时通知)
  → Client Update (界面更新)
```

---

## 12. 安全架构

### 12.1 认证机制

- JWT Token 认证
- 用户名/密码登录
- 第三方登录集成
- API Key 认证

### 12.2 权限控制

- 基于角色的访问控制 (RBAC)
- 资源级权限
- 字段级权限
- 操作级权限

### 12.3 数据安全

- 密码加密存储
- 敏感字段加密
- SQL 注入防护
- XSS 防护
- CSRF 防护

---

## 13. 性能优化

### 13.1 缓存策略

- Redis 缓存
- 查询结果缓存
- 权限缓存
- 配置缓存

### 13.2 数据库优化

- 索引优化
- 查询优化
- 连接池管理
- 读写分离

### 13.3 前端优化

- 代码分割
- 懒加载
- 虚拟滚动
- 防抖节流

---

## 14. 监控与日志

### 14.1 日志系统

```typescript
// 配置日志
app.logger.setOptions({
  request: {
    logLevel: 'info',
  },
  system: {
    logLevel: 'warn',
  },
});
```

### 14.2 遥测

```typescript
// 配置遥测
app.telemetry.setOptions({
  enabled: true,
  url: 'https://telemetry.nocobase.com',
});
```

---

## 15. 最佳实践

### 15.1 插件开发

1. **保持插件独立**: 插件之间低耦合
2. **使用生命周期**: 合理使用插件生命周期
3. **声明依赖**: 明确声明插件依赖
4. **错误处理**: 做好错误处理和日志记录

### 15.2 数据库设计

1. **合理使用索引**: 为常查询字段添加索引
2. **避免 N+1 查询**: 使用关联查询优化
3. **使用事务**: 保证数据一致性
4. **迁移管理**: 使用迁移文件管理数据库变更

### 15.3 前端开发

1. **组件复用**: 提取公共组件
2. **状态管理**: 合理使用 Context
3. **性能优化**: 使用 useMemo、useCallback
4. **Schema 设计**: 保持 Schema 简洁清晰

---

## 16. 总结

NocoBase 是一个高度可扩展的低代码平台，其核心优势在于：

1. **插件化架构**: 所有功能插件化，易于扩展
2. **数据驱动**: 基于数据表结构自动生成 UI
3. **前后端分离**: 独立部署，灵活扩展
4. **多数据库支持**: 支持主流数据库
5. **完善的工作流**: 强大的业务流程编排能力

通过理解 NocoBase 的架构设计，开发者可以更好地：
- 开发自定义插件
- 扩展系统功能
- 优化性能
- 集成第三方服务

---

## 参考资源

- 官方文档: https://docs-cn.nocobase.com/
- GitHub 仓库: https://github.com/nocobase/nocobase
- 社区论坛: https://community.nocobase.com/
- 插件市场: https://nocobase.com/plugins

---

**文档版本**: 1.0
**最后更新**: 2025-01-15
**维护者**: NocoBase Team
