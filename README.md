# MochiTree · 奶龙圣诞树

挂着 64 只麻薯青蛙的 3D 空间装置页 — single-file three.js installation。

在线浏览：**https://<你的用户名>.github.io/<你的仓库名>/**  ← 部署后把这里改成你自己的地址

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

## 换成我的账号信息

1. 打开 `index.html`，在 `<script>` 顶部找到 `OWNER_CONFIG`，填入你的信息：
   ```js
   const OWNER_CONFIG = {
     displayName: '你的名字',
     github: '你的GitHub用户名',
     site: 'https://github.com/你的用户名/mochi-tree',
     showWatermark: true
   };
   ```
   右下角会出现你的署名水印（不想显示就把 `showWatermark` 设为 `false`）。
2. 把本 README 顶部「在线浏览」的地址改成你自己的 GitHub Pages 地址。
3. 部署到自己的 GitHub：新建仓库 → 上传本目录 → 在 Settings → Pages 选择分支根目录发布，即可得到 `https://<你的用户名>.github.io/<仓库名>/`。

## 捧腹大笑（动图 + 笑声）

底部的「静谧微醺」已改名为**「捧腹大笑」**。点击它时：

- 所有青蛙的正脸会贴上从视频里截取的**大笑动图**（`assets/laugh_01..14.png`，约 12fps 循环）；
- 同时播放视频里的**笑声**（`assets/laugh.mp3`）；
- **持续 10 秒后自动还原**成原来的表情与原来的音效。

想换素材很简单（保持同名覆盖即可，无需改代码）：
- 动图：用 `assets/laugh_01.png … laugh_14.png`（450×460、正方形脸特写最佳）替换。
  重新从任意视频截取示例：
  ```bash
  ffmpeg -ss 94.2 -t 1.2 -i 输入视频.mp4 -vf "crop=640:640:40:380,scale=450:460,fps=12" assets/laugh_%02d.png
  ```
- 笑声：用任意 `laugh.mp3`（≤10 秒最合适）替换。

> 时长、帧率、还原延迟等参数在 `index.html` 中定义：`LAUGH_FRAME_COUNT`、`LAUGH_FPS`、`LAUGH_DURATION_MS`。

## 授权

基于 [xjsbx8/mochi-tree](https://github.com/xjsbx8/mochi-tree) 修改（MIT License，见 `LICENSE`）。
