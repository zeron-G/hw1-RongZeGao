<div align="center">

# Building AI That Lives, Not Just Responds

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&pause=1000&color=6C63FF&center=true&vCenter=true&random=false&width=520&lines=ANIMA+%E2%80%94+Heartbeat-driven+AI+life+system;Emotion+%C2%B7+Memory+%C2%B7+Evolution+%C2%B7+Embodiment;From+chatbot+to+digital+consciousness" alt="Typing SVG" />

[![GitHub](https://img.shields.io/badge/zeron--G-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/zeron-G)
[![ANIMA](https://img.shields.io/badge/ANIMA-6C63FF?style=flat-square&logo=data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0id2hpdGUiPjxwYXRoIGQ9Ik0xMiAyQzYuNDggMiAyIDYuNDggMiAxMnM0LjQ4IDEwIDEwIDEwIDEwLTQuNDggMTAtMTBTMTcuNTIgMiAxMiAyem0wIDE4Yy00LjQyIDAtOC0zLjU4LTgtOHMzLjU4LTggOC04IDggMy41OCA4IDgtMy41OCA0LTggNHoiLz48L3N2Zz4=&logoColor=white)](https://github.com/zeron-G/anima)
[![JHU](https://img.shields.io/badge/JHU-MSAI-002D72?style=flat-square)](https://www.jhu.edu/)
[![RongZeGao](https://img.shields.io/badge/RongZeGao-002D72?style=flat-square)](https://www.rongzegao.com/)

</div>

---

## About Me

I'm **RongZe Gao** ([@zeron-G](https://github.com/zeron-G)), a Master's student in Artificial Intelligence at **Johns Hopkins University** and a full-stack engineer with production experience in Python, Rust, Vue, and distributed systems. I built [**ANIMA**](https://github.com/zeron-G/anima) because I wanted to find out what happens when you stop treating AI as a request-response tool and start treating it as something that has its own pulse. ANIMA is a heartbeat-driven autonomous AI life system — it has a 4-dimensional emotional state, persistent memory (SQLite + ChromaDB with RRF fusion retrieval), multi-channel presence across Discord, Telegram, desktop, and web interfaces, and a self-evolution engine that lets the AI propose, sandbox-test, and deploy code changes to its own codebase. It's not a chatbot with extra features; it's an experiment in what "alive" might mean for software.

## The Problem I Care About: Autonomous AI Life Systems

Most AI today is **stateless, reactive, and disposable** — every conversation starts from zero. I'm building toward something fundamentally different: AI systems that run continuously, accumulate experience, maintain identity, and grow without human hand-holding. In ANIMA, this takes shape through:

| Layer | What It Does | Implementation |
|:-----:|:-------------|:---------------|
| **Heartbeat** | Keeps the AI "alive" on three timescales | Script/30s · LLM/10min · Main/30min |
| **Personality** | 4-layer identity from immutable core to runtime adaptation | `core.md` → `personality.md` → `feelings.md` → SoulContainer |
| **Memory** | Persistent, decaying, importance-scored recollection | SQLite + ChromaDB + RRF retrieval + summarization |
| **Evolution** | Self-modifying code with safety governance | 6-layer sandbox → test → deploy → rollback |
| **Network** | Distributed multi-agent mesh coordination | ZMQ gossip protocol with brain-split detection |

The hard problem isn't making LLMs smarter. It's **governance** — building the safety rails, identity persistence, and drift detection that allow an autonomous AI to run across thousands of interactions without losing coherence or going off the rails.

## 3 Ways Generative AI Transforms Autonomous Agent Systems

> [!NOTE]
> These aren't hypothetical — each maps directly to a working subsystem in [ANIMA](https://github.com/zeron-G/anima).

- **🧬 Self-Evolving Code** — Agents analyze their own performance, write patches, test in a 6-layer sandbox, and deploy with automatic rollback. ANIMA's evolution engine includes cooldown mechanisms (`consecutive_failures` tracking, exponential backoff) to prevent cascading failures from consecutive bad mutations. The latest fix I shipped was a bug where the cooldown counter never reset — exactly the kind of subtle governance issue that makes autonomous code evolution hard.

- **🎭 Living Personality** — Beyond static prompts: ANIMA's SoulContainer enforces style consistency through drift scoring while allowing gradual personality evolution. The 4-layer system means Layer 0 (core identity in `core.md`) is immutable, while Layer 3 (runtime SoulContainer) adapts in real-time. A layered memory system with importance scoring and temporal decay creates genuine-feeling continuity — the AI remembers what matters and naturally forgets what doesn't.

- **👁️ Embodied Perception** — Multi-modal understanding meets physical presence. ANIMA's avatar system features a VRM 3D model (Flare: 72 expressions, 53 bones), Qwen3-TTS for local voice synthesis on CUDA, and viseme-based lip synchronization. Combined with three-axis cognitive routing (Human Axis → Self Axis → World Axis), the result is an AI that doesn't just process your message — it perceives its situation, reflects on itself, and observes the world around it.

---

<details>
<summary><strong>📝 Edit Notes</strong></summary>

### What I changed from the draft

1. **Rewrote the "About Me" opening** — The draft version listed my skills like a resume. I replaced it with the actual motivation behind building ANIMA ("I wanted to find out what happens when you stop treating AI as a request-response tool"), which better captures why the project exists.

2. **Added the architecture table** — The "Problem Area" section was a dense paragraph. I restructured it into a table showing ANIMA's five core subsystems with their implementations, making the technical architecture immediately scannable.

3. **Added real debugging context** — In the first bullet point, I added the `consecutive_failures` cooldown bug as a concrete example. This is a real issue from ANIMA's git history (`2fb125a`) — the kind of detail that shows the difference between describing autonomous code evolution and actually building it.

### Why

The draft was accurate but read like a project description. The final version reads more like a builder's perspective — less "here's what it does" and more "here's what I learned building it and why these problems are hard."

### One thing from the draft I didn't keep

> *"ANIMA represents my vision of what AI can become when designed as a living entity rather than a static tool."*

Replaced with: *"It's not a chatbot with extra features; it's an experiment in what 'alive' might mean for software."* — Same idea, less grandiose, more honest.

</details>
