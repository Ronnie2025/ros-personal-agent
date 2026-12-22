# 本机安装和排查

2026-12-23 核对。每次先看 [Paseo 安装说明](https://paseo.sh/docs/installation) 和 [Stable 下载页](https://paseo.sh/download)。若与下表不同，以当前官方说明为准。只使用官方渠道和本人账号。

| 系统 | 选包和启动 |
| --- | --- |
| macOS | 在「关于本机」确认系统 13 或更新，按芯片选 Apple Silicon 或 Intel。打开下载项，按提示安装到应用程序并启动。 |
| Windows | 在系统信息确认 x64 或 ARM64，运行匹配的桌面安装包，按向导启动。两家助手也装在同一 Windows 环境。 |
| Linux | 按发行版选 DEB 或 RPM，用系统包管理器安装。用 AppImage 时在属性中允许作为程序执行后打开。核对架构，缺依赖时看发行版提示。 |

桌面版自带本地后台服务。首次启动等初始化完成，检查 Settings 里的本地主机。已有桌面版在 About 看版本。没有独立的 paseo 命令也可继续。系统拦截或来源不明时停下核验。

1. 同一用户的终端依次检查 `claude --version`、`codex --version`。缺哪家，就请用户按 [Claude Code 快速开始](https://code.claude.com/docs/en/quickstart) 或 [Codex CLI 安装页](https://developers.openai.com/codex/cli/) 选择当前系统，安装后重开终端。列计划再安装，禁止自动运行下载的命令。
2. 由本人在本机终端查看 `claude auth status`、`codex login status` 的登录状态，只告诉助手已登录、未登录或未知。助手不要用工具直接读取原始输出。命令不支持就由本人打开对应 CLI 查看。未登录时本人在终端打开 `claude` 或 `codex` 按官方向导完成，助手不读取账户详情、凭据和验证码。
3. 在 [Settings → Host → Providers](https://paseo.sh/docs/providers) 核对 Claude Code、Codex 可用。已有 CLI 时本人也可在本机查 `paseo provider ls`。若终端可用而应用看不到，先核对本机用户和可执行文件搜索路径，重开应用前保存进行中的工作，不自行重置配置。
4. [工作区说明](https://paseo.sh/docs/workspaces) 支持普通目录。两家都选相同主机与文件夹，避开其他副本。若结果不一致，查当前路径、嵌套指令、旧会话上下文和文件更新时间，再开新会话复测。
