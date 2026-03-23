<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,12,19,24,30&height=180&section=header&text=HW1%20%E2%80%94%20Coding%20Assistant%20Onboarding&fontSize=36&fontAlignY=35&desc=BU.610.740%20%7C%20RongZe%20Gao%20%7C%20JHU%20MSAI&descSize=16&descAlignY=55&animation=fadeIn" width="100%"/>

[![GitHub](https://img.shields.io/badge/GitHub-zeron--G-181717?style=for-the-badge&logo=github)](https://github.com/zeron-G)
[![ANIMA](https://img.shields.io/badge/Project-ANIMA-6C63FF?style=for-the-badge&logo=data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0id2hpdGUiPjxwYXRoIGQ9Ik0xMiAyQzYuNDggMiAyIDYuNDggMiAxMnM0LjQ4IDEwIDEwIDEwIDEwLTQuNDggMTAtMTBTMTcuNTIgMiAxMiAyem0wIDE4Yy00LjQyIDAtOC0zLjU4LTgtOHMzLjU4LTggOC04IDggMy41OCA4IDgtMy41OCA4LTggNHoiLz48L3N2Zz4=)](https://github.com/zeron-G/anima)
[![Claude Code](https://img.shields.io/badge/Assistant-Claude%20Code%20Max-FF6B35?style=for-the-badge&logo=anthropic&logoColor=white)](https://claude.ai)
[![Codex](https://img.shields.io/badge/Assistant-Codex%20Pro-412991?style=for-the-badge&logo=openai&logoColor=white)](https://openai.com)

</div>

---

## About This Repository

This repository is my submission for **Homework 1: Coding Assistant Onboarding** in BU.610.740 at Johns Hopkins University. It demonstrates a complete workflow of using AI coding assistants ([Claude Code Max](https://claude.ai) & [Codex Pro](https://openai.com)) to generate a draft file, then manually editing it to add personal depth and technical specificity, all tracked through Git commits.

## Repository Structure

```
hw1-RongZeGao/
├── README.md              ← You are here
├── assistant_draft.md     ← AI-generated draft about me & autonomous AI agents
└── final_version.md       ← Manually edited version with personal revisions
```

## Workflow & Git Steps

| Step | Action | Command |
|:----:|--------|---------|
| 1 | Initialized local repo | `git init` |
| 2 | Created empty project files | `touch README.md assistant_draft.md final_version.md` |
| 3 | Committed initial setup | `git add . && git commit` |
| 4 | Used Claude Code Max to generate draft | Prompted assistant inside project folder |
| 5 | Committed assistant draft | `git add assistant_draft.md && git commit` |
| 6 | Copied draft → final, made manual edits | Edited in VS Code without assistant |
| 7 | Committed final version | `git add final_version.md && git commit` |
| 8 | Updated README & pushed | `git push -u origin master` |

## Commit History

```
5e62d05 Add manually edited final version with personal revisions
de76ffb Add assistant-generated draft with AI agent introduction
d0ad0e7 Initial repository setup with empty project files
```

## Coding Assistants Used

- **[Claude Code Max](https://claude.ai)** (Anthropic) — Primary assistant. Used to generate the initial `assistant_draft.md` with structured content about my background and research interests. Claude excelled at producing well-organized markdown with accurate technical details about my ANIMA project.

- **[Codex Pro](https://openai.com)** (OpenAI) — Secondary assistant. Available for code generation and review tasks throughout the course.

## Walkthrough Video

> **[VIDEO_LINK_HERE]** *(unlisted YouTube — to be added)*

---

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,12,19,24,30&height=100&section=footer" width="100%"/>

</div>
