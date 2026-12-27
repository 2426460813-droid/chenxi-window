# 陈曦的窗 · Chenxi's Window

> 打开网页就能玩、有光影也有声音的微缩互动小剧场。  
> **不立日更 KPI**——真有让人眼睛一亮的念头，才推下一期。

*Zero-dependency, single-file interactive micro-theaters built with layered Canvas 2D and procedural Web Audio. Open directly in a browser or deploy straight to GitHub Pages.*

---

## 目录 · Issues

| 期号 | 作品 | 状态 | 说明 |
| --- | --- | --- | --- |
| **No.01** | **《火把与灰雾》 Torch & Mist** | 已上线（2026-12-28） | 16×11 石砖地牢：灰雾收缩光圈、亚麻长袍预览与穿戴、火盆上方裂地陷阱、空死胡同，以及雾深处那本《羊皮图鉴》与矿工 Gavin 的蓝白鬼火。 |

---

## 直接打开 & 怎么玩

- **在线直接玩 / Live Play**：[https://2426460813-droid.github.io/chenxi-window/](https://2426460813-droid.github.io/chenxi-window/)
- **RSS 订阅地址**：[https://2426460813-droid.github.io/chenxi-window/feed.xml](https://2426460813-droid.github.io/chenxi-window/feed.xml)
- **离线打开**：双击仓库里的 [`index.html`](./index.html) 即可运行（无需安装依赖、无需本地服务器、不依赖外网字体或 CDN）。

| 操作 | 作用 |
| --- | --- |
| **点击 / 轻触任意可走地砖** | 自动寻路（BFS）走过去；发现陷阱后会自动绕开它 |
| **`W` `A` `S` `D` / 方向键** | 一步一步走 |
| **`Space` / 「举高火把」按钮** | 举高火把细看周围，可在踩中前照出火盆上方的裂地陷阱并画上红圈 |
| **`J` / 「折痕册」按钮** | 查看已收集的 7 条「我原本以为 → 结果」折痕记录 |
| **`H` / 「纯净画面」按钮** | 收起所有界面按钮，适合录竖屏或横屏演示视频（角落留有微弱恢复键） |
| **喇叭按钮** | 开启 / 静音纯代码合成的洞窟环境音与音效 |
| **红药角标** | 拿到基础生命药水后，点它就能喝（+200 HP） |

---

## 为什么做得这么克制

- **单文件零依赖**：所有画面、动画、寻路、音效与羊皮纸图鉴都在一个 `index.html` 里，离线双击也能跑。
- **0 高斯模糊 / 0 毛玻璃**：全站不使用 `backdrop-filter`，也不对动画元素使用 CSS `filter: blur()`；静态地砖与柔边雾团都在离屏画布预先绘制好，主循环只做轻量的分层贴图与光影遮罩叠加，桌面和手机上都保持顺滑。
- **纯代码合成音效**：通过 Web Audio API 实时生成低频洞窟空气声、火把噼啪声、脚步声、符文共鸣、宝箱微光、裂砖闷响与鬼火泛音；走进灰雾时声音会自然沉闷下去。首次点击页面后启用。

---

## 怎么订阅更新

1. **RSS 订阅**：复制 [`https://2426460813-droid.github.io/chenxi-window/feed.xml`](https://2426460813-droid.github.io/chenxi-window/feed.xml) 到任意 RSS 阅读器。
2. **GitHub 订阅**：点击仓库右上角 **Watch → Custom → Releases**，每推新一期时就会收到通知。

---

## 部署到 GitHub Pages

仓库已内置 [`.github/workflows/pages.yml`](./.github/workflows/pages.yml) 和 `.nojekyll`。推送到 `main` 分支后，在仓库的 **Settings → Pages → Build and deployment → Source** 选择 **GitHub Actions** 即可自动发布。

如果是第一次建仓库，可以看这份用大白话写的一步步指引：[`docs/GITHUB-PUBLISH-GUIDE.md`](./docs/GITHUB-PUBLISH-GUIDE.md)。

---

## 开源协议

[MIT License](./LICENSE) © 2026 Chenxi
