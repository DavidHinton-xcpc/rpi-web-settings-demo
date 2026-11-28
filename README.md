# rpi-web 设置界面 · 重设计 Demo

现状复刻 + 三套整改方案，一比一还原 rpi-web design token（明暗主题可切换）。

## 页面

| 页面 | 说明 |
|---|---|
| [index.html](https://davidhinton-xcpc.github.io/rpi-web-settings-demo/) | 总览 + 代码证据 + 删除测试表 |
| [current.html](https://davidhinton-xcpc.github.io/rpi-web-settings-demo/current.html) | 现状 1:1 复刻（标注 6 处问题点） |
| [demo-a.html](https://davidhinton-xcpc.github.io/rpi-web-settings-demo/demo-a.html) | 方案 A · 行式紧凑（推荐，最小改动） |
| [demo-b.html](https://davidhinton-xcpc.github.io/rpi-web-settings-demo/demo-b.html) | 方案 B · iOS 风格分组列表 |
| [demo-c.html](https://davidhinton-xcpc.github.io/rpi-web-settings-demo/demo-c.html) | 方案 C · 极简合并（整页 4 行） |

## 调查结论（源码证据，rpi-extension @ 2026-11-28）

- **工具名称（原生/映射）**：`App.tsx:6332` 定义，唯一消费方 `ToolDisclosure.tsx:111`，纯展示偏好，e2e 零引用 → **删**
- **刷新会话**：仅重拉会话列表（`App.tsx:2792`），列表已有 5s 轮询（`App.tsx:3035`）；且前端编译期内嵌进扩展 `.so`（`assets.rs:5`），刷新页面**不能**让新扩展生效 → **删**（4 处 e2e 同步改）
- **自动更新区**：标题与复选框错位（`App.tsx:6353`）、宿主/扩展两卡重复、代理 3 按钮平铺 → **重排**
