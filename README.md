# Aurora Weather Dashboard

一个无需构建工具的单文件实时天气看板，面向桌面端和移动端。页面以天津为默认城市，将天气信息、逐小时温度趋势、多日预报与常用地点集中展示在一个界面中。

[在线体验](https://h-algorithm.github.io/aurora-weather-dashboard/) · [查看源代码](https://github.com/H-algorithm/aurora-weather-dashboard)

![Aurora Weather Dashboard 页面预览](docs/preview.png)

## 功能

- 展示当前天气、体感信息和实时天气摘要
- 绘制逐小时温度变化曲线与多日天气预报
- 支持搜索、添加和切换城市
- 支持收藏地点与快速导航
- 支持摄氏、华氏温度单位切换
- 支持手动刷新天气数据
- 内置个人资料与设置面板
- 单 HTML 文件，可直接部署为静态网站

## 技术实现

- 原生 HTML、CSS 与 JavaScript
- 内嵌 SVG 图标和头像，不依赖图片素材服务
- Open-Meteo Weather API 提供天气数据
- Open-Meteo Geocoding API 提供城市搜索
- Inter / Inter Tight 字体通过 Google Fonts 加载
- GitHub Pages 提供在线演示

## 本地运行

项目不包含构建步骤。可以直接在浏览器中打开 `index.html`，也可以在项目目录启动任意静态文件服务器：

```bash
npx serve .
```

## 数据与网络

页面不需要 API Key。在线显示实时天气时需要访问 Open-Meteo API；无法联网时，页面仍可正常打开，但实时天气数据无法更新。

## 目录结构

```text
aurora-weather-dashboard/
├─ docs/
│  └─ preview.png
├─ index.html
├─ README.md
└─ .gitignore
```

页面设计、样式与交互逻辑为原创内容；天气与地理编码数据由 Open-Meteo 提供，Inter 字体由 Google Fonts 提供。
