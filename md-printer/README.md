# Markdown 预览 & 打印

一个轻量级的在线 Markdown 预览和打印工具，无需后端，纯前端实现。

## 功能

- **拖放上传** — 将 `.md` 文件拖到页面或点击选择
- **实时预览** — 完整的 GFM 支持（表格、任务列表、代码块等）
- **一键打印** — 点击按钮或 `Cmd/Ctrl + P` 快捷键
- **明暗模式** — 支持手动切换和系统偏好自动检测，选择会持久化
- **打印优化** — A4 排版，自动隐藏界面元素，代码块和链接适配纸质阅读

## 使用

直接在浏览器中打开 `index.html` 即可使用，无需安装任何依赖。

也可以部署到任意静态托管服务（GitHub Pages、Vercel、Netlify 等）。

## 技术栈

- 原生 HTML / CSS / JavaScript
- [marked.js](https://github.com/markedjs/marked) — Markdown 解析

## 截图

| 浅色模式 | 深色模式 |
|---------|---------|
| 上传界面，支持拖放 | 完整暗色适配 |

## License

MIT
