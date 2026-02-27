## Why

当前的应用程序主题硬编码为暗色模式（例如，`#242424` 背景）。为了提高可访问性并在不同环境下提供更好的用户体验，应用程序需要一个能够遵循系统偏好或用户选择的亮色模式。

## What Changes

- **主题基础设施**：引入核心颜色的 CSS 变量（背景、文本、组件背景等），以替换硬编码的值。
- **亮色主题**：使用这些变量定义默认的亮色主题。
- **系统偏好支持**：更新全局样式，以便根据 `prefers-color-scheme` 媒体查询自动切换主题。
- **暗色主题优化**：将现有的暗色主题颜色标准化为变量。

## Capabilities

### New Capabilities
- `theme-system`：颜色令牌的定义，以及通过 CSS 变量和媒体查询切换主题的机制。

### Modified Capabilities
<!-- 无 -->

## Impact

- `src/index.css`：将硬编码的颜色替换为变量；添加 `@media (prefers-color-scheme: light)` 区块。
- `src/App.css`：更新 `.read-the-docs` 及任何其他依赖颜色的样式。
- 用户体验：为偏好亮色模式的用户提高可见性和可读性。
