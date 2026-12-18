# Research Workflow D2.1

面向计算机图形学（CG）、计算摄影（CP）和计算机科学的 Codex 科研 Skill。它帮助你比较研究路线、检查证据、记录失败原因，并在下一次会话中继续研究。

**[在线打开中文交互手册](https://huangguan0618.github.io/research-workflow/)** · **[下载中文交互手册](https://github.com/huangguan0618/research-workflow/raw/refs/heads/main/index.html)** · [Skill 入口](research-workflow/SKILL.md) · [多路线探索](research-workflow/references/search.md) · [分学科证据检查](research-workflow/references/evidence.md)

直接访问在线手册，或将 `index.html` 保存到本地，用浏览器打开。选场景、填写研究问题，复制提示词到 Codex。页面可以离线使用，输入内容不会上传。GitHub 文件预览显示 HTML 源码。

## 快速开始

下载并解压仓库，将内层包含 `SKILL.md` 的整个 `research-workflow/` 目录复制到 `~/.codex/skills/`。若设置了 `CODEX_HOME`，使用该目录下的 `skills/`。同名版本请先备份。新开 Codex 会话并输入：

```text
$research-workflow
新渲染器耗时减半，但暗部误差上升。如何判断同等精度下有没有加速？
请先比较不同解释，找出最有区分力的证据，再给出可执行的验证方案。
只读现有材料，标明还需要哪些数据。
```

## 自动分工和复审

可将 [全局指令示例](examples/AGENTS.md) 的研究部分合并到 `~/.codex/AGENTS.md`，保留原有规则，新开会话生效。使用自定义 CODEX_HOME 时以该目录为准。配置后可直接描述科研问题。当前环境、项目要求与用户指定的任务范围始终有效。

- 简单解释、日常修复和单项检查直接处理。可明确指定“单 Agent”“只审查”或“只做计划”。
- 遇到可分开的复杂问题、停滞路线或高影响结论，主 Agent 在允许时自动分工。探索者提交证据，独立审查者提出具体反例，主 Agent 根据判定在当前任务内直接推进，不等“继续”。
- 修正后回归并重新审核。受阻路线等待新机制。无法独立验证时标明自查。目标满足、用户停止、预算耗尽或没有可行路径时结束，不在会话外持续运行。

[协作协议](research-workflow/references/orchestration.md) · [CG / CP 检查](research-workflow/references/graphics.md) · [研究轮次记录](research-workflow/assets/research-round.md)

## 十二个常用场景

前五项覆盖开题、探索、续研、审查与收工。手册另附 Crouzeix 方法拆解和跨学科追问示例。切换模板时保留当页草稿，复制时自动加入 Skill 名称、问题与共用限制。

| 场景 | 建议提供 | 预期交付 |
| --- | --- | --- |
| 开始研究 | 问题、材料、目标 | 初步发现与下一步 |
| 深度探索 | 已知条件、研究边界 | 不同路线、反例与瓶颈 |
| 继续研究 | 项目路径、上次交接 | 复核关键证据并推进下一步 |
| 独立审查 | 论文、证据或数据 | 具体异议及可支持的表述 |
| 收工交接 | 当前对话和相关记录 | 重要决策、失败路线与下一项检查 |
| 文献综述 | 范围、时间、语言 | 原始来源、分歧与缺口 |
| 实验迭代 | 基线、约束、预算 | 对照、失败记录与验证范围 |
| 独立推导 | 问题和允许的先验信息 | 独立结果、假设与边界 |
| 写作核查 | 草稿与研究记录 | 主张核对和修改建议 |
| 渲染验证 | 参考解、场景和误差阈值 | 正确性检查与匹配质量的成本比较 |
| 成像评估 | RAW 流程、场景与设备划分 | 泄漏排查和泛化边界 |
| 审核重启 | 版本、证据、上轮异议 | 判定、下一轮动作和重新验证 |

多 Agent 协作取决于授权与运行环境。跨会话延续依赖可访问的项目记录。Skill 提供研究指引，实际执行与验证范围以当次工作记录为准。

## 设计参考

多路线探索借鉴 [Crouzeix Prompt](https://github.com/pingfanfan/crouzeix-conjecture-prompt-bilingual)、[Long-Horizon Prompting](https://github.com/muratcankoylan/Agent-Skills-for-Context-Engineering/tree/main/skills/long-horizon-prompting)、[RigorQuant](https://github.com/linxichen/dsh-rigorquant) 与 [Math Research](https://github.com/jmf-enigma/math-research)。研究记录、审查与实验迭代参考 [ARA](https://github.com/ARA-Labs/Agent-Native-Research-Artifact)、[ARIS](https://github.com/wanshuiyin/Auto-claude-code-research-in-sleep)、[Research Rigor](https://github.com/bsq415/research-rigor-skill) 与 [Autoresearch](https://github.com/uditgoenka/autoresearch)。

## 更新在线手册

网站使用 `gh-pages` 分支根目录。修改 `main` 中的 `index.html` 后，请同步到 `gh-pages` 并保留 `.nojekyll`。仅更新 Skill 时无需重新发布手册。
