# 爆款内容团队

一套可以直接用的内容智能体：1 个总协调 + 6 个专员 + 1 个独立核验员。你给一个主题，它们找爆款、拆套路、写原创草稿、挑错，最后把合格的稿子交给你，**发不发由你定**。

在 [Claude Code](https://docs.claude.com/en/docs/claude-code/overview) 里使用。

## 谁干什么

| 角色 | 做什么 | 产出 | 说明文件 |
|---|---|---|---|
| 总协调 | 定主题、派活、检查交接、停手，自己不写稿 | 00-任务单.md | `.claude/skills/viral-team/SKILL.md` |
| 01 爆款猎手 | 跨平台找正在火的内容和冒头话题 | 01-爆款清单.md | `.claude/agents/viral-scout.md` |
| 02 内容分析 | 拆为什么火 | 02-为什么火.md | `.claude/agents/content-analyst.md` |
| 03 钩子专家 | 收集开头、标题套路，积累钩子库 | 03-钩子.md、work/钩子库.md | `.claude/agents/hook-expert.md` |
| 04 受众研究 | 翻评论找真实痛点 | 04-受众痛点.md | `.claude/agents/audience-research.md` |
| 05 内容创作 | 写原创图文、长帖、短视频脚本 | 05-内容草稿.md | `.claude/agents/content-creator.md` |
| 06 效果分析 | 按真实发布数据复盘 | 06-复盘.md | `.claude/agents/performance-analyst.md` |
| 独立核验 | 不写稿，只挑错 | 07-核验.md | `.claude/agents/content-reviewer.md` |

## 一轮怎么跑

1. 爆款猎手、受众研究同时找资料
2. 内容分析、钩子专家同时拆套路
3. 内容创作写草稿
4. 独立核验挑错，最多改一次、再核一次
5. 合格的草稿交给你

## 怎么用

1. 把 `.claude/`、`docs/`、`work/` 复制到你的项目根目录。
2. 填 `docs/项目资料.md`：做什么、给谁用、发在哪、什么不能说。所有角色都按它写。
3. 在项目里打开 Claude Code，说「跑一轮爆款内容，主题是 ×××」，或输入 `/viral-team`。
4. 草稿在 `work/content/日期-主题/`。
5. 发布后把数据填进 `work/效果记录.md`，说「复盘一下效果」。

第一次用，可能要新开一个 Claude Code 对话才认得出这些角色。跑一轮会同时用到好几个智能体，比较费额度。

## 规矩

- 只学套路，不搬运；不编数据、不编用户评价。
- 不自动发布、不登录账号、不花钱、不私信、不评论。
- 每个专员每轮最多返工 1 次，网页打不开就换来源，不反复试。

## 许可

[MIT](LICENSE)：可以随便使用、修改、商用，保留署名和许可说明即可。
