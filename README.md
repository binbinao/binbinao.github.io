# binbinao.github.io

binbinao 的个人 GitHub Pages 站点集。根页面汇总调研、客户尽调、新闻、教程等站点，本仓库内还直接托管 Hermes 教程和腾讯会议工作台演示页。

## 项目定位

本仓库是个人静态站点入口和若干独立页面的集合。根页面通过卡片链接到多个 GitHub Pages 站点，其中部分链接指向其他仓库；本仓库自身包含 Hermes Agent 安装指南、Hermes Desktop 入门教程和腾讯会议工作台公开演示。

这些页面都是静态 HTML，没有构建步骤。腾讯会议工作台页面明确说明公网版本使用演示数据，不包含真实会议数据。

## 目录结构

- `index.html`：站点集首页，列出调研、尽调、新闻、知识库、简历、播客和教程等入口。
- `hermes-install-guide/`：Hermes Agent Desktop 与 CLI 两条安装路线的教程页。
- `hermes-desktop-tutorial/`：Hermes Desktop 入门教程，共 11 节，覆盖界面、对话、核心功能、设置和排错。
- `tmeeting-workbench/`：腾讯会议工作台介绍页和内置演示数据的在线演示页。

## 用法

在线访问站点集：<https://binbinao.github.io/>

本仓库内页面可以直接用浏览器打开：

- `hermes-install-guide/index.html`
- `hermes-desktop-tutorial/index.html`
- `tmeeting-workbench/index.html`
- `tmeeting-workbench/demo.html`

腾讯会议工作台介绍页还描述了一个本机桥接服务（`node serve.js`，监听 `127.0.0.1:8787`），但 `serve.js` 不在本仓库中；这里只托管公开介绍和演示页面，不能从此仓库启动真实数据工作台。

## 当前状态

- 最近提交：2026-11-05，新增腾讯会议工作台站点页与在线演示页。
- 内容规模：5 个 HTML 文件，共 4,861 行；本仓库没有脚本、样式或构建配置。
- GitHub Pages 已发布，仓库未归档。
- 根页面页脚标注最近同步时间为 2026-08-10；其中部分卡片指向的站点不属于本仓库。
