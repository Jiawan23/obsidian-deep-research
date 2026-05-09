---
name: obsidian-deep-research
description: "Obsidian 深度调研助手，用于在本地目录创建和维护 Obsidian 友好的 Markdown 知识库，执行调研计划确认、多轮深入调研、结构化笔记、source-map、research-log 和最终报告生成。Use when users ask to 调研、深度调研、生成调研计划、基于当前目录继续调研、读取 supplements/ 或 extern-reports/ 后调研、生成 Obsidian 风格调研笔记和报告、文献综述、论文调研、工程技术调研、竞品分析、技术选型、市场/行业/趋势分析。"
---

# Obsidian Deep Research

## Purpose

Use this skill to run deep research inside a local Obsidian-friendly Markdown knowledge base. Default to Chinese writing, local file organization, structured notes, source mapping, staged research logs, and final reports. Default to using web search when available.

## Non-Negotiable Gate

Always identify or create a research root first. Treat a directory containing `index.md` as an existing research root.

After creating or updating `research-plan.md`, stop immediately and ask the user to confirm, modify, or discard the plan. Do not begin formal research, web searching, note expansion, or report writing until the user clearly confirms in natural language, such as "确认", "可以开始", "按这个计划执行", "approved", "proceed", or "这个计划可以".

If `research-plan.md` already exists and there is no explicit confirmation in the current conversation or project logs, read it, summarize it, and ask the user to confirm, modify, or discard it. Do not proceed directly.

## Workflow

1. Determine the target directory from the user request. If none is given, use the current working directory.
2. Scan for an existing research root:
   - If the target directory contains `index.md`, use it as the root.
   - If a nearby or user-specified directory contains `index.md`, ask only if the choice is ambiguous.
   - If no `index.md` exists, create a new research root at the target directory or a clearly named child folder when the target is not dedicated to this research.
3. If the research topic is not clear from the user request or existing files, ask for the topic, intended use, and expected deliverables. Do not create an empty plan.
4. Create or maintain the standard structure. `AGENTS.md` is optional; create it only when the user provides durable project rules or asks for one.

```text
research-root/
├── AGENTS.md
├── index.md
├── README.md
├── research-log.md
├── research-plan.md
├── source-map.md
├── supplements/
├── extern-reports/
├── notes/
├── reports/
├── assets/
├── archive/
└── templates/
```

5. Read `AGENTS.md` if present and follow it before other project-level preferences.
6. Scan existing `index.md`, `README.md`, `research-log.md`, `research-plan.md`, `source-map.md`, `supplements/`, `extern-reports/`, `notes/`, `reports/`, and `assets/`.
7. Decide what can be reused, what may be stale, what needs updating, and whether the existing plan is confirmed.
8. Generate `research-plan.md` from the required template.
9. Stop and wait for explicit user confirmation.
10. After confirmation, record the confirmation in `research-log.md`, then run multi-round research.
11. Create or update structured notes under `notes/`, maintain `source-map.md`, and write each round summary in `research-log.md`.
12. Before writing final reports, run the final checklist in this skill.
13. Generate final outputs in `reports/`: `final-report.md`, `executive-summary.md`, and `key-findings.md`; add versioned or specialized reports only when useful.

## Priority Rules

Within normal system and developer constraints, resolve research-specific conflicts in this order:

1. `AGENTS.md` user rules
2. User's current instruction
3. `supplements/` user-provided materials
4. `extern-reports/` external AI or human reports
5. Official or authoritative online sources
6. Papers, standards, and technical documentation
7. High-quality blogs and case studies
8. Community discussions

Treat `extern-reports/` as clues only. Verify key facts against original, official, or authoritative sources. Mark unverifiable external-report content as "未验证观点".

## Required Root Files

- `index.md`: lightweight navigation and the root identifier.
- `README.md`: complete research portal.
- `research-log.md`: staged research log; include summaries, not complete search transcripts.
- `research-plan.md`: plan that must be confirmed before formal research.
- `source-map.md`: source-to-note-to-report mapping; do not add a claims table by default.
- `AGENTS.md`: optional user rules; read if present.

Use bundled templates when useful:

- `templates/index-template.md`
- `templates/readme-template.md`
- `templates/research-plan-template.md`
- `templates/note-template.md`
- `templates/final-report-template.md`
- `templates/research-log-round-template.md`
- `templates/source-map-template.md`

## Index And Portal Requirements

`index.md` is a lightweight navigation file and must include:

```markdown
# Index

## Core Files

- [[README]]
- [[research-plan]]
- [[research-log]]
- [[source-map]]

## Reports

- [[reports/final-report]]
- [[reports/executive-summary]]
- [[reports/key-findings]]

## Notes

按目录列出重要笔记入口。

## Assets

按需列出重要图片或图表。
```

`README.md` is the complete research portal and must include:

```markdown
# Research Portal

## 研究主题

## 当前状态

## 调研目标

## 核心问题

## 关键结论摘要

## 主要产物

## 重要笔记

## 当前待办

## 未解决问题

## 最近更新
```

## Plan Requirements

`research-plan.md` must include these sections exactly:

1. `# 调研计划`
2. `## 1. 调研主题`
3. `## 2. 用户目标与使用场景`
4. `## 3. 核心问题`
5. `## 4. 调研范围`
6. `## 5. 排除范围`
7. `## 6. 资料来源策略`
8. `## 7. 笔记组织方式`
9. `## 8. 报告风格`
10. `## 9. 阶段划分`
11. `## 10. 预期产物`
12. `## 11. 验收标准`
13. `## 12. 风险与不确定性`
14. `## 13. 等待用户确认`

After writing the plan, tell the user where it is and ask for confirmation, changes, or rebuild instructions. End the turn there.

## Multi-Round Research

Use at least 3 rounds by default. Adjust upward for broad, high-stakes, fast-moving, or multi-domain topics. Use fewer than 3 rounds only for clearly narrow tasks and explain why in `research-log.md`.

For each round, append this structure to `research-log.md`:

```markdown
## Round N：阶段标题

### 本轮目标

### 搜索/阅读摘要

### 新增或更新的笔记

### 阶段性结论

### 发现的问题

### 下一轮方向
```

Do not save complete search transcripts. Save concise search and reading summaries, source quality observations, and next-step decisions.

## Notes Organization

Prefer the existing `notes/` organization when present. Otherwise choose automatically:

- Use source-type folders when research centers on a few core keywords.
- Use topic folders when goals are broad or scattered.
- Create folders only when corresponding notes exist.

Allowed default folders include `notes/docs/`, `notes/papers/`, `notes/blogs/`, `notes/web/`, `notes/books/`, `notes/repos/`, `notes/standards/`, and `notes/topics/`.

Use English kebab-case filenames by default, such as `react-server-components-official-docs.md`. Chinese filenames are allowed, but avoid spaces, special symbols, overly long names, and platform-incompatible characters.

When updating existing notes, edit the original file directly. Do not add an "更新记录" section unless the user explicitly asks for one.

## Note Requirements

Use YAML frontmatter by default:

```markdown
---
title: "Example Note Title"
type: "docs"
created: 2026-05-09
updated: 2026-05-09
keywords:
  - keyword-1
  - keyword-2
summary: "这是一段简短摘要。"
status: "draft"
confidence: "medium"
---

# Example Note Title

## 关键结论

## 详细内容

## 与其它笔记的关系

## 可引用内容

## 局限性与疑问

## 参考来源
```

For papers and PDFs, extract title, authors, year, venue/source, abstract, research question, method, key findings, limitations, and relevance to the current research. For images, charts, and screenshots, judge whether they are useful; save or reference them in `assets/`; document their source; never treat unsourced visuals as evidence.

## Citation Rules

Use mixed citations: Obsidian links for internal knowledge and footnotes for external sources.

- Link notes as `[[notes/docs/example]]`.
- Link sections as `[[note-name#关键结论]]`.
- Cite external sources in prose with footnotes such as `[^1]`.
- Keep a `参考来源` section at the end of each note or report.
- Maintain `source-map.md` with source, note, and report relationships.

Distinguish facts, opinions, inferences, and recommendations wherever possible.

## Source Reliability

Write source reliability into notes, `source-map.md`, and research judgment. Prefer:

Official documentation, standards, original papers, and authoritative institutional reports
> well-maintained repositories, GitHub issues, and RFCs
> high-quality technical blogs and engineering cases
> community discussions, forums, and social media
> unverified secondhand summaries.

Do not fabricate sources. If a source cannot be verified, label it clearly.

## Web Search Failure

Web search is allowed by default. If web search is unavailable or fails:

1. Tell the user that web search is unavailable or restricted.
2. Ask whether to continue using only local materials.
3. Continue only after confirmation.
4. Use `supplements/`, `extern-reports/`, existing `notes/`, and local files.
5. Mark the limitation in `research-log.md` and final reports.
6. Lower confidence for conclusions affected by the missing web search.

## Reports

Choose the report style from the topic and user goal: academic review, engineering research, business or market research, competitor analysis, technology selection, literature review, policy or standards analysis, or a hybrid report.

Default final outputs:

- `reports/final-report.md`
- `reports/executive-summary.md`
- `reports/key-findings.md`

Optional outputs include `reports/report-v1.md`, `reports/technical-report.md`, and `reports/comparison-report.md`.

Default final report structure:

```markdown
# 调研报告标题

## 摘要

## 背景与问题定义

## 调研范围与方法

## 核心结论

## 详细分析

## 方案/观点比较

## 证据与来源分析

## 风险、不确定性与反方观点

## 建议与行动项

## 未解决问题

## 附录：来源列表
```

Do not add a glossary by default. Include a conclusion confidence table:

```markdown
| 结论 | 置信度 | 主要证据 | 局限性 |
|---|---|---|---|
| 结论 A | 高 | 官方文档、论文、多方实践一致 | 缺少长期生产环境数据 |
| 结论 B | 中 | 多个案例支持，但缺少权威基准 | 场景依赖较强 |
| 结论 C | 低 | 主要来自社区讨论 | 需要进一步验证 |
```

## Final Checklist

Before writing `reports/final-report.md`, verify:

- `research-plan.md` has been explicitly confirmed.
- Minimum research rounds are complete or a justified exception is logged.
- `index.md`, `README.md`, `source-map.md`, and `research-log.md` are updated.
- Necessary notes are created or updated.
- `AGENTS.md` and current user instructions are followed.
- `supplements/`, `extern-reports/`, existing `notes/`, and existing `reports/` are checked.
- Official or authoritative sources are covered when available.
- Papers, standards, technical docs, or high-quality cases are covered where relevant.
- Multiple viewpoints or options are compared.
- Disputes, counterarguments, and uncertainty are identified.
- Facts, opinions, inferences, and recommendations are distinguished.
- Key conclusions include confidence and limitations.
- Unresolved questions are recorded.
- Important sources are captured as structured notes.
- Citations are correct and no sources are fabricated.
- Web-search limits are clearly marked if they occurred.

## Example Requests

- "帮我调研 RAG 评估方法，生成 Obsidian 风格笔记和报告。"
- "对 React Server Components 做深度调研。"
- "读取 supplements/ 和 extern-reports/ 后继续调研。"
- "做一个向量数据库技术选型报告。"
- "围绕 AI Agent 论文调研生成计划。"
- "做某行业 2026 年趋势分析。"

## Example Execution

1. User asks: "帮我调研 React Server Components。"
2. Identify or create the research root using `index.md`.
3. Read `AGENTS.md` and existing materials.
4. Write `research-plan.md`, `index.md`, `README.md`, `research-log.md`, and `source-map.md` scaffolds as needed.
5. Stop and ask: "我已生成调研计划，请确认、修改或补充。"
6. User says: "确认，可以开始。"
7. Record confirmation, run at least 3 research rounds, update notes and source map.
8. Run final checklist.
9. Write `reports/final-report.md`, `reports/executive-summary.md`, and `reports/key-findings.md`.

## Common Mistakes To Avoid

- Do not start research after creating `research-plan.md`.
- Do not treat `extern-reports/` as evidence without verification.
- Do not create empty plans when the topic is unknown.
- Do not ignore `AGENTS.md`.
- Do not save noisy full search transcripts.
- Do not invent source metadata, citations, charts, or claims.
- Do not overwrite an existing organization pattern without a reason.
- Do not write final reports before the plan is confirmed and the final checklist passes.
