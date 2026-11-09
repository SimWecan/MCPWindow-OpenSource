# MCPWindow Mobile

MCPWindow 的 Flutter 移动端工程，面向 Android 与 iOS。

## 定位

移动端是桌面端的便捷入口，不直接托管本地 MCP 进程：

- 一眼查看关键服务器状态；
- 接收离线、崩溃和凭证到期告警；
- 审批高风险操作；
- 远程启动、停止和重启服务器；
- 手动添加服务器或导入 `mcp.json` 并同步至桌面端。

完整配置、深度日志分析和本地 stdio 进程托管继续由桌面端提供。

## 当前状态

已实现并通过桌面端局域网配对服务接入真实数据：

- 总览关键指标；
- 服务器搜索、状态筛选、详情和远程操作（启动/停止/重启/删除）；
- 告警列表与全部已读（数据来自桌面端实时探测）；
- 高风险操作审批（桌面端暂无审批工作流时为空列表）；
- `mcp.json` 智能识别导入，新增服务器同步至桌面端；
- 桌面端配对连接：设置页输入地址与令牌，或从剪贴板智能识别
  `mcpwindow://pair/v1?...` 二维码内容 / URL+token 文本；
- 未配置配对信息时回退到演示数据源，便于离线验证交互。

## 配对服务协议

桌面端开启“移动端配对”后在局域网提供 HTTP + WebSocket 服务（默认端口 42101，
占用时自动顺延），除 `/health` 外所有接口需要 `Authorization: Bearer <token>`：

```text
GET  /health
GET  /mobile/snapshot
GET  /mobile/summary | /mobile/servers | /mobile/alerts | /mobile/approvals
POST /mobile/servers/{id}/start|stop|restart
POST /mobile/servers            # 新增服务器
DELETE /mobile/servers/{id}
POST /mobile/alerts/read-all
POST /mobile/approvals/{id}/respond  {"approved": true|false}
GET  /mobile/events             # WebSocket，?token= 鉴权，推送快照更新
```

传输层测试：`npm run test:pairing`（桌面端仓库根目录）。

## 技术栈

Flutter + Dart + Riverpod + go_router + Dio + flutter_secure_storage。

## 开发

安装 Flutter Stable 并将 flutter 加入 PATH。在 mobile 目录中运行以下命令。

    flutter doctor
    flutter pub get
    flutter analyze
    flutter test
    flutter run

Android 构建需要 JDK 17 和 Android SDK。用本机工具链设置 JAVA_HOME 和 ANDROID_HOME。

    flutter build apk --debug

macOS 上使用 Xcode 和 CocoaPods 构建 iOS 模拟器版本。

    flutter build ios --debug --simulator
    flutter devices
    flutter run -d <device-id>

桌面端的 scripts/e2e-mobile-pairing.mjs 可用于本地联调。请仅使用合成测试数据，不要提交配对令牌或设备记录。

## 目录

```text
lib/
├── core/       # 主题、中英双语文案
├── data/       # 配对 API 客户端、配对/模拟仓库、mcp.json 与配对链接解析
├── models/     # 服务器、总览、告警、审批模型
├── state/      # Riverpod 状态控制（按配对配置切换数据源）
├── features/   # 总览 / 服务器 / 告警 / 审批 / 添加 / 设置
└── widgets/    # 状态标签、指标卡片、空状态
```
