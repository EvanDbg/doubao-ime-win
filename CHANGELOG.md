# Changelog

本文记录各发布版本的变化。完整发布包见 [Releases](https://github.com/EvanDbg/doubao-ime-win/releases)。

## [1.2.0] - 2026-11-06

- 新增 `[hotkey] trigger` 配置：`single` 单击 / `double` 双击（默认）/ `hold` 长按说话、松开停止；支持单击 Alt 开始听写（Closes #1）
- 新增 `TriggerDetector` 状态机（`src/business/trigger.rs`），含和弦抑制、自动重复过滤、左右修饰键按 VK 区分；17 个单元测试
- `double_tap_interval` 生效范围限制在 100–1000ms
- CI 增加 `cargo test` 步骤
- 补 MIT LICENSE 文件、CONTRIBUTING 指南、README 英文简介与许可证链接

## [1.1.1] - 2026-02-05

- 语音输入增量更新，减少文本闪烁
- 悬浮按钮改用 PNG 图标，`UpdateLayeredWindow` per-pixel alpha 透明，三个状态图标（idle/recording/processing）
- 清理编译警告
- README 按已实现功能更新

## [1.0.0] - 2026-02-05

- 首个发布版本
