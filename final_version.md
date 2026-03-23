<div align="center">

# Autonomous AI Systems & The Future of Digital Life

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&pause=1000&color=6C63FF&center=true&vCenter=true&random=false&width=500&lines=Builder+of+ANIMA+%E2%80%94+AI+that+lives.;Full-stack+engineer+%7C+JHU+MSAI+student.;Exploring+the+boundary+of+AI+autonomy." alt="Typing SVG" />

</div>

---

## About Me

Hi, I'm **RongZe Gao** ([@zeron-G](https://github.com/zeron-G)), a Master's student in Artificial Intelligence at **Johns Hopkins University**. Before grad school, I spent years as a full-stack engineer shipping production systems in Python, Rust, and Vue — which is exactly what led me to build [**ANIMA**](https://github.com/zeron-G/anima). ANIMA isn't a chatbot; it's an autonomous AI life system with a heartbeat engine, a 4-dimensional emotional state, persistent memory (SQLite + ChromaDB), and a code evolution pipeline that lets it patch and redeploy itself. I built it because I wanted to explore what happens when you treat AI not as a tool that waits for instructions, but as an entity that has its own rhythm and growth.

## The Problem Area I Care About: Autonomous AI Agents

I'm focused on **autonomous AI agent systems** — AI that perceives its environment, maintains a persistent identity, and takes meaningful action without being explicitly told to. Most AI today is stateless and reactive. The shift I care about is toward agents that run continuously, accumulate experience, and improve over time. In ANIMA, this plays out through a three-tier heartbeat (script/30s, LLM/10min, main/30min), a 4-layer personality system where Layer 0 is immutable identity and Layer 3 is runtime style adaptation, and an evolution engine that proposes code changes through a 6-layer sandbox before deploying them. The hard problems here aren't just about LLM capability — they're about governance, safety, and identity persistence across thousands of interactions.

## 3 Ways Generative AI Can Transform Autonomous Agent Systems

- **Self-Evolving Code Architecture** — Generative AI enables agents to analyze their own performance, identify bugs, write patches, test them in isolation, and deploy improvements autonomously. In ANIMA, this is implemented through a proposal-test-deploy pipeline with rollback safety. The key challenge I've encountered is balancing evolution speed with stability — consecutive failures need cooldown mechanisms to prevent cascading breakage.

- **Dynamic Personality & Emotional Modeling** — LLMs can power personality layers that grow through interaction. ANIMA uses a SoulContainer with drift scoring to keep responses consistent with the agent's established identity, while still allowing gradual personality evolution. This is more nuanced than simple prompt engineering — it requires tracking emotional state across sessions and letting the agent's communication style develop organically.

- **Intelligent Multi-Modal Perception & Embodiment** — Generative AI can synthesize text, images, voice, and structured data to give agents genuine situational awareness. ANIMA combines this with a VRM 3D avatar (72 expressions, 53 bones), Qwen3-TTS for voice synthesis, and viseme-based lip sync. The result is an AI that doesn't just understand you — it feels present in the conversation.

---

<details>
<summary><strong>Manual Edit Notes</strong></summary>

### What I changed

1. **Revised the "About Me" paragraph for clarity and authenticity.** The assistant's version said I had "deep experience across Python, Rust, Vue, and distributed systems" — which is true but reads like a resume bullet. I rewrote it to explain *why* I built ANIMA and what motivated the project, making it more personal and less like a LinkedIn summary.

2. **Added specific technical details from my own experience.** In the "Problem Area" section, I added concrete details about ANIMA's three-tier heartbeat timing (30s/10min/30min), the 4-layer personality architecture, and the governance challenges — things that only I would know from actually building the system. I also added the insight that the hard problems are about governance and safety, not just LLM capability.

3. **Rewrote the third bullet point.** The assistant's original version — *"Generative AI can process and synthesize information from text, images, voice, and structured data simultaneously, enabling autonomous agents to understand context at a much deeper level"* — was too generic and could describe any AI system. I replaced it with specific implementation details from ANIMA (VRM avatar specs, Qwen3-TTS, viseme lip sync) and reframed the point around embodiment rather than just perception.

### Why I changed it

The assistant produced a solid structural draft but leaned too heavily on general AI industry language. My edits grounded everything in the actual technical decisions and trade-offs I've faced while building ANIMA. The goal was to make the document sound like it was written by someone who has built these systems, not just read about them.

### One thing the assistant wrote that I didn't keep

The phrase *"representing my vision of what AI can become when designed as a living entity rather than a static tool"* in the original About Me section. It's the kind of grand statement that sounds impressive but doesn't actually say anything concrete. I replaced it with a specific explanation of ANIMA's architecture and my motivation for building it.

</details>
