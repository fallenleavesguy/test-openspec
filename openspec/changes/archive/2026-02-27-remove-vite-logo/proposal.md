## Why

用户希望简化界面，删除多余的品牌标识。目前页面上同时展示了 Vite 和 React 的 logo，删除 Vite logo 可以使界面更专注于内容或核心框架。

## What Changes

- **移除 Vite Logo**: 从 `App.tsx` 中移除 Vite logo 的图片及其对应的链接。
- **清理引用**: 移除对 `vite.svg` 的导入。
- **更新文本**: 更新 "Vite + React" 标题为 "React App" 或类似的简洁内容（可选，视设计而定，暂定为 "React App"）。
- **更新描述**: 更新底部的提示文本，不再提及 Vite logo。

## Capabilities

### New Capabilities
<!-- 无 -->

### Modified Capabilities
- `ui-layout`: 更新主页面的布局和元素，移除不再需要的组件。

## Impact

- `src/App.tsx`: 主要修改点，移除 DOM 元素和导入。
- `src/App.css`: 可能需要微调布局样式（如果原有样式依赖于两个 logo 的并排展示）。
