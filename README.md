# Grand Noël · 交互式 3D 圣诞树

> 黑色私人画廊里的一棵香槟金圣诞树，树上挂着镀金的照片。

一个**单文件** HTML 页面（`index.html`），只依赖 CDN 上的 Three.js，无需构建、无需后端，放到任何静态托管（GitHub Pages / Vercel / 对象存储）即可访问。

## 特性

- **程序化圣诞树**：7 层叠锥暗色衬底 + 11000 颗自发光金尘 + 560 颗金属金球 + 380 颗宝石，逐实例着色（金 / 酒红 / 松绿）
- **真金属质感**：`RoomEnvironment` 环境贴图驱动 PBR 反射，香槟金随视角流动
- **辉光后处理**：`UnrealBloomPass` 让金点、烛光与树顶星自然发光
- **镀金相框**：照片以金框挂在树上，挂链随树身下垂，点击任意相框放大聚焦
- **照片管理**：支持上传本地照片、单张移除，照片数量限制在 **5–8 张**
- **配乐**：上传本地音频作为循环背景音乐，带频谱示意
- **全屏**：进入影院式只留树的视角
- **交互**：拖拽旋转 / 滚轮缩放 / 双击回正，"散开"让所有相框飞散，"聚合"再收回

## 目录结构

```
index.html          页面本体（HTML + CSS + JS 全内联）
assets/photo-0X.jpg  6 张竖版圣诞氛围照片（800×1000）
.nojekyll            关闭 Jekyll，确保静态资源原样发布
```

## 部署

### GitHub Pages

1. 新建仓库，把 `index.html`、`assets/`、`.nojekyll` 推到 `main` 分支
2. 仓库 → Settings → Pages → Source 选 `Deploy from a branch`，分支 `main` / 目录 `/ (root)`
3. 约 1 分钟后访问 `https://<用户名>.github.io/<仓库名>/`

### 本地预览

```bash
python -m http.server 8765
# 打开 http://localhost:8765/
```

> 需要 WebGL2 环境。若在极旧的机器上打不开，请使用 Chrome / Edge / Safari 最新版。

## 换成你自己的照片

页面里替换 `assets/photo-0X.jpg`（建议竖版 4:5，800×1000 左右，单张 < 200 KB）即可；
也可以在页面上点「添加影像」直接上传，本次会话内生效。

## 说明

- 默认 6 张照片，可在 5–8 张之间增减，布局会按黄金角自动重排
- 字体走 CDN（Cinzel / Noto Serif SC），首次加载需要联网
- 所有依赖带 SRI 校验，杜绝 CDN 被替换

---

Made with Three.js r147 · 圣诞快乐