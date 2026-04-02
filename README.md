# Install Tracker

A Claude Code skill that automatically tracks every tool, package, and dependency installed by AI agents.

AI Agent 安装记录器 — 自动追踪 Agent 安装的所有工具和依赖。

## Problem

AI agents install tools, packages, and services during conversations, but there's no persistent record of what was installed, where it lives, or how to uninstall it. Over time, your system accumulates forgotten packages, orphaned Docker containers, and mystery config files.

## Solution

This skill instructs Claude Code to maintain a living `installed-packages.md` document that tracks:

- **System-level tools** (Python, Node.js, CLI tools)
- **Python packages** (pip/pipx, with virtualenv paths)
- **npm packages** (global installs)
- **Docker containers** (images, ports, names)
- **MCP services** (registered endpoints)
- **Config files** (cookies, API keys, settings)
- **Uninstall instructions** for everything

## Install

Copy the `SKILL.md` file to your Claude Code skills directory:

```bash
# Create skill directory
mkdir -p ~/.claude/skills/install-tracker

# Copy skill file
cp SKILL.md ~/.claude/skills/install-tracker/SKILL.md
```

Or clone this repo:

```bash
git clone https://github.com/YOUR_USERNAME/install-tracker-skill.git ~/.claude/skills/install-tracker
```

## Usage

Once installed, the skill activates automatically whenever Claude Code installs something. You can also trigger it manually:

- **"装了什么"** / **"what's installed"** — View all tracked installations
- **"卸载 xxx"** / **"uninstall xxx"** — Uninstall and remove from tracking
- **"清理不用的工具"** / **"cleanup unused tools"** — Review and clean up

## Example Output

The skill maintains a markdown document like this:

```markdown
# 安装记录

## Python 包（~/.my-venv/）
| 包名 | 版本 | 用途 |
|------|------|------|
| yt-dlp | 2026.3.17 | YouTube/B站视频下载 |
| rdt-cli | 0.4.1 | Reddit 搜索和阅读 |

## Docker 容器
| 容器名 | 镜像 | 端口 | 用途 |
|--------|------|------|------|
| xiaohongshu-mcp | xpzouying/xiaohongshu-mcp | 18060 | 小红书 MCP |
```

## Compatibility

- Works with any Claude Code environment (CLI, VS Code, JetBrains)
- Tracks installations from any package manager (pip, npm, brew, apt, docker, etc.)
- Bilingual triggers (English + Chinese)

## License

MIT
