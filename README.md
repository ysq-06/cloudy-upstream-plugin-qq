# Cloudy QQ 音乐音源插件（上游兼容独立版）

Cloudy 上游兼容 QQ 音乐音源插件：搜索、播放、歌词、歌单与原生 QQ/微信/网页登录。

本仓库面向原版上游 [`nya-owo/cloudy`](https://github.com/nya-owo/cloudy)（`1.5.5+` / `cloudy api: 1`），与 **Cloudy Multi** 聚合版插件仓库（`cloudy-plugin-*` / `cloudy-plugins`）完全独立维护。

## 安装

在 Cloudy 的「设置 → 插件 → 添加插件…」中填入：

```
ysq-06/cloudy-upstream-plugin-qq
```

或从 Releases 下载 `cloudy-plugin-qq-v1.2.0.zip` 本地导入：

- GitHub Releases：[`v1.2.0`](https://github.com/ysq-06/cloudy-upstream-plugin-qq/releases/tag/v1.2.0)
- Gitee 镜像：[`v1.2.0`](https://gitee.com/shuoqi628/cloudy-upstream-plugin-qq/releases/tag/v1.2.0)

## 本次更新（`v1.2.0`）

v1.2.0：面向原版 nya-owo/cloudy (1.5.5+) 的独立适配版。新增原生 QQ 扫码（ptlogin2 + qrImage），支持 QQ / 微信 / 网页三种登录方式；保留 color 与 hires；移除重复 defaultQuality / clearLogin 设置。

## 相关仓库

- 6 插件汇总仓库：[`ysq-06/cloudy-upstream-plugins`](https://github.com/ysq-06/cloudy-upstream-plugins)（[Gitee](https://gitee.com/shuoqi628/cloudy-upstream-plugins)）