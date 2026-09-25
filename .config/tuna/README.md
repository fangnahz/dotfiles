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
