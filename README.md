# 知乎静阅

[![License: AGPL v3](https://img.shields.io/badge/License-AGPL_v3-blue.svg)](LICENSE)

知乎静阅是一个桌面知乎阅读优化脚本，提供响应式布局、浅色／深色／石墨灰配色，以及正文和评论主题适配、悬浮收起、返回顶部与关键词去跳转。

## 功能

- 正文随窗口宽度调整，首页、问题页、回答详情页、搜索和专栏使用集中阅读布局。
- 提供「浅色模式」「深色模式」「石墨灰」三种配色。浅色和深色直接切换知乎自带主题，石墨灰在知乎深色主题上叠加脚本配色。
- 固定启用头像置左、隐藏侧栏，滚动后自动显示返回顶部入口。
- 正文展开后提供靠近内容列的悬浮收起入口；评论展开时优先收起评论。
- 直答关键词保留文字、取消跳转；普通正文链接保留。
- 可设置顶栏精简、隐藏创作卡片、搜索推荐净化、盐选专栏屏蔽、虚构创作屏蔽、低评论内容过滤等阅读偏好。

右侧工具条提供「阅读偏好」和「返回顶部」。不包含自定义背景图片功能。

## 安装

1. 在桌面浏览器安装 [Tampermonkey](https://www.tampermonkey.net/)。
2. 点击[安装知乎静阅](https://raw.githubusercontent.com/Zorabi/zhihu-quiet/main/zhihu-quiet.user.js)，在脚本管理器中确认安装。
3. 打开或刷新 [知乎](https://www.zhihu.com/)。

安装了其他知乎美化、简化脚本时，建议先停用，避免样式和按钮重复。由本项目早期个人版本迁移时，可在原脚本编辑器中全选替换，以保留该脚本已有的偏好存储。

脚本提供 GitHub 更新地址，后续更新由脚本管理器按其自身设置检查。

## 使用

- 点击右侧工具条的偏好图标，切换配色或调整内容过滤。
- 页面滚动超过 300px 后，工具条显示返回顶部。
- 暂停「启用静阅」可恢复网站原有外观；按 Escape 可关闭偏好面板。
- 头像位置和侧栏布局采用固定设置，不提供单独开关。

## 兼容性与限制

适配范围为 `www.zhihu.com` 和 `zhuanlan.zhihu.com` 的桌面网页。主要适配目标为 Chrome 与 Tampermonkey，不承诺移动版及所有浏览器表现一致。

知乎改版或其他浏览器扩展注入样式后，部分布局可能需要更新。发布前已完成 JavaScript 语法检查，以及基于离线页面的布局、偏好迁移和悬浮按钮交互检查；离线检查不能替代每个在线页面的验证。

## 开发与反馈

无需构建工具，直接编辑 `zhihu-quiet.user.js`。安装 Node.js 后可执行语法检查：

```bash
node --check zhihu-quiet.user.js
```

提交问题时，请附页面类型、窗口宽度、脚本版本和已遮盖个人信息的截图。提供 HTML 时请先移除账户信息、令牌及其他隐私数据。欢迎通过 Issue 或 Pull Request 反馈。

## 来源与许可证

本项目基于 chengdu 的「知乎简化」1.36 修改。原始脚本采用 MIT 许可，相关声明保留于 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。

Copyright (c) 2026 dongx。

本项目基于 [GNU Affero General Public License v3.0](LICENSE) 发布（SPDX：`AGPL-3.0-only`）。
