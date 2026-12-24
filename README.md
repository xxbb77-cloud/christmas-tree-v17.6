# christmas-tree v17.6 🎄

一棵可以旋转、可以点亮的粒子圣诞树，纯前端单文件，零依赖。

- **入口**：`index.html`（CSS / JS 全部内联，双击即可打开）
- **交互**：拖动旋转 · 滚轮缩放 · 轻点任意位置触发火花
- **技术**：原生 Canvas 2D 三维投影，粒子针叶（约 7000 颗，翡翠 / 金粉 / 冰蓝三色）+ 螺旋灯串 + 挂饰 + 树顶星 + 飘雪
- **开场序列（约 10 秒，一次播完即转静谧夜景）**：
  ① 深色星空 + 冰晶碎片飘落 → ② 绿色光点从四周汇聚成粒子树 → ③ 树顶金星亮起、七道光束展开 →
  ④ 彩灯与彩球逐颗点亮 → ⑤ 烟花在两侧次第绽放 → ⑥ 各色礼盒飞入并在树前后环绕 →
  ⑦ 满树光影持续闪烁 → ⑧ 祝福文案浮现「祝在金华的小青娃 · 平安夜快乐」
- **特效层**：树顶星芒光束、针叶辉光、随机星芒闪烁、金色余烬上浮、散景光斑、地面光池、暗角
- **调试**：地址栏加 `#t=8000` 可跳到第 8 秒，加 `#end` 直接看成片
- **性能**：辉光全部走预渲染精灵，颜色字符串按色阶缓存；帧率偏低时自动降档一次
- **背景音乐**：`assets/bgm.mp3` —《So Big a World（English ver.）》，英文女声单曲，2 分 30 秒，
  钢琴 / 八音盒 / 铃铛 + 弦乐，主题「世界这么大，还是遇见了你」；`assets/bgm-box-instrumental.mp3` 为同主题纯器乐版（90 秒）
- **音乐交互**：打开即自动播放（浏览器若拦截有声音的自动播放，会先无声音起播并提示「轻点屏幕」，任意一次点击 / 拖动 / 滚轮 / 按键即刻出声）；页面上不再有播放按钮；切到后台自动暂停，回来继续
- **适配**：桌面与移动端自适应，支持 `prefers-reduced-motion`

## 星系版 `galaxy.html`

参照抖音「依然」那条「又是一年圣诞季 冷空气和幸福向我吹来」的粒子圣诞树做的第二版，
`index.html`（暖金雪夜版）保留不动，两个页面共用同一份背景音乐。

- 深空底 + 紫蓝星云 + 星野，底部是一整片**旋转星系盘**（多环星尘，暖金到外缘的蓝）
- 盘心升起**金色粒子锥形树**，随高度逐渐收窄，粒子从盘面螺旋上升成形
- 树身缠绕**橙 / 青两条吸积臂**，贴住锥面盘旋，到树顶前淡出
- 树顶四点金星 + 长耀斑、盘心横向镜头光、竖直光柱
- 烟花在两侧次第炸开；金色「Merry Christmas」+「圣诞节快乐 · 祝在金华的小青娃平安夜快乐」浮现
- 交互同上：拖动旋转 / 上下拖动改俯仰 / 滚轮缩放 / 轻点炸火花
- 调试：`galaxy.html#t=4000` 跳到第 4 秒，`#end` 直接看成片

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

## 《So Big a World》歌词（原创）

```
[Verse 1]
The city's sleeping under snow
A thousand windows, soft and low
I used to walk these streets alone
Counting lights that weren't my own
Then one winter, there you were
Quiet as a falling star

[Chorus]
What a big world, still I found you
Out of everyone, somehow you
Every road was leading here
To this quiet, to this year
What a big world, still we met
Nothing I would ever forget
Hold my hand, the snow keeps falling down

[Verse 2]
We don't need a reason why
Just a window and a sky
Let the bells ring out of tune
Let December come too soon
All the miles I never knew
Were only walking me to you

[Bridge]
If the morning takes the snow
I will still be here to know
Every light was leading home

[Outro]
What a big world, still we met
```

> 歌词与旋律为原创，取向呼应《世界这么大还是遇见你》的意境，非原曲翻译或翻唱，可自由用于本页。
