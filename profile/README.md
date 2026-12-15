<p align="center">
  <img src="https://raw.githubusercontent.com/TunneldeDev/Tunnelde/main/assets/brand/tunnelde-mark-1024.png" width="112" alt="Tunnelde icon" />
</p>

<h1 align="center">Tunnelde</h1>

<p align="center">
  <strong>SSH, SFTP and remote operations in one focused desktop workbench.</strong><br />
  <strong>在一个桌面工作台中完成 SSH、SFTP 和远程操作。</strong><br />
  Windows · macOS · Linux · Rust + Tauri · Extensible through independent plugins
  <br />支持独立插件扩展
</p>

<p align="center">
  <a href="https://github.com/TunneldeDev/Tunnelde/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/TunneldeDev/Tunnelde?display_name=tag&sort=semver&style=flat-square" /></a>
  <a href="https://github.com/TunneldeDev/Tunnelde/blob/dev/LICENSE"><img alt="License: GPL-3.0-only" src="https://img.shields.io/badge/license-GPL--3.0--only-blue?style=flat-square" /></a>
  <img alt="Platforms" src="https://img.shields.io/badge/platform-Windows%20%7C%20macOS%20%7C%20Linux-4c6fff?style=flat-square" />
  <img alt="Built with Rust and Tauri" src="https://img.shields.io/badge/built%20with-Rust%20%2B%20Tauri-24c8db?style=flat-square" />
</p>

<p align="center">
  <a href="https://github.com/TunneldeDev/Tunnelde/releases/latest"><strong>Download Tunnelde</strong></a>
  ·
  <a href="https://github.com/TunneldeDev/Tunnelde">Source code</a>
  ·
  <a href="https://github.com/TunneldeDev/Tunnelde-hub">Plugin Hub</a>
  ·
  <a href="https://github.com/TunneldeDev/Tunnelde-plugin-sdk">Plugin SDK</a>
</p>

Tunnelde brings remote hosts, terminals, dual-pane files, transfers, port forwarding and monitoring
into one dockable desktop workspace. It is built for people who work across machines every day and
want a fast local experience without giving up extensibility.

Tunnelde 将远程主机、终端、双栏文件管理、传输、端口转发与性能监控整合到同一个可停靠桌面工作区。
面向每天跨机器工作的人，强调本地速度、明确权限与可扩展性。

## Why Tunnelde / 为什么选择 Tunnelde

- **One workspace, fewer context switches / 集中管理远程工作** — Keep terminals, files, transfers and monitoring together. 在同一工作区管理终端、文件、传输和监控。
- **A lightweight desktop workbench / 轻量桌面工作台** — Rust and Tauri power SSH, SFTP and remote operations. 基于 Rust 和 Tauri 构建，内置 SSH、SFTP 与远程操作。
- **Extensible by design / 按需扩展** — Independent plugins add commands, panels, themes, file tools and integrations. 通过独立插件添加命令、面板、主题、文件工具与集成。
- **Permission-aware plugins / 插件权限管理** — Built-in desktop features do not require Node; executable plugins require authorization. 桌面内置功能无需 Node，可执行插件需要授权。
- **Open source / 开源** — GPL-3.0-only, with releases for Windows, macOS and Linux. 采用 GPL-3.0-only，支持 Windows、macOS 和 Linux。

## Explore the ecosystem / 探索项目生态

| Project / 项目 | What it provides / 项目介绍 |
| --- | --- |
| **[Tunnelde](https://github.com/TunneldeDev/Tunnelde)** | Desktop SSH, SFTP and remote operations workbench. 桌面 SSH、SFTP 与远程操作工作台。 |
| **[Tunnelde Hub](https://github.com/TunneldeDev/Tunnelde-hub)** | Plugin and theme marketplace, registry and package releases. 插件与主题市场、注册表和发布包。 |
| **[Plugin SDK](https://github.com/TunneldeDev/Tunnelde-plugin-sdk)** | RPC/frontend SDK, validators, packaging and development documentation. RPC 与前端 SDK、校验、打包和开发文档。 |
| **[Plugin Template](https://github.com/TunneldeDev/Tunnelde-plugin-template)** | Starter for an independent plugin repository. 独立插件仓库的项目模板。 |
| **[Assistant Runtime](https://github.com/TunneldeDev/Tunnelde-assistant-runtime)** | Shared runtime for official AI, Codex, Claude Code and Pi plugins. 官方 AI、Codex、Claude Code 和 Pi 插件的共享运行时。 |

### Official plugins / 官方插件

| | | |
| --- | --- | --- |
| [Tunnelde AI](https://github.com/TunneldeDev/Tunnelde-plugin-tunnelde-ai) | [Codex](https://github.com/TunneldeDev/Tunnelde-plugin-tunnelde-codex) | [Claude Code](https://github.com/TunneldeDev/Tunnelde-plugin-tunnelde-claude-code) |
| [Pi](https://github.com/TunneldeDev/Tunnelde-plugin-tunnelde-pi) | [Tunnelde MCP](https://github.com/TunneldeDev/Tunnelde-plugin-tunnelde-mcp) | [SSHFS](https://github.com/TunneldeDev/Tunnelde-plugin-sshfs) |
| [SSHFS Lite](https://github.com/TunneldeDev/Tunnelde-plugin-sshfs-lite) | [Syntax Highlighting](https://github.com/TunneldeDev/Tunnelde-plugin-syntax-highlighting) | [Studio Themes](https://github.com/TunneldeDev/Tunnelde-plugin-studio-themes) |
| [File Previews](https://github.com/TunneldeDev/Tunnelde-plugin-file-previews) | [File Icons](https://github.com/TunneldeDev/Tunnelde-plugin-file-icons) | [JSON Formatter](https://github.com/TunneldeDev/Tunnelde-plugin-json-formatter) |
| [JSONL Log Viewer](https://github.com/TunneldeDev/Tunnelde-plugin-jsonl-log-viewer) | [CSV to JSON](https://github.com/TunneldeDev/Tunnelde-plugin-csv-to-json) | [Timestamp Converter](https://github.com/TunneldeDev/Tunnelde-plugin-timestamp) |
| [UUID Generator](https://github.com/TunneldeDev/Tunnelde-plugin-uuid) | [Text Checksum](https://github.com/TunneldeDev/Tunnelde-plugin-text-checksum) | [Byte Units](https://github.com/TunneldeDev/Tunnelde-plugin-byte-units) |
| [Unix Permissions](https://github.com/TunneldeDev/Tunnelde-plugin-unix-permissions) | [Unicode Inspector](https://github.com/TunneldeDev/Tunnelde-plugin-unicode-inspector) | |

Browse the complete catalogue in **[Tunnelde Hub](https://github.com/TunneldeDev/Tunnelde-hub#available-packages)**.

完整插件目录见 **[Tunnelde Hub](https://github.com/TunneldeDev/Tunnelde-hub#available-packages)**。

## Build a plugin / 开发插件

1. Create a repository from **[Tunnelde-plugin-template](https://github.com/TunneldeDev/Tunnelde-plugin-template)**.
2. Follow the **[Plugin SDK guide](https://github.com/TunneldeDev/Tunnelde-plugin-sdk/blob/main/sdk/README.md)**.
3. Build, verify and package the plugin.
4. Register it through a pull request to **[Tunnelde Hub](https://github.com/TunneldeDev/Tunnelde-hub)**.

Plugin releases are independent of desktop releases. Executable plugins run with the local user's
permissions; API permissions are not an operating-system sandbox. Themes are data-only.

1. 使用 **[Tunnelde-plugin-template](https://github.com/TunneldeDev/Tunnelde-plugin-template)** 创建仓库。
2. 阅读 **[插件 SDK 指南](https://github.com/TunneldeDev/Tunnelde-plugin-sdk/blob/main/sdk/README.md)**。
3. 构建、验证并打包插件。
4. 向 **[Tunnelde Hub](https://github.com/TunneldeDev/Tunnelde-hub)** 提交 Pull Request 注册插件。

插件独立于桌面应用发布。可执行插件以本地用户的权限运行，API 权限不提供操作系统沙箱。主题包仅包含数据。

## Contributing and support / 参与贡献与获取帮助

The desktop app develops on `dev` and publishes stable releases from `main`. Read the
[Tunnelde contribution guide](https://github.com/TunneldeDev/Tunnelde/blob/dev/CONTRIBUTING.md)
before opening an issue or pull request.

- **Bug reports and feature requests:** use the issue forms in the relevant repository.
- **Plugin review:** open a pull request in [Tunnelde Hub](https://github.com/TunneldeDev/Tunnelde-hub).
- **Security reports:** follow [SECURITY.md](https://github.com/TunneldeDev/Tunnelde/blob/dev/SECURITY.md); do not disclose vulnerabilities publicly.

桌面应用在 `dev` 分支开发，从 `main` 分支发布稳定版。提交 Issue 或 Pull Request 前，请阅读
[Tunnelde 贡献指南](https://github.com/TunneldeDev/Tunnelde/blob/dev/CONTRIBUTING.zh-cn.md)。

- **问题与功能建议**：使用对应仓库的 Issue 表单。
- **插件审核**：向 [Tunnelde Hub](https://github.com/TunneldeDev/Tunnelde-hub) 提交 Pull Request。
- **安全问题**：请依照 [SECURITY.zh-cn.md](https://github.com/TunneldeDev/Tunnelde/blob/dev/SECURITY.zh-cn.md) 私下报告。

---

<p align="center">
  <sub>Copyright © 2026 TunneldeDev · GPL-3.0-only</sub>
</p>
