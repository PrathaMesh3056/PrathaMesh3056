<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.png">
  <img src="assets/banner-light.png" width="100%" alt="Prathamesh Patil — AI Systems and LLM Security Engineer">
</picture>

<h3>I build $\color{#3fb950}\textsf{\textbf{agentic AI}}$ systems — then try to $\color{#3fb950}\textsf{\textbf{break}}$ them.</h3>

<p>
  <a href="https://github.com/PrathaMesh3056/AgentScan-Website">
    <img src="https://img.shields.io/badge/AgentScan-Early_Access-2ea043?style=flat-square&labelColor=0d1117" alt="AgentScan Early Access" />
  </a>
  <a href="https://www.linkedin.com/in/prathameshpatildev">
    <img src="https://img.shields.io/badge/LinkedIn-prathameshpatildev-21262d?style=flat-square&labelColor=0d1117" alt="LinkedIn" />
  </a>
  <a href="mailto:prathameshpatil300804@gmail.com">
    <img src="https://img.shields.io/badge/Email-Contact-21262d?style=flat-square&labelColor=0d1117&logo=gmail&logoColor=3fb950" alt="Email Prathamesh Patil" />
  </a>
  <img src="https://img.shields.io/badge/Focus-Agentic_AI_%26_LLM_Security-2ea043?style=flat-square&labelColor=0d1117" alt="Focus: Agentic AI and LLM Security" />
</p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/neofetch-dark.png">
  <img src="assets/neofetch-light.png" width="100%" alt="Neofetch profile card for Prathamesh Patil: AI Engineer and LLM Security Researcher based in Mumbai, India, focusing on agentic AI, RLHF, and AgentScan">
</picture>

## Flagship & Selected Projects

<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/agentscan-logo-dark.svg">
    <img src="assets/agentscan-logo.svg" width="22" height="22" alt="AgentScan logo" align="absmiddle">
  </picture>
  &nbsp;<strong>AgentScan</strong> — Red-teaming platform for AI agents mapped to the OWASP LLM Top 10. Maps an agent's attack surface, fires prompt-injection and MCP exploits, and outputs reproducible SARIF evidence.<br>
  → <a href="https://github.com/PrathaMesh3056/AgentScan-Website">Website</a> · <a href="https://github.com/PrathaMesh3056/AgentScan">Repository</a>
</p>

```text
# prathamesh@github:~$ tree ~/projects/AgentScan
AgentScan/
├── attack-engine/   # async ABC attack modules
├── mcp-guard/       # Model Context Protocol proxy
├── sandbox/         # isolated container runtime
├── sentinel/        # threat scoring + SARIF reports
└── ci-pipeline/     # GitHub Actions red-team loop
```

| Project | Description | Stack |
| :--- | :--- | :--- |
| [**Sentinel-Agent**](https://github.com/PrathaMesh3056/Sentinel-Agent) | Autonomous AI security monitoring and analysis agent | `Python` `LLMs` |
| **Authorization** *(private)* | Access control and permission-boundary tooling for software and agent workflows | `Python` `Security` |
| [**The-Vocal-Portfolio**](https://github.com/PrathaMesh3056/The-Vocal-Portfolio) | Voice-directed interactive developer portfolio | `JavaScript` |
| [**NewZ**](https://github.com/PrathaMesh3056/NewZ) | AI-powered news aggregation and summarization app | `JavaScript` `LLMs` |

## Experience

```bash
# prathamesh@github:~$ cat ~/.bash_history | grep -i work

# Jan 2026 → Apr 2026 · Ethara AI · LLM Post-Training Intern · Remote
# ────────────────────────────────────────────────────────────────────
python -m evals.run --suite instruction-following,function-calling,reasoning
python -m rlhf.annotate --focus reasoning-quality,safety
python -m redteam.run --attacks prompt-injection,jailbreak,adversarial
vim docs/eval-rubrics.md
# → authored eval rubrics, RLHF preference data, and adversarial test suites

# Jul 2025 → Sep 2025 · MKCL · Software Developer Intern
# ────────────────────────────────────────────────────────────────────
npm run build && npm run lint
uvicorn app.main:app --reload
docker compose up -d
nginx -t && systemctl reload nginx
# → shipped production React + FastAPI behind Nginx with less manual overhead
```

## Stack

```toml
# prathamesh@github:~$ cat ~/.stack
[ai]
languages = ["Python", "TypeScript", "Bash"]
llm       = ["LangChain", "OpenAI", "HuggingFace", "Pydantic", "MCP"]
security  = ["OWASP LLM Top 10", "Prompt Injection", "Red-Teaming", "RLHF / Evals"]

[build]
backend   = ["FastAPI", "PostgreSQL", "Redis", "Nginx"]
frontend  = ["React", "Vite"]
devops    = ["Docker", "GitHub Actions", "pytest", "YAML"]
```

## Interactive Shell

<details>
<summary><code>prathamesh@github:~$ htop</code> — active research &amp; engineering queue</summary>

```text
CPU[###################-------] 71%   Tasks: 6 · 4 running
MEM[######################----] 86%   Load:  high

PID  PROCESS                     STATE    NOTE
────────────────────────────────────────────────────────────────────
001  agentscan-redteam-platform  running  SaaS + MCP attack coverage
002  mcp-attack-surface-enum     running  tool → identity → agent paths
003  ebpf-ai-sandboxing          running  kernel-level isolation
004  continuous-redteam-cicd     running  red-team on every push
005  multimodal-llm-adversarial  loading  image + audio attack paths
006  mixture-of-experts-research queued   routing + sparse activation
```

</details>

<details>
<summary><code>prathamesh@github:~$ cat ~/.education</code> — academic background</summary>

```text
┌─[ education ]────────────────────────────────────────────┐
  SSBT College of Engineering
  B.E. Computer Science · Aug 2022 → Aug 2026
  GPA  8.50 / 10.0   [#################---]  85%
└──────────────────────────────────────────────────────────┘
```

</details>

<details>
<summary><code>prathamesh@github:~$ man prathamesh</code> — full manual &amp; collaboration notes</summary>

```text
PRATHAMESH(1)              User Commands              PRATHAMESH(1)

SYNOPSIS
    prathamesh [--build agentic-ai] [--attack llm-systems]
               [--stack python fastapi react] [--base mumbai]

DESCRIPTION
    AI-focused software engineer building full-stack applications,
    agentic AI systems, and LLM evaluation/red-teaming pipelines.
    Creator of AgentScan, an adversarial testing platform for AI
    agents mapped to the OWASP LLM Top 10.

OPEN TO
    AI safety research · open-source tooling · select collaborations

EXIT STATUS
    0   successful collaboration
    1   coffee supply critically low
```

</details>

---

> *“The best way to defend AI systems is to attack them first.”*
>
> `prathamesh@github:~$` [email](mailto:prathameshpatil300804@gmail.com) · [linkedin](https://www.linkedin.com/in/prathameshpatildev) · [agentscan](https://github.com/PrathaMesh3056/AgentScan-Website) · `_`
