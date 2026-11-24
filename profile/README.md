<p align="center">
  <img src="https://raw.githubusercontent.com/TunneldeDev/Tunnelde/main/assets/brand/tunnelde-mark-1024.png" width="112" alt="Tunnelde icon" />
</p>

<h1 align="center">Tunnelde</h1>

<p align="center">
  <strong>SSH, SFTP and remote operations in one focused desktop workbench.</strong><br />
  Windows · macOS · Linux · Rust + Tauri · Extensible through independent plugins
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

## Build a plugin

1. Create a repository from **[Tunnelde-plugin-template](https://github.com/TunneldeDev/Tunnelde-plugin-template)**.
2. Follow the **[Plugin SDK guide](https://github.com/TunneldeDev/Tunnelde-plugin-sdk/blob/main/sdk/README.md)**.
3. Build, verify and package the plugin.
4. Register it through a pull request to **[Tunnelde Hub](https://github.com/TunneldeDev/Tunnelde-hub)**.

Plugin releases are independent of desktop releases. Executable plugins run with the local user's
permissions; API permissions are not an operating-system sandbox. Themes are data-only.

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
