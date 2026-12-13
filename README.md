# Antigravity 纽约双城玻璃皮肤 (New York Glass Skin)

Antigravity macOS 客户端的半透明磨砂玻璃皮肤与实时热加载注入器，基于纽约夜景背景图（`Antigravity.jpg`）与深蓝通透玻璃质感面板设计。

## 包含文件

- `glass.css`：玻璃面板、磨砂模糊、设置页与对话区高对比度文字配色（兼容浅色/深色模式切换，修复设置页与思考/状态栏文字可读性）
- `panels.mjs`：DOM 区域识别与样式热注入脚本
- `live.mjs`：CDP 实时监听与热重载守护进程（修改 `glass.css` 或 `panels.mjs` 后自动刷新）
- `localized.cjs`：macOS Antigravity 启动与中文词典注入模块
- `Antigravity.jpg`：纽约夜景背景壁纸
- `launch.sh` / `启动Antigravity.command`：一键启动脚本

## 使用方式

1. 完全退出当前正在运行的 Antigravity 客户端。
2. 双击或运行 `./启动Antigravity.command` 启动带皮肤的版本。
3. 如需恢复原生外观，正常退出后从原应用图标启动即可。
