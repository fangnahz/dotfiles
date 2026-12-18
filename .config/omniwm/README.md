# OmniWM 配置

通过 `brew install --cask omniwm` 安装。使用原生工作区栏，[样式设置](shell/shell.luau) 把它放在 macOS 菜单栏下方。没有自定义组件。保留 macOS 的独立空间，关闭台前调度。Caps Lock 交给 Tuna。

[快捷键和桌面](settings.luau) 基于 0.9.5 默认配置。Option + H/J/K/L 向左、下、上、右切换焦点，加 Shift 移动窗口。Option + / 切换布局，Option + T 切换当前列标签。桌面 1–9 外加 A B C D E G I M N P Q S U V W X Y Z，B 用于浏览器。Option + B 跳转到 B，Option + Shift + B 只发送窗口。Option + Shift + 0（数字零）均分窗口并恢复自动尺寸。桌面使用独立的固定数字 ID，不依赖可见顺序。隐藏空桌面，避免向导重置已保存的快捷键。

## 菜单栏与工作区栏

系统菜单栏常驻显示当前桌面和布局图标。三竖栏代表 Niri，四宫格代表 Dwindle。长按任一侧 Option 300 毫秒临时显示工作区栏，松开收起，鼠标碰边不触发。

## 系统设置

打开「显示器具有单独的空间」，关闭台前调度。关闭 macOS 自带的拖到边缘平铺、拖到菜单栏填充、按 Option 拖动平铺，避免与 OmniWM 拖动操作冲突。
