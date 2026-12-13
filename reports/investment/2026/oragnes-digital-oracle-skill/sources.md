# 来源与证据边界

对应报告：[README.md](README.md)

## 本轮扫描窗口

- 上次成功扫描结束：2026-12-13 08:16 Asia/Shanghai（newestId 2131906146340643219）。
- 本轮时间线 184 条，3 页，2026-12-13 08:18 至 12:14 Asia/Shanghai，与上一轮相接。
- 书签 96 条，没有新增或移除。
- 去重：仓库 latest-reports 没有 digital-oracle 的记录。

## 来源

| 来源 | 访问方式 | 时间 | 用到的内容 | 不用它证明的事情 | 等级 |
| --- | --- | --- | --- | --- | --- |
| [@oragnes 2131962319819403341](https://x.com/oragnes/status/2131962319819403341) | 用户已连接的 X 主页时间线只读接口 | 2026-12-13 12:00 Asia/Shanghai | 「24 个」「0 个 API Key」「MIT 开源」「自带中文文档」、实测读数、信号卡与证伪条件描述、安装命令 | 实测读数、星数 | A（原文）/ C（实测读数） |
| [komako-workshop/digital-oracle README](https://github.com/komako-workshop/digital-oracle) | HTTP 读取 raw README | 2026-12-13 12 时扫描 | 项目定位、MIT 标记、24 个 provider、无 API key、安装命令、Python 3.10+、信号卡、流程、限制与免责声明 | 各数据源当前可用性 | A |
| README.zh-CN.md | HTTP 读取 | 同上 | 中文文档存在 | — | A |
| LICENSE | HTTP 读取 | 同上 | MIT License，Copyright (c) 2026 komako-workshop | — | A |
| GitHub API repos/komako-workshop/digital-oracle | HTTP | 同上 | 返回 403 限流 | 星数 | D |

## 明确没有访问或没有采用的材料

- 帖子所附 42 秒演示视频，未观看。
- 没有安装或运行该技能，没有调用数据源复现实测读数。
