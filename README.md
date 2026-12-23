# christmas-tree v17.6 🎄

一棵可以旋转、可以点亮的粒子圣诞树，纯前端单文件，零依赖。

- **入口**：`index.html`（CSS / JS 全部内联，双击即可打开）
- **交互**：拖动旋转 · 滚轮缩放 · 轻点任意位置触发火花
- **技术**：原生 Canvas 2D 三维投影，粒子针叶 + 螺旋灯串 + 挂饰 + 树顶星 + 飘雪
- **背景音乐**：`assets/bgm.mp3`，原创八音盒 + 钢琴小品，90 秒、首尾淡入淡出可循环
- **音乐交互**：首次点击 / 拖动页面自动开始；右侧圆钮切换播放；开关状态记在 localStorage；切到后台自动暂停
- **适配**：桌面与移动端自适应，支持 `prefers-reduced-motion`

## 本地预览

直接用浏览器打开 `index.html`，或：

```bash
python3 -m http.server 8000
# 打开 http://localhost:8000
```

## 部署

页面为纯静态文件，推送到 GitHub 后在仓库 **Settings → Pages** 里选择 `main` 分支根目录即可，
访问 `https://<username>.github.io/<repo>/`。

---
Merry Christmas · 愿灯火长明
