# today-nda-review

```yaml
skill: nda-review
repo: https://github.com/AlibabaDamo888/today-nda-review
for: Today (todayai.cn) local skill
category: legal
what: "收进来的 NDA 快速分级：绿（常规可签）/ 黄（要点需律师看）/ 红（有阻断条款），只为省律师时间，不做终签。"
use_when:
  - "销售/BD 收到对方 NDA，想先看能不能签"
  - "要一份 NDA 要点清单"
  - "想快速查出哪条不能接受"
not_for:
  - "起草 NDA 或改出最终稿"
  - "判断法律效力或替代律师"
triggers:
  - "审一下这份 NDA"
  - "这个保密协议能签吗"
  - "NDA 有坑吗"
  - "帮我看看这份保密协议"
skill_path: ~/.today/skills/user/nda-review/SKILL.md
install: |
  git clone https://github.com/AlibabaDamo888/today-nda-review.git ~/.today/skills/user/nda-review
commands:
  - "读 references/upstream-skill.md 的完整流程（anthropics/claude-for-legal）"
input: "NDA 文本 + 你的角色（披露/接收）"
output: "绿/黄/红分级 + 条款要点 + 改动建议"
runtime: "纯提示词"
upstream: https://github.com/anthropics/claude-for-legal
upstream_stars: "10348"
upstream_license: Apache-2.0
license: Apache-2.0
modified_from_upstream: true
```

> 上面这段是给 AI 读的固定摘要（字段固定、可直接解析）；下面是人读的说明。

改自 [anthropics/claude-for-legal](https://github.com/anthropics/claude-for-legal)（2026-12-28：10348 ★ · Apache-2.0 · 最近更新 2026-12-28）。

## 装上就能用

```bash
git clone https://github.com/AlibabaDamo888/today-nda-review.git ~/.today/skills/user/nda-review
```

「审下这份 NDA，我们是接收方」，然后贴文本或给文件。

## 实测（2026-12-28，Today Linux 沙箱）



## 目录

```
.gitignore
LICENSE
NOTICE.md
SKILL.md
references/upstream-skill.md
```

## 致谢

- 上游：[anthropics/claude-for-legal](https://github.com/anthropics/claude-for-legal)

## 许可证

Apache-2.0，见 `LICENSE`。
