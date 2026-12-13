# 来源与证据边界

对应报告：[README.md](README.md)

## 本轮扫描窗口

- 上次成功扫描结束：2026-12-13 16:18 Asia/Shanghai（newestId 2132027374405628204）。
- 本轮时间线覆盖 2026-12-13 16:18 至 20:10 Asia/Shanghai，共 237 条。
- 书签 95 条，没有新增。
- 去重：仓库 latest-reports 没有 claude-for-financial-services-cn 的记录。

## 来源

| 来源 | 访问方式 | 时间 | 用到的内容 | 不用它证明的事情 | 等级 |
| --- | --- | --- | --- | --- | --- |
| [BTCqzy1 2132060684641067158](https://x.com/BTCqzy1/status/2132060684641067158) | 用户已连接的 X 主页时间线只读接口 | 2026-12-13 18:30 Asia/Shanghai | 「63 个开源 Skill」及功能描述、仓库链接 | 输出质量 | A |
| [回复 2132061496402489383](https://x.com/BTCqzy1/status/2132061496402489383) | 同上 | 2026-12-13 18:34 Asia/Shanghai | 安装命令、数据源说明 | Wind/iFind 授权条件 | A |
| [jwangkun/claude-for-financial-services-cn](https://github.com/jwangkun/claude-for-financial-services-cn) | GitHub 接口读取元数据；git clone | HEAD d7585ca，2026-09-14 12:55 Asia/Shanghai | 描述、星数、许可、目录结构、SKILL.md 数量、MCP 服务 | 实际运行效果 | A |
| 本机检查 | py_compile、临时虚拟环境运行 scripts/validate.py | 2026-12-13 20 时扫描 | akshare-mcp 脚本可编译；validate.py 输出未见失败项 | 服务能否成功取数 | A |

## 明确没有访问或没有采用的材料

- 未安装 Claude Code 或插件，未启动 MCP 服务，未调用任何数据源。
- 未核对 Wind、iFind 的授权与费用。
- 未逐个阅读 63 个技能文件。
- 未编造收益或回测。
