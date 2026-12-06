# 冬夜来信 · 圣诞树

一棵用四万三千颗粒子画出来的圣诞树，外加一版可以许愿的冬日信笺。纯静态页面，无依赖、不联网，由 GitHub Pages 托管。

**线上**：<https://mm-0512.github.io/christmas-tree/>

- `index.html` —— 首页「一树星尘」：星星从湖面起笔绕七圈半画出树，湖面倒影、摇铃、散开星尘、三种色调
- `letter.html` —— 冬日信笺版：金色树灯、转树身、熄灭/点亮树灯、看近一点、把心愿挂上枝头
- `stardust.html` —— 老链接的兜底跳转，直接回首页
- `preview.jpg` / `preview-letter.jpg` —— 两版页面的分享预览图（1200×630）
- `404.html` —— 兜底页
- `.nojekyll` —— 让 GitHub Pages 原样发布静态文件

本地预览：直接用浏览器打开 `index.html`，或在本目录运行静态服务器：

```bash
npx serve .
```

## 部署

推 `main` 分支即可，Pages 源为 `main` 分支根目录，构建自动触发。
