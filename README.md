# MCPWindow v0.9.0

[简体中文](#zh) · [English](#en) · [MITNC-1.0](LICENSE)

<a id="zh"></a>
## 简体中文

[产品页](https://software.terrafin.top/mcpwindow.html)

> **对公发布与隐私声明**
>
> 仅在确认发布新版本时统一更新本仓库。严禁公开个人信息、私人邮箱、本机路径、内网与设备标识、服务器配置、配对信息、凭证及运行日志。发布前须审查源码、文档、图片元数据和 Git 历史。提交作者、提交者及附注标签创建者均须使用 GitHub noreply 邮箱。

跨平台 MCP 服务器可视化管理台（Windows / macOS / Linux，优先适配 Windows 与 macOS）。支持多个独立 MCP 服务器的接入、真实状态探测、进程托管、分区授权和第三方 Tool 插件扩展。

### 功能

- **总览仪表盘**：服务器状态分布、14 天访问/崩溃趋势、24 小时访问走势、热门工具排行；支持手动同步最新访问日志并即时重算统计图表
- **分区管理**：业务维度 + 工程维度双视角，支持新建、搜索、编辑、归档和删除；服务器接入窗口可直接新建所属分区并自动选中，删除分区会归档其下服务器并回收相关授权
- **多服务器接入与管理**：在主控台独立展示和管理多个 MCP 服务器，支持查看连接配置、访问凭证、运行趋势和日志详情；可手动接入或一键导入标准 `mcp.json`（`mcpServers` 格式）
- **卡片手动排序**：长按服务器卡片后拖动，位置限制在服务器列表内，松手保存手动顺序；指针接近窗口上下边缘时自动滚动避让并补偿卡片位置，离开边缘、取消或松手后停止；普通点击仍进入详情，刷新后保持排序
- **批量与配置克隆**：分组选择服务器后批量启动、停止、归档或移动分区，逐台执行并报告结果；可克隆独立配置，同一分区禁止同名服务器
- **Tags、收藏和自定义视图**：按名称、描述、命令或 Tags 搜索，筛选收藏，保存最多 20 组包含分区、标签和收藏条件的自定义视图
- **多种连接认证**：HTTP(S) 服务器接入支持 **Bearer Token、Basic Auth、API Key** 下拉选择；API Key 可自定义请求头，认证配置真实用于 MCP `initialize` 握手和状态探测
- **真实运行探测**：等待本机加密配置恢复后自动重新探测（不读缓存），校验 MCP 协议版本、能力与服务信息（在线 / 需凭证 / 离线），普通 HTTP 200 不会误判在线；桌面端通过 Electron 网络栈遵循 macOS / Windows 系统代理，长期运行时每 30 分钟自动刷新，支持手动刷新和异常诊断
- **独立进程托管与资源监控（桌面版）**：本地 MCP 由独立守护进程托管，应用启动只按配置与凭证确认状态，应用退出或最小化不会改变 MCP 运行状态；重新打开后自动恢复受管进程状态。支持真实启动、停止、重启和进程树回收，启动须通过 stdio `initialize` 握手；每 10 秒采样 CPU、内存与运行时长
- **主题化关闭窗口与系统托盘**：关闭管理窗口时通过同风格弹窗选择最小化、退出或取消；最小化后主窗口从任务栏隐藏并驻留右下角系统托盘，单击图标恢复，托盘菜单支持打开和退出。两种关闭选择均不影响 MCP 服务器
- **远程实时管理**：配置独立管理代理地址与全局 admin 凭证后，启停、分区新增/删除、凭证发放/修改/吊销直接下发到对应服务器；服务器确认并回读成功后才更新界面，失败会显示原因。进程运行状态与 MCP 访问状态分别核实：进程运行但普通访问凭证缺失或无效时显示“需凭证”，不会误判为进程停止，也不会在退出应用时发送远程停止命令
- **第三方凭证发放与到期提醒**：支持 Bearer Token、Basic Auth、API Key 三种认证类型，可自动生成或手动填写密钥、自定义 API Key 请求头，并按分区授权、限流、设置有效期、启停或吊销；总览提醒已过期仍启用及 7 天内到期凭证
- **日志统计与持续同步**：访问次数与崩溃趋势、访问端点分布、来源客户端分布及访问与崩溃明细；桌面版启动及每 30 分钟同步本地访问日志，配置管理端时改用远程 `GET /manage/access-logs`，因此 macOS 无需服务器本地文件也能持续获取 TerraFin 日志；手动“重新探测”也会同步，按服务器与来源键去重，支持 TerraFin `request.log` 和常见 JSONL 访问日志；总览和日志统计均提供“刷新日志”，同步新增记录并重新生成可视化图表
- **首次历史记录导入**：手动接入或导入新 MCP 服务器后，自动检测其项目目录及常见日志位置；发现历史记录时弹窗询问，确认后才导入，未发现则正常接入；拒绝历史导入后仅同步之后的新记录，检测不同步密钥文件且不扫描全盘
- **AI 辅助管理**：可配置多个 API 提供方和 API Key，通过下拉框选择模型；兼容 OpenAI Chat Completions、OpenAI Responses 与 Anthropic Messages 协议，可适配 ChatGPT、Claude、DeepSeek、Kimi、千问等服务；管理操作须经用户授权确认
- **智能配置与软件更新**：添加服务器窗口支持本地粘贴 `mcp.json`，识别 stdio、远程地址、Bearer／Basic／API Key 及环境变量并填写，核对保存后才生效；设置窗口从下载站 Nginx 提供的 `version.json` 检查新版本，弹窗确认后下载对应平台安装包、校验 SHA-256，再启动系统安装器并退出应用；macOS 打开 DMG，Windows 启动安装程序。下载地址限定为下载站 HTTPS 来源，新增界面均支持中英文
- **Tool 插件扩展**：导入第三方 Tool 插件扩展 MCPWindow 自身功能，支持多插件独立启停、调用和删除，并提供参数 Schema 校验与权限隔离；支持已安装插件搜索、状态筛选、名称／版本／发布者排序，以及最多 50 条本地操作记录与失败原因回查；支持 SemVer、HTTPS 更新检查、SHA-256 完整性摘要及受信任来源管理。完整性摘要不是公钥身份签名，来源信任也不会绕过权限或校验
- **浏览器 Companion 扩展**：支持中文／English 一键切换并在本机保存语言偏好；透明线性图钉固定管理面板，加宽界面并支持直接拖动 MCPWindow 标题区在视口内移动、保存位置；本地智能识别 `mcp.json` 并填写认证配置、服务器搜索、状态筛选、名称／状态／最近探测排序及操作记录、服务器卡片长按排序、可视化详情与单台状态刷新；排序拖动接近窗口上下边缘时自动滚动避让，离开边缘、取消或松手后停止；通过浏览器 alarms 每 30 分钟同步访问日志，在详情中展示 14 天趋势、24 小时分布和热门端点；详见 `browser-extension/README.md`
- **界面个性化**：支持中文 / English 切换和多套主题，默认主题与软件 Logo 保持一致；适配窄窗口显示
- **配置备份恢复**：导出脱敏配置备份，按名称合并恢复并自动跳过冲突、重映射分区和清除敏感字段

### 当前版本

**0.9.0**：Android 移动端上线——扫码配对桌面端，远程查看服务状态与数据、接收告警、远程启停与增删服务器，支持中英双语与多套主题；iOS 源码同步提供（模拟器验证通过）。桌面端新增云端隧道配对（cloudflared 快速隧道，跨网络连接）与配对快照即时推送；配对接口改用 Authorization 头鉴权。

### 扩展与移动端

- **浏览器扩展增强**：提供告警提醒、快捷跳转和远程 HTTP MCP 受控操作；本地 stdio 管理通过 Native Messaging 或桌面 companion service 与 MCPWindow 连接
- **移动端（Flutter / Android）**：扫码或手动配对桌面端，查看服务器状态、接收告警、远程启停与增删服务器，全部写操作经桌面端确认执行；支持中英双语与多套主题；移动端不直接托管本地 MCP 进程
- **安全边界**：沿用凭证加密、权限隔离和用户确认机制；浏览器与移动端不暴露完整管理凭证，高风险操作必须经过授权审批

### 许可与部署说明

本仓库的自有代码采用 [MIT + NO CLAUDE License（MITNC-1.0）](./LICENSE)，标识为 `LicenseRef-MITNC-1.0`。这是源码可用许可。第 2 条列出的排除方（包括 Anthropic 及其关联方）不获得授权。其他用户可按协议使用、修改、分发和商用，复制或分发时须保留版权、许可声明和排除条款。第三方组件和媒体素材按各自的许可使用。

- 配置默认保存在本机。远程管理、配对、AI 和日志同步会与所选服务通信，请先检查授权和数据范围。
- 公开源码中 `bundledLocalServers` 默认为空。请在本机导入自己的配置，切勿写入源码。
- 主进程启动日志写入系统临时目录 `mcpwindow-main.log`，便于部署后排障

### 技术栈

Vite + React 18 + TypeScript + Zustand（localStorage 持久化）+ ECharts + Electron + electron-builder

### 版本历史

见 [CHANGELOG.md](CHANGELOG.md)。

### 开发

推荐使用 Node.js 24 和 npm。开发命令按需分别执行。另见[浏览器扩展](browser-extension/README.md)与[移动端](mobile/README.md)。

```bash
git clone https://github.com/SimWecan/MCPWindow-OpenSource.git
cd MCPWindow-OpenSource
npm ci               # 按锁文件安装依赖
npm run dev          # 浏览器预览（http://localhost:7100）
npm run dev:electron # Electron 开发模式（Windows / macOS / Linux 均可用）
npm test             # 前端单元测试（含 30 分钟轮询调度）
npm run test:e2e     # 真实 Electron 窗口交互测试
```

### 打包分发

```bash
npm run electron:dir    # 免安装目录产物（release/，可用 MCPWINDOW_OUT 覆盖输出目录）
npm run electron:build  # 完整安装包
# Windows -> NSIS + portable；macOS -> dmg + zip；Linux -> AppImage + deb
```

国内网络环境建议配置二进制镜像：

```bash
export ELECTRON_MIRROR="https://npmmirror.com/mirrors/electron/"
export ELECTRON_BUILDER_BINARIES_MIRROR="https://npmmirror.com/mirrors/electron-builder-binaries/"
```

> 应用资源默认封装为 `app.asar`。需要签名分发时，通过 `CSC_LINK` 提供证书路径或 base64 内容，并用 `CSC_KEY_PASSWORD` 提供证书密码；未配置证书时生成的是未签名包，不代表已完成签名。
> macOS 打包需在 macOS 上执行；无证书的 CI 构建可配 `CSC_IDENTITY_AUTO_DISCOVERY=false` 明确跳过签名。
> 打包入口为 `scripts/build.cjs`（程序化调用 electron-builder，规避 CLI 与部分 Node 版本的参数解析兼容问题）。

### 目录结构

```
MCPWindow/
├── build/              # 应用图标（icon.ico / icon.png）
├── electron/           # Electron 主进程与预加载脚本（.cts，输出 .cjs；含进程托管 IPC）
├── scripts/            # build.cjs 程序化打包入口
├── src/
│   ├── pages/          # 功能页：总览 / 分区 / 服务器（主控台+详情）/ 凭证 / 日志 / AI
│   ├── store/          # zustand 全局状态（含种子数据、持久化）
│   ├── data/           # 确定性种子数据 + 本机 mcp.json 导入解析
│   ├── components/     # ECharts 封装、弹窗、服务器表单
│   └── utils/          # 统计聚合、在线探测、进程控制
└── release-*/          # 打包输出（MCPWINDOW_OUT 可覆盖）
```

---

<a id="en"></a>
## English

[Product page](https://software.terrafin.top/mcpwindow.html)

MCPWindow is a desktop console for managing Model Context Protocol (MCP) servers on Windows, macOS and Linux. Connect multiple servers, monitor their health, manage local processes and control access by project or business partition.

> **Public releases and privacy**
>
> This repository is updated only when a new release is confirmed. Never publish personal information, private email addresses, local paths, network or device identifiers, server configurations, pairing details, credentials or runtime logs. Review source, documentation, image metadata and Git history before publication. Authors, committers and annotated tag creators must use GitHub noreply addresses.

### Features

- **Dashboard and logs** — Inspect server health, access volume, crashes, popular tools and a 14-day activity history. Choose whether to import existing logs when connecting a server. The desktop app can refresh logs on demand and every 30 minutes.
- **Servers and partitions** — Import an MCP configuration or add a server manually. Group servers by project or business unit, clone configurations, reorder cards and apply bulk actions. Search by command, description or tag, mark favorites and save up to 20 filtered views.
- **Connections and credentials** — Probe protocol capabilities and authentication status. Configure bearer tokens, Basic authentication or API keys. Scope credentials to partitions, set limits and expiry dates, and revoke access.
- **Desktop controls** — Supervise local processes, inspect resource use and minimize to the tray. Connect a management agent to control a remote server. Administrative AI actions require confirmation.
- **Integrations** — Configure multiple AI providers and models, install tool plugins with scoped permissions and review plugin activity. Preview imported settings, confirm updates and check downloaded installers against SHA-256 digests.
- **Preferences and recovery** — Choose Chinese or English, switch themes and export sanitized configuration backups. Restored configurations require fresh secrets.

### Version 0.9.0 and companion apps

The [Flutter companion](mobile/README.md) pairs with the desktop app by QR code or manual entry. Android users can inspect status, receive alerts and request server operations. The repository also includes iOS source. The desktop app supports optional tunnel pairing and sends snapshot updates. Pairing uses an authorization header. Server processes remain on the desktop.

The [browser companion](browser-extension/README.md) provides configuration import, search, status checks, card sorting and log charts. Use the desktop app for local process control. See the [changelog](CHANGELOG.md) for release history.

### Development

The desktop application uses React 18, TypeScript, Vite, Zustand, ECharts and Electron. Use Node.js 24 and npm. Run the development and test commands separately as needed.

```sh
git clone https://github.com/SimWecan/MCPWindow-OpenSource.git
cd MCPWindow-OpenSource
npm ci
npm run dev           # Browser preview at http://localhost:7100
npm run dev:electron  # Desktop development
npm test              # Type checks for Electron and frontend unit tests
npm run test:e2e      # Electron window tests
npm run test:pairing  # Desktop pairing transport
```

The public build ships with an empty `bundledLocalServers` list. Import your own settings locally. Remote management, pairing, AI and log synchronization communicate with the selected services. Check their permissions before enabling them. The desktop startup log is stored in the system temporary directory.

### Packaging

```sh
npm run electron:dir
npm run electron:build
```

The first command produces an unpacked application. The second creates platform installers using `scripts/build.cjs` and electron-builder. Windows targets NSIS and portable builds, macOS targets DMG and ZIP, and Linux targets AppImage and deb. Override the output directory with `MCPWINDOW_OUT`. Build macOS artifacts on macOS. Keep signing material outside the repository and supply it through the build environment.

The renderer is in `src/`, Electron process and preload code in `electron/`, build assets in `build/`, and packaging utilities in `scripts/`. The browser extension and mobile client have their own directories and setup guides.

### License

Original code is available under the [MIT + NO CLAUDE License](LICENSE) (`LicenseRef-MITNC-1.0`). This source-available license excludes the parties listed in Section 2, including Anthropic and its affiliates. Keep the copyright, license and exclusion terms when copying or distributing the code. Third-party components and media retain their own licenses.
