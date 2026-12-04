# christmas-tree-v17.6

Grand Luxury Tree v17.6.5 —— 单文件 Three.js + MediaPipe 手势控制圣诞树网页版。

## 说明

- 原项目：https://github.com/Hwescon/christmas-tree-v17.6
- 本仓库把原版依赖的 CDN（jsdelivr 的 three.js、MediaPipe 与 Google 模型文件）全部本地化到 `vendor/`，国内网络下不会白屏。
- 纯静态页面，无需构建，GitHub Pages 直接托管。

## 本地预览

```
python -m http.server 8765
```

浏览器打开 http://127.0.0.1:8765/index.html

## 功能

- 粒子圣诞树（聚合/散开）、彩灯、飘雪、光晕后处理
- 上传照片挂到树上、抓图、背景音乐、祝福语与字体设置
- 摄像头手势控制（需授权摄像头，首次加载会拉取本地 hand_landmarker 模型）

## Credits

Original work by Hwescon. MIT-free usage; 仅作个人展示用途。