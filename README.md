<p align="center">
  <h1 align="center">🖥️ Awesome Computer Use</h1>
  <p align="center">
    <em>A curated list of research papers, frameworks, benchmarks, datasets, and tools for AI agents that can use computers.</em>
  </p>
  <p align="center">
    <a href="https://awesome.re"><img src="https://awesome.re/badge.svg" alt="Awesome"></a>
    <img src="https://img.shields.io/badge/Last%20Updated-March%202026-green" alt="Last Updated">
    <a href="#contributing"><img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg" alt="PRs Welcome"></a>
  </p>
</p>

> **Computer Use Agents (CUAs)** are AI systems that can autonomously perceive, reason about, and interact with graphical user interfaces (GUIs) — clicking, typing, scrolling, and navigating digital environments to accomplish user-specified goals. This paradigm represents a fundamental shift from tool-calling APIs to universal computer interaction.

> 🤖 *This repository was curated and compiled with the assistance of [Accio Work](https://www.accio.com/work).*

---

## Table of Contents

- [Survey Papers](#survey-papers)
- [Research Papers](#research-papers)
  - [Foundational Models & Architectures](#foundational-models--architectures)
  - [GUI Grounding & Perception](#gui-grounding--perception)
  - [RL, Planning & Data Synthesis](#rl-planning--data-synthesis)
- [Benchmarks & Evaluation](#benchmarks--evaluation)
- [Open-Source Projects](#open-source-projects)
  - [Agent Frameworks](#agent-frameworks)
  - [UI Grounding Models](#ui-grounding-models)
  - [Environment & Sandbox](#environment--sandbox)
- [Commercial Products & APIs](#commercial-products--apis)
- [Safety & Security](#safety--security)
- [Articles & Blog Posts](#articles--blog-posts)
- [Contributing](#contributing)

---

## Survey Papers

| Paper | Venue / Date | Highlights |
|-------|-------------|------------|
| [A Comprehensive Survey of Agents for Computer Use: Foundations, Challenges, and Future Directions](https://arxiv.org/abs/2501.16150) | Jan 2025 | Taxonomy of 87 ACUs and 33 datasets from environment, interaction, and agent perspectives |
| [Awesome-GUI-Agents](https://github.com/ZJU-REAL/Awesome-GUI-Agents) | Ongoing | Community-maintained paper list with NeurIPS 2025 & AAAI 2026 coverage |

## Research Papers

### Foundational Models & Architectures

| Paper | Venue / Date | Key Contribution |
|-------|-------------|-----------------|
| [ScaleCUA: Scaling Open-Source Computer Use Agents with Cross-Platform Data](https://arxiv.org/abs/2509.15221) | ICLR 2026 Oral | Cross-platform CUA (Windows/macOS/Ubuntu/Android/iOS/Web) with dual-loop data pipeline. [Code](https://github.com/OpenGVLab/ScaleCUA) |
| [CUA-Suite: Massive Human-annotated Video Demonstrations for Computer-Use Agents](https://arxiv.org/abs/2603.24440) | Mar 2026 | Largest open video corpus for CUAs — UI-Vision benchmark + UI-Traj training data + GroundUI model. [Website](https://cua-suite.github.io/) |
| [CUA-Skill: Develop Skills for Computer Using Agent](https://arxiv.org/abs/2601.21123) | Feb 2026 | Encodes human computer-use knowledge into reusable, parameterized skills (Microsoft) |
| [Adaptive Vision-Language Model Routing for Computer Use Agents](https://arxiv.org/abs/2603.12823) | Mar 2026 | Dynamic routing between VLMs based on task complexity |
| [UI-TARS: Pioneering Automated GUI Interaction with Native Agents](https://arxiv.org/abs/2501.12326) | Jan 2025 | Native GUI agent with screenshot-only input. UI-TARS-1.5 released as open-source upgrade. [Code](https://github.com/bytedance/ui-tars) |

### GUI Grounding & Perception

| Paper | Venue / Date | Key Contribution |
|-------|-------------|-----------------|
| [GroundCUA: Grounding Computer Use Agents on Human Demonstrations](https://arxiv.org/abs/2511.07332) | Nov 2025 | First large-scale human-demonstrated desktop grounding dataset (56K screenshots, 3.56M UI elements, 700K instructions). [Website](https://groundcua.github.io/) |
| [ShowUI: One Vision-Language-Action Model for GUI Visual Agent](https://arxiv.org/abs/2411.17465) | CVPR 2025 | Unified VLA model for GUI visual agents |
| [TongUI: Internet-Scale Trajectories from Multimodal Web Tutorials for Generalized GUI Agents](https://arxiv.org/abs/2504.12679) | AAAI 2026 | Internet-scale web tutorial-to-trajectory synthesis. [Code](https://github.com/TongUI-agent/TongUI-agent) |
| [UGround: Navigating the Digital World as Humans Do](https://arxiv.org/abs/2410.05243) | ICLR 2025 Oral | Universal visual grounding — 10M elements from 1.3M screenshots. [Code](https://github.com/OSU-NLP-Group/UGround) |
| [Label-Free GUI Grounding via Confidence-guided Negative Reinforcement Learning](https://openreview.net/forum?id=Hghm8tVvbs) | 2025 | Grounding without explicit annotations |
| [Computer-Use Agents as Judges for Generative User Interface](https://arxiv.org/abs/2511.15567) | Nov 2025 | AUI-Gym benchmark — CUAs as evaluators for GUI development |

### RL, Planning & Data Synthesis

| Paper | Venue / Date | Key Contribution |
|-------|-------------|-----------------|
| [Reinforcement Learning for Long-Horizon Interactive LLM Agents](https://arxiv.org/abs/2502.01600) | Feb 2025 | 32B agent outperforms OpenAI o1 by 9pp on AppWorld |
| [Explorer: Scaling Exploration-driven Web Trajectory Synthesis for Multimodal Web Agents](https://arxiv.org/abs/2502.11357) | Feb 2025 | Multi-agent pipeline for diverse web trajectory synthesis |

---

## Benchmarks & Evaluation

| Benchmark | Venue / Date | Scope | Key Metrics |
|-----------|-------------|-------|-------------|
| [WorldGUI](https://arxiv.org/abs/2502.08047) | Feb 2025 | 10 desktop + web apps with task instantiation | Interactive benchmark |
| [A3: Android Agent Arena](https://arxiv.org/abs/2501.01149) | Jan 2025 | 201 tasks across 21 apps | [Code](https://github.com/AndroidArenaAgent/AndroidArena) |
| [ScreenSpot-Pro](https://github.com/likaixin2000/ScreenSpot-Pro-GUI-Grounding) | 2025 | Professional-level GUI element localization across platforms |

---

## Open-Source Projects

### Agent Frameworks

End-to-end agent systems for computer use.

| Project | Stars | Description |
|---------|-------|-------------|
| [Agent TARS](https://github.com/bytedance/agent-tars) | ![Stars](https://img.shields.io/github/stars/bytedance/agent-tars) | ByteDance's multimodal AI agent stack (browser + desktop + terminal) |
| [UFO](https://github.com/microsoft/UFO) | ![Stars](https://img.shields.io/github/stars/microsoft/UFO) | Microsoft's UI-focused agent for Windows OS |
| [Browser Use](https://github.com/browser-use/browser-use) | ![Stars](https://img.shields.io/github/stars/browser-use/browser-use) | Leading open-source browser agent — 89.1% on WebVoyager |
| [Skyvern](https://github.com/skyvern-ai/skyvern) | ![Stars](https://img.shields.io/github/stars/skyvern-ai/skyvern) | Browser workflows with LLMs + vision + HTML |
| [Notte](https://github.com/nottelabs/notte) | ![Stars](https://img.shields.io/github/stars/nottelabs/notte) | Full-stack web AI agents — websites as navigable maps |
| [Stagehand](https://github.com/browserbase/stagehand) | ![Stars](https://img.shields.io/github/stars/browserbase/stagehand) | TypeScript SDK bridging Playwright and AI agents |

### UI Grounding Models

Pre-trained models for locating and understanding UI elements.

| Model | Parameters | Description |
|-------|-----------|-------------|
| [OmniParser](https://github.com/microsoft/OmniParser) | Various | General screen parsing tool by Microsoft — converts UI screenshots to structured format |
| [AskUI/PTA-1](https://huggingface.co/AskUI/PTA-1) | 270M | Lightweight Florence-2-based model — outperforms larger models in GUI text/element localization |

### Environment & Sandbox

Secure execution environments for testing and deploying computer use agents.

| Project | Description |
|---------|-------------|
| [Cua](https://github.com/trycua) | macOS/Linux sandbox on Apple Silicon |
| [E2B Desktop Sandbox](https://github.com/e2b-dev/desktop) | Secure desktop environment for agent testing |

---

## Commercial Products & APIs

Major commercial computer use agent offerings (as of March 2026).

| Product | Provider | Status | Description |
|---------|----------|--------|-------------|
| [Claude Computer Use](https://www.anthropic.com/news/3-5-models-and-computer-use) | Anthropic | GA | Full desktop + browser control via Claude 3.5/4 Sonnet/Opus |
| [Operator (CUA)](https://openai.com/index/introducing-operator/) | OpenAI | GA | GPT-4o-based Computer-Using Agent. Available via API |
| [Gemini Computer Use / Project Mariner](https://deepmind.google/models/project-mariner/) | Google | API Available | Gemini 2.5-based browser/computer control via API |
| [UiPath Screen Agent](https://www.uipath.com/newsroom/uipath-screenagent-osworld-benchmark-top-ranking) | UiPath | Commercial | Top OSWorld ranking |
| [MulTion](https://www.multion.ai/) | MulTion | Commercial | Web task completion agent |
| [Runner H](https://www.hcompany.ai/) | H Company | Commercial | 67% on WebVoyager |

---

## Safety & Security

| Paper | Date | Focus |
|-------|------|-------|
| [CaMeLs Can Use Computers Too: System-level Security for Computer Use Agents](https://arxiv.org/abs/2601.09923) | Jan 2026 | Prompt injection → credential theft, financial damage |
| [Computer-Use Agent Frameworks Can Expose Realistic Attack Surfaces](https://openreview.net/forum?id=whqkAw5M7q) | 2025 | MITRE ATT&CK-aligned CUA security benchmark |
| [Measuring AI Agent Autonomy in Practice](https://www.anthropic.com/research/measuring-agent-autonomy) | Feb 2026 | Anthropic's framework for measuring autonomy risk |

---

## Articles & Blog Posts

| Title | Author / Source | Date |
|-------|----------------|------|
| [Agentic Computer Use: Ultimate Deep Guide 2026](https://o-mega.ai/articles/agentic-computer-use-the-ultimate-deep-guide-2026) | O-mega.ai | Dec 2025 |
| [The Computer Use AI Agent War of 2026](https://coasty.ai/blog/computer-use-ai-agent-news-2026) | Coasty | Mar 2026 |
| [NeurIPS 2025: 45 Computer-Use Agent Papers](https://cua.ai/blog/neurips-2025-cua-papers) | Cua | Nov 2025 |
| [Code Execution with MCP: Building More Efficient AI Agents](https://www.anthropic.com/engineering/code-execution-with-mcp) | Anthropic | Nov 2025 |

---

## Taxonomy

```
Computer Use Agent
├── Perception
│   ├── Screenshot Understanding (OmniParser)
│   ├── GUI Element Grounding (UGround, GroundCUA)
│   ├── Accessibility Tree Parsing (a11y-based approaches)
│   └── Video Understanding (CUA-Suite)
├── Reasoning & Planning
│   ├── Chain-of-Action-Thought (CoAT)
│   ├── Tree Search (best-first, MCTS)
│   └── World Model Simulation
├── Action Execution
│   ├── Mouse & Keyboard Control
│   ├── Browser Automation (Playwright)
│   ├── API Calls (MCP, tool-use)
│   └── Hybrid (DOM + Vision)
├── Learning
│   ├── Supervised (trajectory datasets)
│   ├── Reinforcement Learning
│   ├── Self-Improvement
│   └── Skill Discovery (CUA-Skill)
├── Platforms
│   ├── Desktop (Windows, macOS, Linux)
│   ├── Web (Chrome, Firefox)
│   ├── Mobile (Android, iOS)
│   └── Cross-Platform (ScaleCUA)
└── Safety
    ├── Prompt Injection Defense
    ├── Action Sandboxing
    ├── Autonomy Measurement
    └── Privacy Protection
```

---

## Contributing

Contributions are welcome and encouraged! To contribute:

1. **Fork** this repository
2. **Create** a new branch: `git checkout -b add-resource`
3. **Add** your resource following the existing format
4. **Submit** a pull request with a clear description

### Guidelines

- Ensure links are valid and point to official sources
- Include paper links (arXiv preferred), code repositories, and project websites when available
- Add a brief description highlighting the key contribution
- Place entries in the appropriate category and maintain chronological order (newest first within each section)
- For papers, include venue/date information

---

<p align="center">
  <em>Maintained by <a href="https://github.com/TianyuanYang">@TianyuanYang</a> — Last updated: March 2026</em>
  <br>
  <em>Curated with the assistance of <a href="https://www.accio.com/work">Accio Work</a></em>
</p>
