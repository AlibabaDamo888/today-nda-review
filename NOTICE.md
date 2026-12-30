# NOTICE

本仓库是 **Today 改造版**，上游为 [anthropics/claude-for-legal](https://github.com/anthropics/claude-for-legal)（Apache-2.0，10348 ★，2026-12-28 查询；© 2026 anthropics / claude-for-legal contributors）。

## 改了什么

- 中文入口；去掉斜杠命令与 agent 链依赖，改为自然语言直接触发。
- playbook 路径从 `~/.claude/plugins/config/...` 改到技能目录 `playbook.md`，缺失时给降级规则。
- 去掉 matter workspace 等多代理流程，改为单文件审阅。

## 没搬什么

- matter 工作区、/commercial-legal 命令族与 hook。
- cold-start 访谈脚本（缺失时改用对话式问立场）。

## 版权

- 上游：© 2026 anthropics / claude-for-legal contributors，Apache-2.0，见 `LICENSE`。
- Today 改造部分（新增的中文 `SKILL.md`、`README.md`、`NOTICE.md` 等）：MIT。
