## 1. 准备与令牌化

- [x] 1.1 整理 `src/index.css` 和 `src/App.css` 中所有硬编码的颜色值。
- [x] 1.2 建立一组 CSS 变量名（例如 `--bg-color`、`--text-color`、`--link-color`、`--button-bg-color`）来替换这些值。

## 2. 全局样式重构

- [x] 2.1 在 `src/index.css` 的 `:root` 范围内插入具有当前（暗色）值的颜色令牌。
- [x] 2.2 更新 `src/index.css` 规则（body、h1、button 等）以使用新定义的变量。
- [x] 2.3 更新 `src/App.css`，为 `.read-the-docs` 等类使用颜色变量。

## 3. 亮色主题实现

- [x] 3.1 在 `src/index.css` 中实现 `@media (prefers-color-scheme: light)` 媒体查询。
- [x] 3.2 在媒体查询中定义亮色主题调色板覆盖（例如 `--bg-color: #ffffff`、`--text-color: #213547`）。
- [x] 3.3 调整次要颜色（悬停效果、边框），以在亮色模式下获得最佳可见性。

## 4. 测试与验证

- [x] 4.1 验证在切换系统偏好或使用浏览器开发工具时，主题是否能正确切换。
- [x] 4.2 确保新亮色主题颜色符合可访问性标准（WCAG 对比度）。
- [x] 4.3 检查是否有遗漏的硬编码颜色或在两种主题下出现的视觉回归。
