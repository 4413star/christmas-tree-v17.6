# christmas-tree v17.6 🎄

一棵会自己「长出来」的粒子圣诞树。单文件 HTML，无外部依赖，双击即可在浏览器打开，也可以直接部署到 GitHub Pages。

线上预览：https://4413star.github.io/christmas-tree-v17.6/

## 效果

- 深黑星夜背景，左侧代码逐行打字浮现
- 密密麻麻的星尘从屏幕下方升起，逐层汇聚成一棵立体发光圣诞树，顶部星星最后点亮
- 树体缓慢自转，持续飘雪，暖金 × 粉白 × 冰蓝三色星尘
- 鼠标拖动旋转视角，滚轮缩放，点击任意位置绽放烟花
- 右上角可开关背景音乐（WebAudio 实时合成，不需要音频文件）
- 按 `H` 键一键隐藏所有界面元素，方便录屏
- 适配手机竖屏与电脑全屏

## 怎么用

1. 下载 `index.html`
2. 双击用浏览器打开（Chrome / Edge / Safari 都行）
3. 想分享，就把这个仓库推到 GitHub，Settings → Pages → 选 `main` 分支根目录即可

## 改成自己的

打开 `index.html`，找到脚本顶部的 `CONFIG`，只改这几行：

```js
const CONFIG = {
  title: "Merry Christmas",        // 主标题
  sub: "圣诞快乐",                  // 副标题
  wish: "祝你平安喜乐 · 得偿所愿",   // 祝福语，可以写名字
  particleCount: 2000,             // 粒子数量，越大越密也越吃性能
  spiralTurns: 15,                 // 螺旋圈数
  rotateSpeed: 0.26,               // 自转速度
  snowCount: 240,                  // 雪花数量
  gatherMs: 2800                   // 星尘聚成树的时间（毫秒）
};
```

想换配色，改 `SPRITES` 里那几个 RGB 值（金 / 粉 / 冰蓝 / 白），全站颜色会跟着变。

## 技术说明

- 纯 Canvas 2D，没有 WebGL、没有第三方库、没有构建步骤
- 树体粒子按螺旋 + 抖动分布生成，旋转时做透视投影，近处更亮、远处更暗
- 发光效果用预渲染的径向渐变贴图 + `globalCompositeOperation = "lighter"` 叠加，保证几千个粒子也能跑到 60fps

—— 祝你圣诞快乐，平安喜乐。
