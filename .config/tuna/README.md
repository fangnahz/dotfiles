# Tuna Combo Mode

配置位置：`~/dotfiles/.config/tuna/config.toml`，通过 `~/.config/tuna` 软链接供 Tuna 使用。

修改后，在 Tuna → General → Configuration 点击 **Reload from Disk**，或运行：

```sh
open 'tuna://config/reload'
```

## 更新动作

- **Raycast**：找到对应命令，在 Actions 中选择 **Copy Deep Link**，替换该绑定的 `destination.url.relative`。直接使用 `raycast://...`，无需套上 `tuna://run` 或重复编码。
- **系统应用**：使用应用的实际路径，例如 `subjectIdentifiers = ["path:/System/Applications/System Settings.app"]`，配合 `actionIdentifier = "tuna.common-actions/open"`。
- **AeroSpace**：修改 `subjectIdentifiers` 中的 `text:/opt/homebrew/bin/aerospace ...` 命令；动作固定为 `tuna.common-actions/run-text-as-shell-command`。这是 Tuna 保存的内部命令，不需要 Raycast deep link，也不需要打开 **Allow shell commands from tuna:// links**。换机器时用 `command -v aerospace` 检查路径。

外部链接示例（按所在层级保留 TOML 表名前缀）：

```toml
[comboMode.bindings.destination]
type = "url"
url = { relative = "raycast://extensions/raycast/emoji-symbols/search-emoji-symbols" }
```

在本机 Tuna 0.101 / macOS 27.0 上，URL 必须使用上面的 `relative` 表结构。在线文档中的 `url = "..."` 会报“Expected a table, but found a string”。不要改回字符串，也不要添加旧的 `schemaVersion = 1`。

## 2026-09-25 修复记录

Tuna 日志确认旧配置迁移丢弃了全部 35 个动作，留下空分组；配置版本标记 1 又阻止了后续迁移。已改为当前的 `destination` / `savedCommand` 结构，并完成本机迁移。按键层级保持原样。

验证：35 个动作全部加载；`, ,` 打开系统设置；`s e` 打开 Raycast Emoji；`w l f` 将窗口从浮动切为平铺，再切回。截图、Zen 书签和 SF Symbols 的命令名称已与本机 Raycast 扩展清单核对。关机、重启、锁屏和睡眠未实际触发。

`s b` 保留原来的 “Brave Bookmarks” 标签和 Raycast Browser Bookmarks 命令；本机 `/Applications/Brave Browser.app` 不存在，因此该应用图标不可用，书签来源取决于 Raycast 的 Browser Bookmarks 设置。

参考：[Tuna 配置](https://tunaformac.com/docs/configuration)、[URL Schemes](https://tunaformac.com/docs/url-schemes)。本机实际解析结果优先于在线示例。

## 2026-11-08 Raycast 2.11.1.0 升级修复

这次失效有三个独立原因：

- System Actions 的 deep link 前缀从 `raycast://extensions/raycast/system/` 变为 `raycast://extensions/raycast/system-actions/`。已修复 `, d`、`, l`、`, r`、`, s`，并重载配置；Tuna 运行时仍加载全部 35 个动作，12 个 URL 均与磁盘配置一致。
- 升级迁移时 SF Symbols Search 和 Zen Browser 下载发生 TLS 连接中断。旧文件残留不代表新版已安装；本次已通过 Raycast Store 重新安装这两个扩展。
- Raycast 新版对外部 deep link 显示运行确认。已为 Emoji、SF Symbols、Zen 书签、浏览器书签、窗口切换和两种截图共 7 个日常命令逐项选择 **Always Run Command**；这些许可保存在本机 Raycast，不在本仓库中，也没有开启全局放行。

验证范围：

- 从 Tuna 实际按 `s e` 和 `s s`，分别打开 Emoji 和 SF Symbols；再次按 `s e` 不再出现确认框。
- Zen 书签、浏览器书签、窗口切换链接实际打开并加载列表。
- 两种截图命令实际启动系统截图进程，测试未选择截图区域；截图文件保存和剪贴板写入未作端到端验证。
- 22 个 AeroSpace 动作的可执行文件、涉及的 7 类子命令及运行中的服务已检查；没有逐项移动或重排用户窗口。
- 锁屏新链接已实际解析到 **Request to run Lock Screen**，随后取消。关机、锁屏、重启、睡眠均未实际执行；四项命令标题及新链接生成规则已与本机 Raycast 程序核对。这些系统操作首次从 Tuna 触发时仍可能要求确认。
- 彩蛋 `raycast://confetti` 的兼容路由仍存在于本机 Raycast，未实际触发。

以后更新时，优先检查 Raycast 日志中的 `Command not found` 与 `Failed to install node extension`，再核对命令的 **Copy Deeplink**。配置重载方式见 [Tuna URL Schemes](https://tunaformac.com/docs/url-schemes)。
