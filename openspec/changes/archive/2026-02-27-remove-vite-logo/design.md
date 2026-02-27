## Context

当前应用是基于 Vite + React 模板生成的。`src/App.tsx` 中同时展示了 Vite 和 React 的 logo。

## Goals / Non-Goals

**Goals:**
- 移除 `src/App.tsx` 中的 Vite logo。
- 确保 React logo 居中或合理布局。
- 清理无用的导入。

**Non-Goals:**
- 移除 React logo。
- 重构整个 App 组件结构。

## Decisions

- **组件清理**: 直接从 `src/App.tsx` 的 JSX 中删除对应的 `<a>` 标签。
- **导入清理**: 删除 `import viteLogo from '/vite.svg'`。
- **样式保持**: 保持现有的 CSS 变量和布局方式，React logo 本身已经有其位置控制。

## Risks / Trade-offs

- **布局偏移**: 移除一个元素后，另一个元素（React logo）可能会因为缺少并排元素而在视觉上显得孤单。减缓措施：检查 `App.css` 确保布局依然美观。
