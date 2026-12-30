<h1 align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/logo-dark.svg">
    <img src="assets/logo-light.svg" height="40" align="center" alt="">
  </picture>
  vibecoding-portfolio
</h1>

<p align="center">和 AI 结对写出来的可交互小作品 · Things I vibe-coded with AI</p>

<p align="center">
  <a href="https://eljcf.github.io/vibecoding-portfolio/"><b>在线浏览作品集 →</b></a>
</p>

## 本地运行

```bash
git clone https://github.com/eljcf/vibecoding-portfolio.git
cd vibecoding-portfolio
python3 -m http.server 8000   # 然后打开 http://localhost:8000
```

每个作品都是单文件、零依赖，也可以直接双击 `works/<作品>/index.html` 用浏览器打开（需要支持 WebGL2 的现代浏览器）。

## 作品

<table>
  <tr>
    <td width="50%">
      <a href="https://eljcf.github.io/vibecoding-portfolio/works/raz-liquid-silver/">
        <img src="works/raz-liquid-silver/preview.gif" alt="Raz · Liquid Silver">
      </a>
    </td>
    <td>
      <b>Raz · Liquid Silver</b><br>
      镜面液态银逐笔书写 → 停留一秒 → 玻璃碎裂 → 像拼图一样从下往上叠回 → 持续流光。<br><br>
      WebGL2 · GLSL · 零依赖 · 单击画面可重播<br><br>
      <a href="https://eljcf.github.io/vibecoding-portfolio/works/raz-liquid-silver/">实时版本</a> ·
      <a href="works/raz-liquid-silver/index.html">源码</a>
    </td>
  </tr>
  <tr>
    <td width="50%">
      <a href="https://eljcf.github.io/vibecoding-portfolio/works/premotio-editorial/">
        <img src="works/premotio-editorial/preview.gif" alt="Premotio · Editorial Motion">
      </a>
    </td>
    <td>
      <b>Premotio · Editorial Motion</b><br>
      滚动驱动的 3D 杂志动效编排：悬浮封面 → 360° 书页圆筒 → 斜向杂志墙 → 7 种柱面/环形/滚筒/视差预设 → 巨幕字幕收尾。<br><br>
      WebGL2 · Instancing · GLSL · 零依赖 · 支持滚动 / 点击预设 / 按键 1–7<br><br>
      <a href="https://eljcf.github.io/vibecoding-portfolio/works/premotio-editorial/">实时版本</a> ·
      <a href="works/premotio-editorial/index.html">源码</a>
    </td>
  </tr>
</table>

## 目录结构

```
.
├── index.html                  # 作品集画廊（GitHub Pages 首页）
├── assets/                     # 图标
└── works/
    ├── raz-liquid-silver/
    │   ├── index.html          # 作品本体（单文件）
    │   ├── preview.mp4 / .gif  # 预览动图
    │   └── poster.jpg          # 封面
    └── premotio-editorial/
        ├── index.html          # 作品本体（单文件）
        ├── preview.mp4 / .gif  # 预览动图
        └── poster.jpg          # 封面
```
