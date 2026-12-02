# 📱 英语专业助手 Pro · 设备管理页（nvc-devices）

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![GitHub stars](https://img.shields.io/github/stars/takajie6223-cloud/nvc-devices?style=flat-square)](https://github.com/takajie6223-cloud/nvc-devices/stargazers)
[![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-在线使用-brightgreen)](https://takajie6223-cloud.github.io/nvc-devices/devices.html)

> **English summary:** This is the self-service device management page for *English News Vocabulary Pro* (英语专业助手 Pro). Paste your license code (starting with `NVC1.`) to see which devices are bound to it — up to 3 per code — and unbind old ones yourself (up to 2 unbinds per month) after switching computers or reinstalling your browser. It is a single static page with no secrets in the repo; your code is sent only to the license gateway. Live page: https://takajie6223-cloud.github.io/nvc-devices/devices.html

## 🔗 在线使用

👉 **https://takajie6223-cloud.github.io/nvc-devices/devices.html**

不用安装、不用注册，打开页面粘贴授权码就能用。

## 🎯 这是做什么的

这是 [英语专业助手（english-news-vocabulary）](https://github.com/takajie6223-cloud/english-news-vocabulary) Chrome 插件 **Pro 版的授权设备自助管理页**。

一个 Pro 授权码最多可同时绑定 **3 台设备**。如果你**换了新电脑、重装了浏览器或系统**，旧设备的绑定会占着名额，导致新设备激活不了——这时不用联系任何人，在这个页面里自己解绑旧设备，再到新设备上重新激活即可。

## 🪜 使用步骤

1. 打开[设备管理页](https://takajie6223-cloud.github.io/nvc-devices/devices.html)。
2. 把你的**整串授权码**（以 `NVC1.` 开头）粘贴到输入框，点击「查询已绑设备」。
3. 页面会列出已绑定的设备及其绑定时间、最近使用时间。看不懂设备名没关系，**以最近使用时间为准**：留下常用的，解绑不用的那台。
4. 点击对应设备右侧的「解绑此设备」并确认。解绑后，该设备上的 Pro 会立即失效。
5. 回到新设备，打开插件欢迎页重新激活即可。**解绑不会消耗激活次数，授权码永久有效。**

规则速览：

- 每个授权码最多同时绑定 **3 台设备**
- 每月最多自助解绑 **2 次**（用完后下个月自动恢复）
- 查询结果会提示授权码状态：无效 / 尚未登记 / 已被停用时页面会给出对应说明

## 🔒 隐私与安全

- 本仓库只有一个静态页面（`devices.html`，`index.html` 为同一页面），**不含任何密钥或后台凭据**，源码可直接查看。
- 你输入的授权码只会通过 HTTPS 发送到插件的授权网关（CloudBase HTTP 网关）做绑定查询与解绑，页面本身不存储、不转发到其他地方。
- 请勿把授权码发给他人：拿到授权码的人可以解绑你的设备。

## 🛠️ 自行部署

这是一个纯静态页面，部署到任何静态托管都可以：

1. Fork 本仓库，或直接下载 `devices.html`。
2. 用 GitHub Pages：仓库 `Settings → Pages` 中选 `main` 分支、`/ (root)` 目录即可（仓库已带 `.nojekyll`，页面会原样发布）；也可以放到任意静态服务器 / 对象存储上。
3. 如果你要对接自己的授权后端，打开 `devices.html`，把脚本顶部的 `ACT_REST` 常量改成你自己的网关地址即可；页面通过 `POST /status` 查询绑定、`POST /unbind` 解绑。

## 🧩 配套插件

本页面服务于英语专业助手 Pro，插件本体在这里：**[english-news-vocabulary](https://github.com/takajie6223-cloud/english-news-vocabulary)** —— 新闻取词生词本，带离线词典、YouTube 双语字幕与 FSRS 复习。

## 💬 反馈

页面打不开、查询报错或有改进建议，欢迎到 [GitHub Issues](https://github.com/takajie6223-cloud/nvc-devices/issues) 留言。

## 📄 许可证

[MIT](LICENSE) © takajie6223-cloud。

---

⭐ 如果这个小工具帮到了你，欢迎点一个 Star 支持。
