<p align="center">
  <h1 align="center">🖥️ Awesome Computer Use</h1>
  <p align="center">
    <em>A curated list of research papers, frameworks, benchmarks, datasets, and tools for AI agents that can use computers.</em>
  </p>
  <p align="center">
    <a href="https://awesome.re"><img src="https://awesome.re/badge.svg" alt="Awesome"></a>
    <img src="https://img.shields.io/badge/Last%20Updated-April%202026-green" alt="Last Updated">
    <a href="#contributing"><img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg" alt="PRs Welcome"></a>
  </p>
</p>

> **Computer Use Agents (CUAs)** are AI systems that can autonomously perceive, reason about, and interact with graphical user interfaces (GUIs) — clicking, typing, scrolling, and navigating digital environments to accomplish user-specified goals. This paradigm represents a fundamental shift from tool-calling APIs to universal computer interaction.

> 🤖 *This repository was curated and compiled with the assistance of [Accio Work](https://www.accio.com/work).*

---

## Table of Contents

- [Survey Papers](#survey-papers)
- [Research Papers](#research-papers)
  - [Text-Based Approaches](#text-based-approaches)
  - [Vision-Based Approaches](#vision-based-approaches)
  - [Hybrid / Multimodal Approaches](#hybrid--multimodal-approaches)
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

### Text-Based Approaches

Agents that primarily use structured text representations — DOM, accessibility tree (AXTree), HTML — to perceive and interact with GUIs.

| Paper | Venue / Date | Key Contribution |
|-------|-------------|--------------------|
| [Read More, Think More: Revisiting Observation Reduction for Web Agents](https://arxiv.org/abs/2604.01535) | Apr 2026 | Shows optimal representation depends on model capability — AXTree for smaller models, detailed HTML for stronger ones |
| [WebWorld: A Large-Scale World Model for Web Agent Training](https://arxiv.org/abs/2602.14721) | Feb 2026 | World model for DOM-based web environments enabling scalable agent training |
| [ColorBrowserAgent: An Intelligent GUI Agent for Complex Long-Horizon Web Automation](https://arxiv.org/abs/2601.07262) | Jan 2026 | Integrates human-centered guidance with AXTree-referenced visual grounding for complex web tasks |
| [Reinforcement Learning for Long-Horizon Interactive LLM Agents](https://arxiv.org/abs/2502.01600) | Feb 2025 | 32B agent outperforms OpenAI o1 by 9pp on AppWorld |
| [Explorer: Scaling Exploration-driven Web Trajectory Synthesis for Multimodal Web Agents](https://arxiv.org/abs/2502.11357) | Feb 2025 | Multi-agent pipeline for diverse web trajectory synthesis |

### Vision-Based Approaches

Agents that primarily use visual perception — screenshots, screen recordings, visual grounding — to interact with GUIs without relying on DOM/HTML/accessibility trees.

| Paper | Venue / Date | Key Contribution |
|-------|-------------|--------------------|
| [CUA-Suite: Massive Human-annotated Video Demonstrations for Computer-Use Agents](https://arxiv.org/abs/2603.24440) | Mar 2026 | Largest open video corpus for CUAs — UI-Vision benchmark + UI-Traj training data + GroundUI model. [Website](https://cua-suite.github.io/) |
| [GroundCUA: Grounding Computer Use Agents on Human Demonstrations](https://arxiv.org/abs/2511.07332) | Nov 2025 | First large-scale human-demonstrated desktop grounding dataset (56K screenshots, 3.56M UI elements). [Website](https://groundcua.github.io/) |
| [Towards GUI Agents: Vision-Language Diffusion Models for GUI Grounding](https://arxiv.org/abs/2603.26211) | CVPR 2026 | Adapts discrete diffusion models (LLaDA-V) for GUI element grounding and bounding-box prediction |
| [POINTS-GUI-G: GUI-Grounding Journey](https://arxiv.org/abs/2602.06391) | Feb 2026 | 8B GUI grounding model achieving SoTA on ScreenSpot-Pro and OSWorld-G (Tencent). [Code](https://github.com/Tencent/POINTS-GUI) |
| [GUI-AIMA: Aligning Intrinsic Multimodal Attention for GUI Grounding](https://arxiv.org/abs/2511.00810) | Mar 2026 | Coordinate-free attention-only framework for GUI visual grounding without task-specific modules |
| [GUI-Eyes: Tool-Augmented Perception for Visual Grounding in GUI Agents](https://ojs.aaai.org/index.php/AAAI/article/view/40175/44136) | AAAI 2026 | RL framework for active visual perception — agent learns to crop/zoom screenshots for better grounding |
| [GUI-Actor: Coordinate-Free Visual Grounding for GUI Agents](https://arxiv.org/abs/2506.03143) | NeurIPS 2025 | Attention-based visual grounding identifying target elements without generating coordinates (Microsoft). [Code](https://github.com/microsoft/GUI-Actor) |
| [Iris: Breaking GUI Complexity with Adaptive Focus and Self-Refining](https://arxiv.org/abs/2412.10342) | ICCV 2025 | Information-Sensitive Cropping (ISC) and self-refining for high-resolution GUI screenshots |
| [ShowUI: One Vision-Language-Action Model for GUI Visual Agent](https://arxiv.org/abs/2411.17465) | CVPR 2025 | Unified VLA model for GUI visual agents |
| [UI-TARS: Pioneering Automated GUI Interaction with Native Agents](https://arxiv.org/abs/2501.12326) | Jan 2025 | Native GUI agent with screenshot-only input. UI-TARS-1.5 released as open-source upgrade. [Code](https://github.com/bytedance/ui-tars) |
| [UGround: Navigating the Digital World as Humans Do](https://arxiv.org/abs/2410.05243) | ICLR 2025 Oral | Universal visual grounding — 10M elements from 1.3M screenshots. [Code](https://github.com/OSU-NLP-Group/UGround) |
| [Label-Free GUI Grounding via Confidence-guided Negative Reinforcement Learning](https://openreview.net/forum?id=Hghm8tVvbs) | 2025 | Grounding without explicit annotations |
| [MagicGUI-RMS: A Multi-Agent Reward Model System](https://arxiv.org/abs/2601.13060) | Jan 2026 | Multi-agent reward model for adaptive trajectory evaluation and corrective feedback |
| [SEAgent: Self-Evolving Computer Use Agent with Autonomous Learning from Experience](https://arxiv.org/abs/2508.04700) | Aug 2025 | Agents autonomously evolve by interacting with unfamiliar software via a vision-based loop. [Code](https://github.com/SunzeY/SEAgent) |

### Hybrid / Multimodal Approaches

Agents that combine text-based (DOM, AXTree) and vision-based (screenshots, visual grounding) modalities for GUI interaction.

| Paper | Venue / Date | Key Contribution |
|-------|-------------|--------------------|
| [ScaleCUA: Scaling Open-Source Computer Use Agents with Cross-Platform Data](https://arxiv.org/abs/2509.15221) | ICLR 2026 Oral | Cross-platform CUA (Windows/macOS/Ubuntu/Android/iOS/Web) with dual-loop data pipeline. [Code](https://github.com/OpenGVLab/ScaleCUA) |
| [Adaptive Vision-Language Model Routing for Computer Use Agents](https://arxiv.org/abs/2603.12823) | Mar 2026 | Dynamic routing between VLMs based on task complexity |
| [CODA: Coordinating the Cerebrum and Cerebellum for a Dual-Brain Computer Use Agent](https://arxiv.org/abs/2508.20096) | Aug 2025 | Dual-brain architecture — cerebrum for high-level planning, cerebellum for vision-based execution. [Code](https://github.com/OpenIXCLab/CODA) |
| [BTL-UI: Blink-Think-Link Reasoning Model for GUI Agent](https://arxiv.org/abs/2509.15566) | NeurIPS 2025 | Brain-inspired three-phase framework: fast visual scan → deep reasoning → precise action grounding |
| [DiMo-GUI: Advancing Test-time Scaling in GUI Grounding via Modality-Aware Visual Reasoning](https://arxiv.org/abs/2507.00008) | EMNLP 2025 | Training-free plug-and-play: routes simple UIs to AXTree, complex UIs to deep visual reasoning. [Code](https://github.com/vivo/DiMo-GUI) |
| [M2A: Multimodal Memory Agent with Dual-Layer Hybrid](https://arxiv.org/abs/2602.07624) | Feb 2026 | Dual-layer memory — semantic (text history) + visual (keyframe screenshots) for long-horizon tasks |
| [MGA: Memory-Driven GUI Agent for Observation-Centric Interaction](https://arxiv.org/abs/2510.24168) | Oct 2025 | Observation-first paradigm with temporal visual memory + textual AXTree state fusion |
| [CUA-Skill: Develop Skills for Computer Using Agent](https://arxiv.org/abs/2601.21123) | Feb 2026 | Encodes human computer-use knowledge into reusable, parameterized skills (Microsoft) |
| [OmegaUse: Building a General-Purpose GUI Agent for Autonomous Task Execution](https://arxiv.org/abs/2601.20380) | Jan 2026 | General-purpose GUI agent with OmegaUse-G variant optimized for AXTree-based structured grounding |
| [CoAct-1: Computer-using Multi-agent System with Coding Actions](https://arxiv.org/abs/2508.03923) | Feb 2026 | Multi-agent system combining GUI vision-control with programmatic code execution (Salesforce) |
| [GUI-Libra: Training Native GUI Agents to Reason and Act with Action-aware Supervision](https://arxiv.org/abs/2602.22190) | Feb 2026 | Action-aware SFT bridging reasoning and grounding, released with 81K GUI reasoning dataset |
| [TongUI: Internet-Scale Trajectories from Multimodal Web Tutorials for Generalized GUI Agents](https://arxiv.org/abs/2504.12679) | AAAI 2026 | Internet-scale web tutorial-to-trajectory synthesis. [Code](https://github.com/TongUI-agent/TongUI-agent) |
| [Computer-Use Agents as Judges for Generative User Interface](https://arxiv.org/abs/2511.15567) | Nov 2025 | AUI-Gym benchmark — CUAs as evaluators for GUI development |
| [LiteCUA: Computer as MCP Server for Computer-Use Agent on AIOS](https://arxiv.org/abs/2505.18829) | May 2025 | Lightweight CUA using Model Context Protocol for standardized environment interaction |

---

## Benchmarks & Evaluation

| Benchmark | Venue / Date | Scope | Key Metrics |
|-----------|-------------|-------|-------------|
| [GUIDE: Interpretable GUI Agent Evaluation via Hierarchical Diagnosis](https://arxiv.org/abs/2604.04399) | Apr 2026 | Decomposes trajectories into subtask segments for structured error diagnosis and corrective recommendations | Interpretable evaluation |
| [ClawBench: Can AI Agents Complete Everyday Online Tasks?](https://arxiv.org/abs/2604.08523) | Apr 2026 | Live-website agent benchmark — 153 everyday tasks (purchases, bookings, job applications, email) across 144 real production websites in 15 categories; safe end-to-end runs via a Chrome-extension + CDP layer that blocks only the final write request. [Code](https://github.com/TIGER-AI-Lab/ClawBench) · [Site](https://claw-bench.com/) | Live-site task success (best: Claude Sonnet 4.6, 33.3%) |
| [OS-Themis: A Scalable Critic Framework for Generalist GUI Rewards](https://arxiv.org/abs/2603.19191) | Mar 2026 | GUI reward models — trajectory verification via visual + textual milestones | RL training standard |
| [Vision2Web: A Hierarchical Benchmark for Visual Website Development](https://arxiv.org/abs/2603.26648) | Mar 2026 | Full-lifecycle website development from visual design to implementation | Hybrid VLM+agent verification |
| [GAL: GUI Agent Autonomy Levels](https://arxiv.org/abs/2602.11514) | Feb 2026 | Six-level framework quantifying GUI agent autonomy | Capability & risk grading |
| [D-GARA: A Dynamic Benchmarking Framework for GUI Agent Robustness in Real-World Anomalies](https://arxiv.org/abs/2511.16590) | AAAI 2026 | Android GUI agent robustness against real-world anomalies (permission dialogs, update prompts) | Robustness |
| [ProBench: Benchmarking GUI Agents with Accurate Process Information](https://arxiv.org/abs/2511.09157) | Nov 2025 | Mobile — 200+ tasks with full trajectory evaluation via "Process Provider" | Process-level accuracy |
| [RiOSWorld: Benchmarking the Risk of Multimodal Computer-Use Agents](https://arxiv.org/abs/2506.00618) | NeurIPS 2025 | 492 risky tasks across web, social media, OS, email, office. [Code](https://github.com/yjyddq/RiOSWorld) | Safety risk |
| [OS-Harm: A Benchmark for Measuring Safety of Computer Use Agents](https://arxiv.org/abs/2506.14866) | ICML 2025 | Safety benchmark on OSWorld — deliberate misuse & prompt injection | Safety |
| [WinSpot: A Windows GUI Grounding Benchmark](https://aclanthology.org/2025.acl-short.85/) | ACL 2025 | Windows desktop GUI grounding — NL instructions to (x,y) coordinates | Grounding accuracy |
| [WorldGUI](https://arxiv.org/abs/2502.08047) | Feb 2025 | 10 desktop + web apps with task instantiation | Interactive |
| [A3: Android Agent Arena](https://arxiv.org/abs/2501.01149) | Jan 2025 | 201 tasks across 21 apps. [Code](https://github.com/AndroidArenaAgent/AndroidArena) | Mobile |
| [ScreenSpot-Pro](https://github.com/likaixin2000/ScreenSpot-Pro-GUI-Grounding) | 2025 | Professional-level GUI element localization across platforms | Grounding |
| [WebTailBench](https://github.com/microsoft/fara) | 2025 | 609 multi-step tasks across 11 real-world task types (Microsoft Fara-7B) | Task diversity |

---

## Open-Source Projects

### Agent Frameworks

End-to-end agent systems for computer use.

| Project | Stars | Description |
|---------|-------|-------------|
| [UI-TARS Desktop](https://github.com/bytedance/ui-tars-desktop) | ![Stars](https://img.shields.io/github/stars/bytedance/ui-tars-desktop) | ByteDance's multimodal desktop agent — cross-platform OS control with browser + terminal |
| [UFO](https://github.com/microsoft/UFO) | ![Stars](https://img.shields.io/github/stars/microsoft/UFO) | Microsoft's UI-focused agent for Windows OS |
| [Browser Use](https://github.com/browser-use/browser-use) | ![Stars](https://img.shields.io/github/stars/browser-use/browser-use) | Leading open-source browser agent — 89.1% on WebVoyager |
| [Skyvern](https://github.com/skyvern-ai/skyvern) | ![Stars](https://img.shields.io/github/stars/skyvern-ai/skyvern) | Browser workflows with LLMs + vision + HTML |
| [Notte](https://github.com/nottelabs/notte) | ![Stars](https://img.shields.io/github/stars/nottelabs/notte) | Full-stack web AI agents — websites as navigable maps |
| [Stagehand](https://github.com/browserbase/stagehand) | ![Stars](https://img.shields.io/github/stars/browserbase/stagehand) | TypeScript SDK bridging Playwright and AI agents |
| [HyperAgent](https://github.com/hyperbrowserai/HyperAgent) | ![Stars](https://img.shields.io/github/stars/hyperbrowserai/HyperAgent) | Fast browser automation using accessibility trees (text-based, no screenshots) |
| [vnc-use](https://github.com/mayflower/vnc-use) | ![Stars](https://img.shields.io/github/stars/mayflower/vnc-use) | Vision-only desktop interaction via VNC using Gemini/Claude |
| [Lumen](https://github.com/omxyz/lumen) | ![Stars](https://img.shields.io/github/stars/omxyz/lumen) | Vision-first browser agent with self-healing deterministic replay |
| [OpenCUA](https://github.com/xlang-ai/OpenCUA) | ![Stars](https://img.shields.io/github/stars/xlang-ai/OpenCUA) | Large-scale desktop CUA trajectory dataset (22.6K tasks) and evaluation tool (xlang-ai) |
| [EvoCUA](https://github.com/meituan/EvoCUA) | ![Stars](https://img.shields.io/github/stars/meituan/EvoCUA) | Evolving CUA framework with vLLM support for high-performance inference (Meituan) |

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
| [AIO Sandbox](https://github.com/agent-infra/sandbox) | Docker-based environment combining Browser, Shell, File system, and MCP for agent testing |
| [DOMShell](https://github.com/apireno/DOMShell) | Exposes browser AXTree as a filesystem for AI agents to navigate and interact |

---

## Commercial Products & APIs

Major commercial computer use agent offerings (as of April 2026).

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
| [RedTeamCUA: Realistic Adversarial Testing of Computer-Use Agents](https://arxiv.org/abs/2505.21936) | Mar 2026 | Adversarial testing in persistent OS environments — cross-application security risks |
| [CaMeLs Can Use Computers Too: System-level Security for Computer Use Agents](https://arxiv.org/abs/2601.09923) | Jan 2026 | Prompt injection → credential theft, financial damage |
| [Measuring Harmfulness of Computer-Using Agents](https://openreview.net/forum?id=Esntu2V82P) | 2025 | 104 expert-written misuse tasks measuring agent propensity for harmful activities |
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
├── Perception Modality
│   ├── Text-Based
│   │   ├── DOM / HTML Parsing
│   │   ├── Accessibility Tree (AXTree)
│   │   └── Structured API (MCP, tool-use)
│   ├── Vision-Based
│   │   ├── Screenshot Understanding (OmniParser, GUI-Eyes)
│   │   ├── GUI Element Grounding (UGround, GroundCUA, POINTS-GUI-G)
│   │   ├── Video Understanding (CUA-Suite)
│   │   └── Active Perception (Iris, cropping/zooming)
│   └── Hybrid / Multimodal
│       ├── Adaptive Modality Routing (DiMo-GUI, AVR)
│       ├── Dual-Brain Architecture (CODA, BTL-UI)
│       └── Memory-Augmented Fusion (M2A, MGA)
├── Reasoning & Planning
│   ├── Chain-of-Action-Thought (CoAT)
│   ├── Tree Search (best-first, MCTS)
│   ├── World Model Simulation (WebWorld)
│   └── Multi-Agent Coordination (CoAct-1)
├── Action Execution
│   ├── Mouse & Keyboard Control
│   ├── Browser Automation (Playwright)
│   ├── API Calls (MCP, tool-use)
│   └── Code Actions (CoAct-1)
├── Learning
│   ├── Supervised (trajectory datasets)
│   ├── Reinforcement Learning (GUI-Eyes, GUI-Libra)
│   ├── Self-Improvement (SEAgent)
│   └── Skill Discovery (CUA-Skill)
├── Platforms
│   ├── Desktop (Windows, macOS, Linux)
│   ├── Web (Chrome, Firefox)
│   ├── Mobile (Android, iOS)
│   └── Cross-Platform (ScaleCUA)
└── Safety
    ├── Adversarial Testing (RedTeamCUA, RiOSWorld)
    ├── Prompt Injection Defense (CaMeLs, WASP)
    ├── Autonomy Measurement (GAL)
    └── Action Verification & Sandboxing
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

<p
