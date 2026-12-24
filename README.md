# 栩白，圣诞快乐 · Aurora Noël

3D 极光圣诞树网页，包含极光背景、飘雪、粒子特效、音乐律动与摄像头手势交互。

- 线上地址：<https://wuhenhn.github.io/aurora-noel/>
- 采用多文件静态部署：首屏只加载 `index.html`、CSS 与主 JS；音乐、字体、3D 场景分包按需加载。
- MediaPipe 手势模型位于 `mediapipe/hands/`，仅在开启手势控制时下载。
- 摄像头手势需要 HTTPS 或 localhost；GitHub Pages 已满足。
- 本地预览可在本目录运行任意静态服务器，例如 `python3 -m http.server`，再访问 `/aurora-noel/`（子路径部署时需与 `base` 一致）。

> 本项目基于开源项目 [wdaaaa/aurora-noel](https://github.com/wdaaaa/aurora-noel) 改造，原项目许可禁止商用，仅供个人学习与非商业使用。
