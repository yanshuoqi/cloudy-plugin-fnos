# Cloudy 飞牛音乐插件 (`cloudy-plugin-fnos`)

兼容 **Cloudy 1.5.5+**（`mygo-music` 插件规范）的 **飞牛音乐（fnOS Music）** NAS 第三方音源插件。

## 功能特性

- **曲库与搜索**：支持搜索 NAS 中的单曲、专辑、歌手，支持查看专辑与歌手详情页
- **音轨与歌词**：支持音频流播放与同步 LRC 歌词获取
- **歌单、收藏与历史**：支持个人歌单、红心收藏（读取/开关）、最近播放列表与播放记录上报
- **多种登录与连接方式**：
  - 飞牛音乐独立账号密码登录（支持 Token 失效静默续期）
  - 网页窗口登录（适用于 HTTPS 域名 / fnOS NAS OAuth）
  - 手动填入 Cookie 中的 `music-token`（局域网 HTTP + fnOS 系统账号推荐）
  - 内置 **「查看当前登录状态」** 与 **「退出登录 / 清除凭据」** 开关

## 安装与配置

1. 在 Cloudy 客户端打开 **「设置 → 插件 → 添加插件…」**，输入仓库 `yanshuoqi/cloudy-plugin-fnos`（或从 [Releases](https://github.com/yanshuoqi/cloudy-plugin-fnos/releases) 下载最新 `cloudy-plugin-fnos.zip` 本地导入）。
2. 在插件设置中填写 **「飞牛 NAS 地址（如 http://192.168.1.10:5666）」**（局域网 IP 或 HTTPS 域名，插件会自动补全 `/music`）并按回车保存。
3. 完成登录（三选一）：
   - **独立账密**：填好用户名和密码后点击登录；
   - **HTTPS 网页登录**：用户名/密码留空并确认地址为 `https://`，点击登录后在弹出窗口中完成授权；
   - **手动 Token**：从浏览器登录后的 Cookie 中复制 `music-token` 值填入并回车保存。

## 致谢与协议

- 协议与签名参考：[Raduap/FN-Music-Apple](https://github.com/Raduap/FN-Music-Apple)
- 开源协议：[MIT License](LICENSE)
