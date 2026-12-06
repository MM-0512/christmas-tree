# 冬夜来信 · 圣诞树

一棵可以转动、点灯、挂心愿的圣诞树，还有一树四万三千颗的粒子星尘。纯静态页面，无依赖、不联网，直接由 GitHub Pages 托管。

- 主页：`index.html` —— 冬日信笺版圣诞树（许愿、点灯、旋转、看近一点）
- `stardust.html` —— 粒子版「一树星尘」（星星起笔画出树、湖面倒影、摇铃、散开星尘）
- `preview.jpg` —— 分享预览图
- `.nojekyll` —— 让 GitHub Pages 原样发布静态文件

本地预览：直接用浏览器打开 `index.html`，或在任意目录运行静态服务器：

```bash
npx serve .
```

## 部署

页面全部为静态文件，推到 GitHub 后在仓库 Settings → Pages 里选择 `main` 分支根目录即可。
