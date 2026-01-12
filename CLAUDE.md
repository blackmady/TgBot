# CLAUDE.md

本文件为 Claude Code (claude.ai/code) 在处理此代码库时提供指南。

## 项目概览

NoneXBot 是一个部署在 Google Apps Script (GAS) 上的 Telegram 机器人应用。它是一个用于 Telegram 群组管理的无服务器 JavaScript 机器人，功能包括用户封禁、敏感词过滤、自动回复和外部 API 集成。

**当前版本：** V1.74
**运行时：** Google Apps Script (无服务器 JavaScript)
**数据库：** Google Sheets (谷歌表格)

## 架构

```
Apps Script/
├── NoneXBot@OfficialVersion/    # 活跃的生产版本
│   ├── Modules/                 # 模块化代码 (使用此目录)
│   │   ├── NoneXBot.gs          # 主入口点，消息路由
│   │   ├── Params.gs            # 配置与参数
│   │   ├── Core.gs              # Telegram API 封装，电子表格 I/O
│   │   ├── Manage.gs            # 群组管理 (封禁、限制)
│   │   ├── Api.gs               # 外部 API 集成
│   │   └── Utils.gs             # 辅助工具：DFA 过滤，加密
│   └── DB/                      # 数据库架构模板
├── NoneXBot@BetaVersion/        # 已弃用 - 请忽略
└── BotTest/                     # 用于学习的示例实现
```

**主要模块职责：**
- `NoneXBot.gs` - `doPost()` Webhook 入口，消息类型路由，指令处理
- `Params.gs` - 机器人配置 (EXECID, BOTID, KingId)，指令定义，键盘布局
- `Core.gs` - `sendTgMsg()` API 调用，`selectDataFromCell()` 电子表格操作，缓存
- `Manage.gs` - 用户封禁/解封/限制，权限检查，敏感词管理
- `Api.gs` - 天气、ChatGPT、音乐、视频及其他外部 API 查询
- `Utils.gs` - 用于敏感词过滤的 DFA 算法，Base64 加密，消息格式化

## 开发工作流

**无 npm/构建流程** - 这是纯 Google Apps Script 项目：

1. 在本地或 Google Apps Script 编辑器中编辑 `.gs` 文件
2. 将模块内容复制到 GAS 项目中
3. 部署为 Web 应用 (Web App)
4. 将 Telegram Webhook 设置为部署后的 URL
5. 通过 Telegram 机器人交互进行测试

**部署配置 (Params.gs)：**
```javascript
var EXECID = "";              // Google Sheet ID (必填)
var BOTID = "";               // Telegram Bot Token (必填)
var KingId = "";              // 机器人拥有者的 Telegram ID
var EXECNAME = "db_telegram"; // 表格名称
```

## 关键技术细节

**基于 Webhook 的架构：**
- Telegram 调用 GAS 的 `doPost()` 端点
- 无状态请求，使用 Google Sheets 进行持久化存储
- 使用缓存服务 (Cache Service) 存储临时数据（默认 3 小时过期）

**数据库 (Google Sheets) 命名范围：**
- `db_telegram` - 主数据存储
- `db_keywords` - 自动回复关键字
- `db_banwords` - 动态封禁关键字
- `db_sensitivewords` - 敏感词过滤列表

**敏感词过滤：**
- `Utils.gs` 中实现了 DFA (确定性有限自动机) 算法
- 单词使用 Base64 加密存储以保护隐私

## 重要机器人指令

- `/ban [时间]` - 封禁用户 (回复消息时使用)
- `/unban` - 解封用户
- `/restrict [时间]` - 禁言用户
- `/banword [单词]` - 动态添加封禁关键字
- `/sensitiveword [单词]` - 动态添加敏感词
- `/reply` - 拥有者私聊回复转发的消息
- `/chat` - ChatGPT 查询

## 约束与限制

- Google Apps Script 配额（执行时间、触发器限制）
- Telegram API 速率限制
- 作为数据库的 Google Sheets（并非为高吞吐量设计）
- 所有文档均为中文

## 文档

- `README.md` - 项目概览和功能列表
- `COURSE.md` - 完整部署教程 (中文)
- `UPDATELOG.md` - 版本历史
- `Apps Script/NoneXBot@OfficialVersion/Modules/README.md` - 模块技术文档
- `Apps Script/NoneXBot@OfficialVersion/DB/COURSE.md` - 数据库架构指南