# Obsidian Deep Research

Obsidian Deep Research is a Codex skill for running deep research workflows as an Obsidian-friendly Markdown knowledge base. It is designed for Chinese-first research writing, local file organization, structured notes, source maps, staged research logs, and final reports.

The skill is useful for literature reviews, paper surveys, engineering research, competitor analysis, technology selection, market and industry trend analysis, and other research tasks that benefit from durable local notes.

## Core Workflow

The skill enforces a planning gate:

1. Identify or create a research root.
2. Use `index.md` as the research-root marker.
3. Create or update `research-plan.md`.
4. Stop and wait for explicit user confirmation.
5. After confirmation, run multi-round research.
6. Maintain structured notes, source mapping, logs, and reports.

The skill must not begin formal research before the user confirms `research-plan.md`.

## Research Root Structure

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

## Included Files

- `SKILL.md`: the full skill instructions and workflow rules.
- `templates/research-plan-template.md`: required planning template.
- `templates/note-template.md`: structured note template with YAML frontmatter.
- `templates/final-report-template.md`: default final report skeleton.
- `templates/research-log-round-template.md`: per-round log template.
- `templates/source-map-template.md`: source-to-note-to-report mapping template.
- `templates/index-template.md`: Obsidian index template.
- `templates/readme-template.md`: research portal template.
- `examples/example-user-requests.md`: example prompts that should trigger the skill.
- `examples/example-directory-tree.md`: example output directory layout.

## Installation

Copy this folder into your Codex skills directory:

```powershell
Copy-Item -Recurse . "$env:USERPROFILE\.codex\skills\obsidian-deep-research"
```

Restart Codex or refresh skills if needed.

## Example Requests

- 帮我调研 React Server Components，生成 Obsidian 风格笔记和报告。
- 对多模态 Agent benchmark 做深度调研。
- 围绕向量数据库选型生成调研计划。
- 基于当前目录继续调研，先读取 supplements/ 和 extern-reports/。
- 做一份 AIGC 检测方法的文献综述。
- 做某行业 2026 年市场趋势分析。

## Design Notes

- Default writing language is Chinese.
- Web search is allowed by default.
- `AGENTS.md`, when present in a research root, has priority over other research-specific preferences.
- External AI reports in `extern-reports/` are treated as clues, not facts.
- Notes and reports should distinguish facts, opinions, inferences, and recommendations.
- Final reports include confidence tables and unresolved questions.
