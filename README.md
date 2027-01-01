<p align="center">
  <img src="https://raw.githubusercontent.com/TunneldeDev/.github/main/assets/tunnelde.png" width="112" alt="Tunnelde icon" />
</p>

<h1 align="center">Tunnelde</h1>

<p align="center">
  <strong>SSH, SFTP and remote operations in one focused desktop workbench.</strong><br />
  Windows · macOS · Linux · Rust + Tauri · Extensible through independent plugins
</p>

<p align="center">
  <a href="https://github.com/TunneldeDev/Tunnelde/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/TunneldeDev/Tunnelde?display_name=tag&sort=semver&style=flat-square" /></a>
  <a href="https://github.com/TunneldeDev/Tunnelde/blob/dev/LICENSE"><img alt="License: GPL-3.0-only" src="https://img.shields.io/badge/license-GPL--3.0--only-blue?style=flat-square" /></a>
  <img alt="Platforms" src="https://img.shields.io/badge/platform-Windows%20%7C%20macOS%20%7C%20Linux-526a81?style=flat-square" />
  <img alt="Built with Rust and Tauri" src="https://img.shields.io/badge/built%20with-Rust%20%2B%20Tauri-435a70?style=flat-square" />
</p>

<p align="center">
  <a href="https://tunnelde.dev/en-us/">Website</a> ·
  <a href="https://tunnelde.dev/en-us/download/"><strong>Download Tunnelde</strong></a> ·
  <a href="https://docs.tunnelde.dev/en-us/">Documentation</a> ·
  <a href="https://plugins.tunnelde.dev/en-us/">Plugin marketplace</a>
  <br />
  <a href="https://tunnelde.dev/zh-cn/">官网</a> ·
  <a href="https://tunnelde.dev/zh-cn/download/"><strong>下载 Tunnelde</strong></a> ·
  <a href="https://docs.tunnelde.dev/zh-cn/">使用文档</a> ·
  <a href="https://plugins.tunnelde.dev/zh-cn/">插件市场</a>
</p>

<p align="center">
  <a href="https://github.com/TunneldeDev/Tunnelde">Desktop source / 桌面源码</a> ·
  <a href="https://github.com/TunneldeDev/Tunnelde-hub">Hub repository / Hub 仓库</a> ·
  <a href="https://github.com/TunneldeDev/Tunnelde-plugin-sdk">Plugin SDK / 插件 SDK</a>
</p>

Tunnelde brings remote hosts, terminals, dual-pane files, transfers, port forwarding and monitoring
into one dockable desktop workspace. It is built for people who work across machines every day and
want a fast local experience without giving up extensibility.

Tunnelde 将远程主机、终端、双栏文件管理、传输、端口转发与性能监控整合到同一个可停靠桌面工作区。
面向每天跨机器工作的人，强调本地速度、明确权限与可扩展性。

## Why Tunnelde

- **One workspace, fewer context switches.** Keep terminals, files, transfers and monitoring together.
- **Local-first desktop performance.** Rust + Tauri powers native SSH, SFTP and remote operations.
- **Extensible by design.** Commands, panels, themes, file tools and integrations ship as independent plugins.
- **Clear security boundaries.** Built-in desktop features do not require Node; executable plugins need explicit authorization.
- **Open source.** GPL-3.0-only, with releases for Windows, macOS and Linux.

## Explore the ecosystem

| Project | What it provides |
| --- | --- |
| **[Tunnelde](https://github.com/TunneldeDev/Tunnelde)** | The desktop SSH, SFTP and remote-ops workbench. Start here. |
| **[Tunnelde Hub](https://github.com/TunneldeDev/Tunnelde-hub)** | Reviewed plugin and theme marketplace, registry and package releases. |
| **[Plugin SDK](https://github.com/TunneldeDev/Tunnelde-plugin-sdk)** | Versioned RPC/frontend SDK, validators, packaging and development documentation. |
| **[Plugin Template](https://github.com/TunneldeDev/Tunnelde-plugin-template)** | A ready-to-use starter for an independent plugin repository. |
| **[Tunnelde Agent](https://github.com/TunneldeDev/Tunnelde-agent)** | Optional native MCP stdio bridge and persistent remote supervisor. |
| **[Assistant Runtime](https://github.com/TunneldeDev/Tunnelde-assistant-runtime)** | Shared runtime behind the official AI, Codex, Claude Code and Pi plugins. |

### Official plugins

Browse [all plugins](https://plugins.tunnelde.dev/en-us/plugins/) or [themes](https://plugins.tunnelde.dev/en-us/themes/) in the marketplace.

在插件市场浏览[全部插件](https://plugins.tunnelde.dev/zh-cn/plugins/)或[主题](https://plugins.tunnelde.dev/zh-cn/themes/)。

| Category | Source repositories |
| --- | --- |
| AI and MCP | [Tunnelde AI](https://github.com/TunneldeDev/Tunnelde-plugin-tunnelde-ai) · [Codex](https://github.com/TunneldeDev/Tunnelde-plugin-tunnelde-codex) · [Claude Code](https://github.com/TunneldeDev/Tunnelde-plugin-tunnelde-claude-code) · [Pi](https://github.com/TunneldeDev/Tunnelde-plugin-tunnelde-pi) · [Tunnelde MCP](https://github.com/TunneldeDev/Tunnelde-plugin-tunnelde-mcp) |
| SSH and commands | [Quick Commands](https://github.com/TunneldeDev/Tunnelde-plugin-quick-commands) · [SSHFS](https://github.com/TunneldeDev/Tunnelde-plugin-sshfs) · [SSHFS Lite](https://github.com/TunneldeDev/Tunnelde-plugin-sshfs-lite) |
| Files and editing | [File Previews](https://github.com/TunneldeDev/Tunnelde-plugin-file-previews) · [File Icons](https://github.com/TunneldeDev/Tunnelde-plugin-file-icons) · [Syntax Highlighting](https://github.com/TunneldeDev/Tunnelde-plugin-syntax-highlighting) · [Prettier](https://github.com/TunneldeDev/Tunnelde-plugin-prettier) |
| Appearance | [Studio Themes](https://github.com/TunneldeDev/Tunnelde-plugin-studio-themes) · [Application Icons](https://github.com/TunneldeDev/Tunnelde-plugin-application-icons) |

## Build a plugin

1. Create a repository from **[Tunnelde-plugin-template](https://github.com/TunneldeDev/Tunnelde-plugin-template)**.
2. Follow the [Plugin SDK guide](https://docs.tunnelde.dev/en-us/sdk/) and consult the [SDK reference on GitHub](https://github.com/TunneldeDev/Tunnelde-plugin-sdk/blob/main/sdk/README.md).
3. [Build, test and publish the plugin](https://plugins.tunnelde.dev/en-us/publish/) from its own repository.
4. Submit a [catalogue pull request](https://github.com/TunneldeDev/Tunnelde-hub/blob/main/CONTRIBUTING.md) to **[Tunnelde Hub](https://github.com/TunneldeDev/Tunnelde-hub)**.

Plugin releases are independent of desktop releases. Executable plugins run with the local user's
permissions; API permissions are not an operating-system sandbox. Themes are data-only.

开发插件时，请参考[插件 SDK 指南](https://docs.tunnelde.dev/zh-cn/sdk/)和[发布指南](https://plugins.tunnelde.dev/zh-cn/publish/)。发布后，向 Tunnelde Hub [提交收录申请](https://github.com/TunneldeDev/Tunnelde-hub/blob/main/CONTRIBUTING.zh-cn.md)。

## Contributing and support

The desktop app develops on `dev` and publishes stable releases from `main`. Read the
[Tunnelde contribution guide](https://github.com/TunneldeDev/Tunnelde/blob/dev/CONTRIBUTING.md)
before opening an issue or pull request.

- **Bug reports and feature requests:** use the issue forms in the relevant repository.
- **Plugin review:** open a pull request in [Tunnelde Hub](https://github.com/TunneldeDev/Tunnelde-hub).
- **Security reports:** follow [SECURITY.md](https://github.com/TunneldeDev/Tunnelde/blob/dev/SECURITY.md); do not disclose vulnerabilities publicly.

---

<p align="center">
  <sub>Copyright © 2026 TunneldeDev · GPL-3.0-only</sub>
</p>
