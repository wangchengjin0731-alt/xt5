# Gesture Universe｜手势宇宙

一个以“用手势探索数字宇宙”为概念的交互式单页网站。项目基于原生 HTML、CSS、JavaScript 构建，并接入了 MediaPipe Hands 实现浏览器端的实时手部追踪。适合作为前端交互练习，并部署到 GitHub Pages 或 Cloudflare Pages。

## 📁 项目文件结构

请确保你本地的文件夹结构如下。如果结构不对，网页会变成白底黑字（丢失样式）。

```text
gesture-universe/
├── index.html          # 网页主文件
├── README.md           # 说明文档（就是本文件）
├── css/
│   └── style.css       # 所有的样式代码（必须放在 css 文件夹内）
└── js/
    └── main.js         # Canvas 动画与手势识别逻辑