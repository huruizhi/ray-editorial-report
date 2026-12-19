# Ray Editorial Report

Design and restyle HTML comparison tables, performance benchmarks, QA matrices, and research reports in a consistent, restrained editorial / academic report style.

以克制、统一、专业的工程与研究报告风格设计和改造 HTML 功能对比表、性能测试报告、QA 测试总表与调研报告。

## What it is / 它解决什么问题

`ray-editorial-report` is an Agent Skill for turning AI-dashboard-looking HTML reports (teal accents, rounded cards, colored pill badges, decorative icons, inconsistent layout scales) into publication-grade engineering reports—while keeping all interactive features (search, filtering, detail drawers, CSV export, print layout) intact.

`ray-editorial-report` 面向功能对比矩阵、性能测试报告、QA 测试总表与技术调研报告。它在保留全部交互能力的前提下，彻底去除 AI 仪表盘感，并统一多份报告的版心宽度、标题字号、品牌刊头、对比数字着色与表格可读性。

## Design direction / 设计方向

- **Cross-report consistency**: locked page width (`max-width: 1360px`, up to `1480px` for ultra-wide tables), locked heading scale (`h1: clamp(28px, 2.4vw, 36px)`, `h2: 20px`), and standardized `22px` monochrome brand masthead.
- **Ink-first palette with meaningful comparison colors**: pure white ground (`#fff`) and charcoal ink (`#14161a`). Comparison numbers and diverging bars never stay flat black—subject wins use muted editorial green (`#1e6b45`), losses/gaps/P0 use deep brick red (`#b3261e`), unstable/pending metrics use amber (`#8a5300`), and baselines stay muted gray (`#6a6f77`).
- **Two weights, serif headings**: Songti / Noto Serif headings and KPI numbers paired with system sans body and tabular monospace codes, strictly using `400` and `600` weights.
- **Three-line tables with subtle zebra striping**: academic rules over cards, paired with ultra-subtle warm off-white alternating rows (`#f8f8f7`) to prevent eye fatigue when scanning wide tables.
- **Conclusion first**: monochrome masthead → metadata strip → Executive Summary + 2×2 serif KPIs → overview matrix → three-line table → clean detail drawer.

## Install / 安装

```bash
git clone https://github.com/huruizhi/ray-editorial-report.git ~/.agents/skills/ray-editorial-report
```

## Use / 使用

```text
用 ray-editorial-report 优化这份 HTML 对比/性能测试报告的排版和风格，统一版心、标题、Logo、对比数字着色与隔行斑马纹。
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
    ├── design-tokens.css         # Unified tokens, comparison colors, zebra striping, three-line table & print styles
    └── checklist.md              # Cross-report consistency & anti-AI-slop audit checklist
```
