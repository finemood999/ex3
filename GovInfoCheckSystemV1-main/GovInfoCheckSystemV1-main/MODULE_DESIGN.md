# 政企智能舆情分析报告生成智能体应用系统 - 模块化设计文档

## 1. 项目概述

本项目是一个政企智能舆情分析报告生成智能体应用系统，旨在为政府和企业提供舆情监控、分析和报告生成功能。系统采用模块化设计，支持多人协同开发，每个开发人员可以负责一个功能模块的实现。

## 2. 模块化设计原则

1. **高内聚，低耦合**：每个模块负责一个明确的功能领域，模块内部高度内聚，模块之间通过定义良好的接口进行通信。

2. **单一职责**：每个模块只负责一个功能领域，避免功能混杂。

3. **可扩展性**：模块设计应考虑未来的扩展需求，允许添加新功能而不影响现有模块。

4. **可测试性**：每个模块应提供独立的测试接口，便于单元测试和集成测试。

5. **代码复用**：模块之间共享通用功能，避免重复代码。

## 3. 模块详细设计

### 3.1 用户中心模块 (user_center)

#### 3.1.1 功能描述

- 用户注册、登录、登出功能
- 用户信息管理（新增、删除、修改、查询）
- 用户权限管理

#### 3.1.2 模块结构

```
app/user_center/
├── __init__.py          # 模块初始化，定义蓝图
├── routes.py            # 路由和视图函数
├── forms.py             # 表单定义
└── templates/           # 模板文件
    └── user_center/
        ├── login.html
        ├── register.html
        └── users.html
```

#### 3.1.3 数据模型

基于现有的 `User` 和 `Role` 模型扩展：

- `User` 模型：添加更多用户信息字段（如邮箱、电话、部门等）
- `Role` 模型：完善权限控制

#### 3.1.4 API 接口

- `/user_center/login`：用户登录
- `/user_center/logout`：用户登出
- `/user_center/register`：用户注册
- `/user_center/users`：用户列表
- `/user_center/users/<id>`：用户详情
- `/user_center/users/add`：新增用户
- `/user_center/users/edit/<id>`：编辑用户
- `/user_center/users/delete/<id>`：删除用户

#### 3.1.5 依赖关系

- 依赖 `flask_login` 进行用户认证
- 依赖 `app.models` 中的 `User` 和 `Role` 模型

### 3.2 菜单管理模块 (menu_mgmt)

#### 3.2.1 功能描述

- 左侧菜单动态管理
- 菜单的新增、删除、修改、查询
- 菜单权限控制

#### 3.2.2 模块结构

```
app/menu_mgmt/
├── __init__.py          # 模块初始化，定义蓝图
├── routes.py            # 路由和视图函数
├── models.py            # 菜单数据模型
└── templates/           # 模板文件
    └── menu_mgmt/
        └── menus.html
```

#### 3.2.3 数据模型

```python
class Menu(db.Model):
    __tablename__ = 'menus'
    id = db.Column(db.Integer, primary_key=True)
    name = db.Column(db.String(64), nullable=False)
    url = db.Column(db.String(128))
    icon = db.Column(db.String(64))
    parent_id = db.Column(db.Integer, db.ForeignKey('menus.id'))
    menu_order = db.Column(db.Integer, default=0)
    is_active = db.Column(db.Boolean, default=True)
    is_admin = db.Column(db.Boolean, default=False)
    children = db.relationship('Menu', backref=db.backref('parent', remote_side=[id]))
```

#### 3.2.4 API 接口

- `/menu_mgmt/`：菜单管理页面
- `/menu_mgmt/api/menus`：获取所有菜单
- `/menu_mgmt/api/menus/add`：新增菜单
- `/menu_mgmt/api/menus/edit/<id>`：编辑菜单
- `/menu_mgmt/api/menus/delete/<id>`：删除菜单

#### 3.2.5 依赖关系

- 依赖 `app.models` 中的 `User` 模型进行权限控制

### 3.3 爬虫管理模块 (crawler_mgmt)

#### 3.3.1 功能描述

- 管理多种数据源
- 管理多个爬虫
- 支持对数据打行业标签
- 爬虫效果测试

#### 3.3.2 模块结构

```
app/crawler_mgmt/
├── __init__.py          # 模块初始化，定义蓝图
├── routes.py            # 路由和视图函数
├── models.py            # 爬虫数据模型
├── core.py              # 爬虫核心功能
└── templates/           # 模板文件
    └── crawler_mgmt/
        └── index.html
```

#### 3.3.3 数据模型

基于现有的 `CrawlSource`、`CrawlRule` 和 `SourceBinding` 模型扩展：

- 为 `CrawlSource` 添加行业标签字段
- 为 `CrawlRule` 添加测试结果字段

#### 3.3.4 API 接口

- `/crawler_mgmt/`：爬虫管理页面
- `/crawler_mgmt/api/list`：获取爬虫列表
- `/crawler_mgmt/api/add`：新增爬虫
- `/crawler_mgmt/api/update`：更新爬虫
- `/crawler_mgmt/api/delete`：删除爬虫
- `/crawler_mgmt/api/analyze`：分析爬虫配置
- `/crawler_mgmt/api/test`：测试爬虫效果

#### 3.3.5 依赖关系

- 依赖 `app.crawler` 中的爬虫实现
- 依赖 `app.models` 中的爬虫相关模型

### 3.4 报告管理模块 (report_mgmt)

#### 3.4.1 功能描述

- 查询 AI 生成的报告
- 支持行业和时间筛选
- 报告 PDF 文档下载

#### 3.4.2 模块结构

```
app/report_mgmt/
├── __init__.py          # 模块初始化，定义蓝图
├── routes.py            # 路由和视图函数
├── models.py            # 报告数据模型
├── pdf_generator.py     # PDF 生成工具
└── templates/           # 模板文件
    └── report_mgmt/
        └── reports.html
```

#### 3.4.3 数据模型

```python
class Report(db.Model):
    __tablename__ = 'reports'
    id = db.Column(db.Integer, primary_key=True)
    title = db.Column(db.String(256), nullable=False)
    content = db.Column(db.Text)
    industry = db.Column(db.String(128))
    generated_at = db.Column(db.DateTime, server_default=func.now())
    generated_by = db.Column(db.Integer, db.ForeignKey('users.id'))
    pdf_path = db.Column(db.String(256))
```

#### 3.4.4 API 接口

- `/report_mgmt/`：报告管理页面
- `/report_mgmt/api/reports`：获取报告列表
- `/report_mgmt/api/reports/<id>`：获取报告详情
- `/report_mgmt/api/reports/download/<id>`：下载报告 PDF

#### 3.4.5 依赖关系

- 依赖 `app.models` 中的 `User` 模型
- 依赖第三方 PDF 生成库（如 `reportlab` 或 `wkhtmltopdf`）

### 3.5 数据大屏模块 (dashboard)

#### 3.5.1 功能描述

- 炫酷的仪表盘大屏展示
- 支持 2D 地图、3D 地球、列表、饼图、柱状图等图表
- 通过 AI 大模型驱动数据报表分析

#### 3.5.2 模块结构

```
app/dashboard/
├── __init__.py          # 模块初始化，定义蓝图
├── routes.py            # 路由和视图函数
├── data_processing.py   # 数据处理和分析
└── templates/           # 模板文件
    └── dashboard/
        └── index.html
```

#### 3.5.3 数据模型

基于现有的 `ArticleDetail`、`CrawlItem` 等模型进行数据分析。

#### 3.5.4 API 接口

- `/dashboard/`：数据大屏页面
- `/dashboard/api/latest`：获取最新数据
- `/dashboard/api/heatmap`：获取热力图数据
- `/dashboard/api/stats`：获取统计数据
- `/dashboard/api/analysis`：AI 分析数据

#### 3.5.5 依赖关系

- 依赖 `app.models` 中的数据模型
- 依赖第三方图表库（如 `echarts`）
- 依赖 `app.ai_engine` 进行 AI 分析

### 3.6 在线聊天模块 (chat)

#### 3.6.1 功能描述

- 在线多人群聊和私聊功能
- 通过聊天 @AI 播放音乐、电影、展示天气、查询数据报表

#### 3.6.2 模块结构

```
app/chat/
├── __init__.py          # 模块初始化，定义蓝图
├── routes.py            # 路由和视图函数
├── models.py            # 聊天数据模型
├── ai_chatbot.py        # AI 聊天机器人
├── websocket.py         # WebSocket 管理
└── templates/           # 模板文件
    └── chat/
        └── index.html
```

#### 3.6.3 数据模型

```python
class ChatRoom(db.Model):
    __tablename__ = 'chat_rooms'
    id = db.Column(db.Integer, primary_key=True)
    name = db.Column(db.String(128), nullable=False)
    created_at = db.Column(db.DateTime, server_default=func.now())
    created_by = db.Column(db.Integer, db.ForeignKey('users.id'))

class Message(db.Model):
    __tablename__ = 'messages'
    id = db.Column(db.Integer, primary_key=True)
    content = db.Column(db.Text, nullable=False)
    sent_at = db.Column(db.DateTime, server_default=func.now())
    sent_by = db.Column(db.Integer, db.ForeignKey('users.id'))
    chat_room_id = db.Column(db.Integer, db.ForeignKey('chat_rooms.id'))
    private_to = db.Column(db.Integer, db.ForeignKey('users.id'))
```

#### 3.6.4 API 接口

- `/chat/`：聊天页面
- `/chat/api/rooms`：获取聊天室列表
- `/chat/api/messages/<room_id>`：获取聊天室消息
- `/chat/ws`：WebSocket 连接

#### 3.6.5 依赖关系

- 依赖 `app.models` 中的 `User` 模型
- 依赖 WebSocket 库（如 `flask_socketio`）
- 依赖 `app.ai_engine` 进行 AI 交互
- 依赖第三方服务 API（如音乐、电影、天气 API）

## 4. 模块间交互关系

```
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│   user_center   │────▶│   menu_mgmt     │────▶│    dashboard    │
└─────────────────┘     └─────────────────┘     └─────────────────┘
        │                        │                        ▲
        │                        │                        │
        ▼                        ▼                        │
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│  crawler_mgmt   │────▶│  report_mgmt    │────▶│       chat      │
└─────────────────┘     └─────────────────┘     └─────────────────┘
        │                        ▲                        │
        │                        │                        │
        └────────────────────────┼────────────────────────┘
                                 │
                                 ▼
                         ┌─────────────────┐
                         │   ai_engine     │
                         └─────────────────┘
```

## 5. 技术栈和依赖

### 5.1 核心技术栈

- **后端**：Python Flask
- **数据库**：SQLAlchemy + SQLite/MySQL
- **前端**：HTML, CSS, JavaScript, jQuery, LayUI
- **图表库**：ECharts
- **WebSocket**：Flask-SocketIO
- **AI 接口**：OpenAI API / Azure OpenAI API

### 5.2 关键依赖

- `flask`：Web 框架
- `flask_login`：用户认证
- `flask_sqlalchemy`：ORM 框架
- `flask_socketio`：WebSocket 支持
- `reportlab`：PDF 生成
- `echarts`：图表展示
- `requests`：HTTP 请求
- `websocket-client`：WebSocket 客户端

## 6. 开发规范

### 6.1 代码规范

- 遵循 PEP 8 代码规范
- 使用有意义的变量名和函数名
- 添加适当的注释

### 6.2 测试规范

- 每个模块提供单元测试
- 集成测试覆盖模块间交互
- 使用 pytest 进行测试

### 6.3 版本控制

- 使用 Git 进行版本控制
- 每个模块使用独立的分支开发
- 遵循 Git Flow 工作流

## 7. 部署方案

- **开发环境**：本地开发服务器
- **测试环境**：测试服务器
- **生产环境**：Nginx + Gunicorn + Supervisor

## 8. 总结

本模块化设计文档提供了政企智能舆情分析报告生成智能体应用系统的详细模块设计方案，包括用户中心、菜单管理、爬虫管理、报告管理、数据大屏和在线聊天六个功能模块。每个模块都有明确的功能边界、结构设计、数据模型和API接口，支持多人协同开发，便于系统的扩展和维护。