---
name: install-tracker
description: >
  Track every tool, package, plugin, and dependency installed by AI agents.
  Maintains a living document of all installations with versions, paths, and uninstall instructions.

  记录 AI Agent 安装的所有工具、插件和依赖项。
  自动维护安装清单，包含版本、路径和卸载指南。

triggers:
  - install: 安装/install/pip install/npm install/brew install/apt install
  - uninstall: 卸载/uninstall/remove/删除/pip uninstall/npm uninstall
  - track: 记录/track/log/追踪
  - list: 列出/list/清单/已安装/what's installed/装了什么
  - cleanup: 清理/cleanup/clean up/清除

metadata:
  author: shi
  version: "1.0.0"
  repository: ""
---

# Install Tracker — AI Agent 安装记录器

自动追踪和记录 AI Agent 安装的所有工具、包和依赖。

## 核心规则

**每次安装新工具后，必须更新安装记录文档。**

记录文档路径由用户指定（默认：工作目录下的 `installed-packages.md`）。

## 触发时机

以下操作完成后，必须更新记录：

1. **pip / pipx install** — Python 包
2. **npm install -g** — Node.js 全局包
3. **brew install** — Homebrew 包
4. **apt install** — 系统包
5. **docker run / docker pull** — Docker 镜像和容器
6. **手动下载安装** — .pkg / .dmg / curl 下载的二进制
7. **MCP 服务注册** — mcporter config add 等
8. **配置文件创建** — cookie、API key、config 文件

## 记录格式

安装记录文档使用以下结构：

```markdown
# 安装记录

## 系统级安装
| 工具 | 版本 | 安装方式 | 路径 | 用途 |
|------|------|----------|------|------|

## Python 包（虚拟环境路径）
| 包名 | 版本 | 用途 |
|------|------|------|

## npm 全局包（全局目录路径）
| 包名 | 用途 |
|------|------|

## Docker 容器
| 容器名 | 镜像 | 端口 | 用途 |
|--------|------|------|------|

## MCP 服务
| 服务名 | 类型 | 地址/命令 |
|--------|------|-----------|

## 配置文件
| 文件 | 路径 |
|------|------|

## 卸载指南
（按类别提供卸载命令）
```

## 操作指南

### 安装后更新记录

每次安装完成后：

1. 读取当前记录文档
2. 将新安装的工具添加到对应分类表格中
3. 如有新的配置文件生成，同步更新「配置文件」部分
4. 更新「卸载指南」部分
5. 更新文档底部的「最后更新」日期

### 用户查询已安装内容

当用户问「装了什么」「已安装列表」时：

1. 读取记录文档
2. 按分类汇总展示
3. 如文档不存在，扫描系统生成初始记录

### 卸载工具

当用户要求卸载时：

1. 查阅记录文档确认安装方式和路径
2. 执行对应的卸载命令
3. 从记录文档中移除该条目
4. 更新「最后更新」日期

### 批量清理

当用户要求清理时：

1. 读取记录文档
2. 逐项检查工具是否仍在使用
3. 列出建议清理的项目，等待用户确认
4. 执行清理并更新记录

## 注意事项

- **不要遗漏依赖项**：主包的关键依赖也应记录
- **区分直接安装和依赖安装**：标注哪些是主动安装、哪些是被依赖拉入
- **记录安装来源**：pip/npm/brew/手动下载/docker，便于后续维护
- **保持文档与实际状态同步**：如发现文档与实际不符，主动修正
