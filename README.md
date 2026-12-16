# 召唤神龙（H5 静态版）

基于 Cocos Creator 2.4.5 的《召唤神龙》H5 小游戏，已改造为纯静态站点，部署于 GitHub Pages。

## 部署地址

https://sg-qz.github.io/shenglongh5/

## 本次改造

原项目依赖 Google AdSense / IMA 广告 SDK 来实现「看完广告再进入游戏」的流程。静态托管下这些外部脚本会报错、请求被拦截，因此做了如下处理：

- 移除 `ads.js` / `ima3.js` / AdSense 相关脚本引用及其文件。
- 用一段本地存根替代广告回调：`showMyAds()` 直接走无广告分支进入游戏，`adBreak()` 空实现。游戏本体（Cocos 引擎、场景、音频、存档）完全未改动。
- 修复原 `onload()` 中对已注释元素 `canvasDiv` 的空引用。
- 补充 `singleColor.png`（Cocos 引擎默认纹理，避免 404）。
- 清理服务器遗留文件 `.htaccess` / `.user.ini` / `404.html` / `.idea/`。

## 说明

- 存档位于浏览器 `localStorage`，进度保存在当前浏览器本地。
- 游戏内的分享/PV 统计请求（`Service/Share` 等）会指向当前域名，静态托管下会 404，但不影响游戏运行。
- 仅供学习交流，如有侵权请联系删除。
