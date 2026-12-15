# MochiTree · 奶龙圣诞树

挂着 64 只麻薯青蛙的 3D 空间装置页 — single-file three.js installation。

在线浏览：**https://gsondev2.github.io/mochi-tree/** 

![预览](docs/preview.png)

## 这是什么

- 64 只软体麻薯青蛙挂在螺旋树架上，实时软体形变由 three.js 计算
- 拖拽旋转、滚轮缩放、点击青蛙互动
- 左上：数量 / 配色切换；右下：音频与摄像头手势开关
- 纯静态、无后端、无构建步骤，所有依赖都在 `vendor/`

## 文件说明

| 路径 | 说明 |
| --- | --- |
| `index.html` | 主页面（单文件装置，图片全部内嵌为 data URI） |
| `vendor/three.min.js` | three.js r128 |
| `vendor/confetti.browser.min.js` | canvas-confetti 1.9.3 |
| `vendor/mediapipe/` | MediaPipe Hands 0.4（可选摄像头手势，缺库时自动跳过） |
| `docs/` | 封面与预览图 |
| `assets/` | 本次新增：`laugh_01..14.png`（大笑动图序列帧）、`laugh.mp3`（笑声） |
| `.nojekyll` | 关闭 Jekyll 处理，直接按静态文件发布 |

全部外部 CDN 依赖已本地化到 `vendor/`，断网也能渲染，因此可以直接托管在任何静态服务器上。

## 本地预览

```bash
python -m http.server 8123
# 打开 http://127.0.0.1:8123/
```

或直接双击 `index.html`（手势功能需要摄像头权限，`file://` 下受限，建议用上面的方式）。

## 捧腹大笑（动图 + 笑声）

底部的「静谧微醺」已改名为**「捧腹大笑」**。点击它时：

- 所有青蛙的正脸会贴上从视频里截取的**大笑动图**（`assets/laugh_01..14.png`，约 12fps 循环）；
- 同时播放视频里的**笑声**（`assets/laugh.mp3`）；
- **持续 10 秒后自动还原**成原来的表情与原来的音效。

> 时长、帧率、还原延迟等参数在 `index.html` 中定义：`LAUGH_FRAME_COUNT`、`LAUGH_FPS`、`LAUGH_DURATION_MS`。

## 授权

基于 [xjsbx8/mochi-tree](https://github.com/xjsbx8/mochi-tree) 修改（MIT License，见 `LICENSE`）。
