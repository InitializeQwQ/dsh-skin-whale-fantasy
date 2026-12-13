# dsh-skin-whale-fantasy

[![License: CC BY-NC-SA 4.0](https://img.shields.io/badge/License-CC%20BY--NC--SA%204.0-lightgrey.svg)](LICENSE)
![Platform](https://img.shields.io/badge/platform-web-blue)
![Version](https://img.shields.io/badge/version-1.0.0-green)

[English](README.md) | 中文

**鲸鱼娘 · 未至之境（Whale Girl · The Unreached）** 是 DeepSeek Harness（DSH）的独立暗色主题。启用插件即可使用，禁用后恢复原来的外观。

这个 [fork](https://github.com/InitializeQwQ/dsh-skin-whale-fantasy) 让聊天记录在输入框上沿停止显示，输入框仍能透出鲸鱼背景。基于[原独立插件](https://github.com/jiangwangyang/dsh-skin-whale-fantasy)。

![hero](docs/screenshots/whale-fantasy.jpg)

## 特性

- 半透明深蓝面板搭配青色点缀，输入框和文件变更卡片下方仍能看到壁纸。
- 背景循环播放 2.58 秒的眨眼动画，深色遮罩降低画面亮度，方便阅读文字。
- 样式和视频随客户端打包，运行时无需联网加载皮肤资源。

## 安装

**DSH 兼容性**　插件声明的兼容范围为 `^0.3.0-rc.1`。目前仅在 DSH 桌面版 `0.3.0-rc.1` 上确认插件能正常启用，尚未实测 `0.3.0` 正式版。

打开 **插件 → 添加插件**，粘贴下方完整仓库地址。安装完成后，启用 `dsh-skin-whale-fantasy`。

`https://github.com/InitializeQwQ/dsh-skin-whale-fantasy`

使用命令行安装时，请选择当前 DSH 实例使用的配置。

```bash
# 桌面版
dsh plugin --profile desktop add github:InitializeQwQ/dsh-skin-whale-fantasy

# 网页版
dsh plugin --profile web add github:InitializeQwQ/dsh-skin-whale-fantasy
```

## 使用

- 即使系统处于亮色模式，主题也会使用暗色配色。
- 本插件与皮肤中心（`@linxin666/dsh-client-ui-skin-center`）都会设置 `data-dsh-skin` 属性并控制壁纸，请只启用其中一个。
- 在**插件**页禁用或卸载即可关闭主题。也可以使用 `dsh plugin --profile desktop remove dsh-skin-whale-fantasy` 从桌面版配置中卸载。

## 工作原理

主题在浏览器端运行。[皮肤资源模块](src/client/skin-assets.ts) 以多行 CSS 字符串导出配色和布局规则，同时提供内嵌视频。[客户端](src/client/index.ts) 将样式加入 `document.head`，设置 `html[data-dsh-skin="whale-fantasy"]`，并将页面背景设为透明。视频、不透明度为 50% 的深蓝遮罩和渐变层放在同一个固定背景层中。

禁用插件时，`ctx.effect` 的清理函数会移除样式、主题属性、事件监听器和壁纸，释放视频 URL，并恢复之前的页面背景。

### 背景视频

视频位于 `assets/whale-blink-loop.mp4`（base64 内联进 `src/client/skin-assets.ts`），为上游 25.5 秒循环裁剪出的 2.58 秒眨眼片段（第 378-439 帧，15.71 秒–18.29 秒；删除开头线条构建段，剩余眨眼首尾同相位可无缝循环）。上游下载地址：[jsDelivr CDN](https://cdn.jsdelivr.net/gh/zhu1090093659/dsh-web@dev/market/dist/assets/skins/whale-fantasy/assets/whale-fantasy-loop.mp4)（[GitHub raw 备用](https://raw.githubusercontent.com/zhu1090093659/dsh-web/dev/market/dist/assets/skins/whale-fantasy/assets/whale-fantasy-loop.mp4)）。复现命令：

```bash
ffmpeg -ss 15.7083 -i whale-fantasy-loop.mp4 -frames:v 62 \
  -c:v libx264 -crf 19 -preset slow -pix_fmt yuv420p -an \
  -movflags +faststart assets/whale-blink-loop.mp4
```

运行时视频从内联 base64 解码为 blob URL，交给静音、循环、内联播放的 `<video>` 元素（`object-fit: cover`）——不发起任何网络请求。

## 从源码构建

```bash
pnpm install
pnpm build        # 打出 lib/index.js + lib/client.js（资产已随仓库分发，无下载步骤）
```

## 项目结构

```
.
├── cordis.patch.yml      # bundle 补丁：把插件行插入 web 插件名册
├── package.json          # exports、dsh.bundle / dsh.client 清单
├── lib                   # 构建产物（已提交，git 安装无需构建步骤）
├── assets
│   └── whale-blink-loop.mp4   # 裁剪后的背景视频；skin-assets.ts 中 base64 的来源
└── src
    ├── index.ts          # Host 半边（空实现）
    └── client
        ├── index.ts      # 客户端（样式、壁纸与清理逻辑）
        └── skin-assets.ts   # 皮肤资产（CSS + 视频，全部内联）
```

## 署名

皮肤本体——`skin.json` / `skin.css` / `patches.css`、调色板、全部全息化 HUD 规则与背景视频——均为 **stushansusu** 原创，按 [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/) 发布。来源：https://github.com/zhu1090093659/dsh-web/tree/dev/market/dist/assets/skins/whale-fantasy。

## 许可

本独立插件及其改编内容同样按 [CC BY-NC-SA 4.0](./LICENSE) 发布。
