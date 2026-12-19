# Ray Editorial Report

Design and restyle HTML comparison tables, QA matrices, and research reports in a restrained editorial / academic report style.

以克制、专业的工程与研究报告风格设计和改造 HTML 功能对比表、QA 测试总表与调研报告。

## What it is / 它解决什么问题

`ray-editorial-report` is an Agent Skill for turning AI-dashboard-looking HTML reports (teal accents, rounded cards, colored pill badges, decorative icons, flat visual hierarchy) into publication-grade engineering reports—while keeping all interactive features (search, filtering, detail drawers, CSV export, print layout) intact.

`ray-editorial-report` 面向功能对比矩阵、QA 测试总表、产品评测与技术调研报告。它在保留全部交互能力（搜索、筛选、详情抽屉、导出、打印）的前提下，彻底去除常见的 AI 仪表盘感，建立“结论先行、黑白克制、三线表排版”的阅读体验。

## Design direction / 设计方向

- **Ink-first palette**: pure white ground (`#fff`) and charcoal ink (`#14161a`); semantic colors reserved strictly for risk and exceptions (red for unsupported/P0 gaps, amber for pending verification).
- **Two weights, serif headings**: Songti / Noto Serif headings and KPI numbers paired with system sans body and tabular monospace codes, strictly using `400` and `600` weights.
- **Rules over cards**: academic three-line tables, `2px`/`1px` rules, `0–2px` border radius, zero box-shadows.
- **High data-ink ratio**: replace colored status pills with typographic symbols (`✓` / `✕` / `?`), drop decorative button icons, and shade only the gap/unsupported column in overview heatmaps.
- **Conclusion first**: masthead with monochrome brand mark → metadata strip → Executive Summary + 2×2 serif KPIs → overview matrix → three-line table → clean detail drawer.

## Install / 安装

```bash
git clone https://github.com/huruizhi/ray-editorial-report.git ~/.agents/skills/ray-editorial-report
```

## Use / 使用

```text
用 ray-editorial-report 优化这份 HTML 功能对比报告的排版和风格，去掉 AI 仪表盘感。
```

```text
Use ray-editorial-report to restyle this QA evaluation report with a non-destructive CSS theme layer.
```

## Repository structure / 仓库结构

```text
ray-editorial-report/
├── README.md
├── SKILL.md                      # Core editorial report guidelines and workflow
└── references/
    ├── design-tokens.css         # Reusable CSS tokens, three-line table, KPI, and print styles
    └── checklist.md              # Anti-AI-slop before/after audit checklist
```
