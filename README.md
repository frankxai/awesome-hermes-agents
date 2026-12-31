<p align="center">
  <img src="assets/readme/hero.webp" width="100%" alt="Five small white robots of different builds standing in a row">
</p>

<h1 align="center">Awesome Hermes Agents</h1>

<p align="center">
  <strong>A curated list of the best Hermes Agent resources from across the web — runtimes, UIs, skills, plugins, memory, multi-agent tools, deploy packs, and operator guides.</strong>
</p>

<p align="center">
  <a href="https://awesome.re"><img src="https://awesome.re/badge.svg" alt="Awesome"></a>
  <a href="https://github.com/frankxai/awesome-hermes-agents/actions/workflows/link-checker.yml"><img src="https://github.com/frankxai/awesome-hermes-agents/actions/workflows/link-checker.yml/badge.svg" alt="Link Check"></a>
  <a href="https://github.com/NousResearch/hermes-agent"><img src="https://img.shields.io/github/stars/NousResearch/hermes-agent?style=flat&label=hermes-agent" alt="Hermes Agent stars"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue.svg" alt="MIT License"></a>
</p>

<p align="center">
  <a href="#contents">Contents</a> ·
  <a href="#official">Official</a> ·
  <a href="#skills--plugins">Skills</a> ·
  <a href="#uis--workspaces">UIs</a> ·
  <a href="#memory--context">Memory</a> ·
  <a href="#tools--ops">Tools</a> ·
  <a href="#multi-agent--swarms">Swarms</a> ·
  <a href="#operator-playbooks-this-repo">Operator docs</a>
</p>

---

> Independent curation by FrankX / Starlight. **Not** an official Nous Research repo.  
> Behavior SSOT: [hermes-agent docs](https://hermes-agent.nousresearch.com/docs/) · [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)

**What this list is:** classic [awesome](https://awesome.re) style — high-signal projects **from the whole ecosystem**, not a funnel into our own products.

**Split with the skills list**

| List | Focus |
| --- | --- |
| **This repo** | Agents, UIs, tools, memory, multi-agent, deploy, operator patterns |
| **[awesome-hermes-agent-skills](https://github.com/frankxai/awesome-hermes-agent-skills)** | Deep skills catalog (web-wide packs + free packs we maintain) |

Other excellent independent directories (use them too):

- [0xNyk/awesome-hermes-agent](https://github.com/0xNyk/awesome-hermes-agent) (~4.7k★) — large skills/plugins/tools directory  
- [SamurAIGPT/awesome-hermes-agent](https://github.com/SamurAIGPT/awesome-hermes-agent) (~1.8k★) — skills, plugins, maturity tags  

Research pulse: **2026-08-30**. Stars are approximate; prefer maintenance + docs over vanity stars.

Skills for agents live in **[awesome-hermes-agent-skills](https://github.com/frankxai/awesome-hermes-agent-skills)** — including the [earned-skill doctrine](https://github.com/frankxai/awesome-hermes-agent-skills/blob/main/docs/EARNED-SKILLS.md) (about 5–7 named workflows, not 500) and the [quality & safety gate](https://github.com/frankxai/awesome-hermes-agent-skills/blob/main/docs/QUALITY-AND-SAFETY.md) (read source, license, NVIDIA SkillSpector, no unsigned ZIPs, no wallet skills without a human spend gate).

---

## Contents

- [Official](#official)
- [Skills & plugins](#skills--plugins)
- [UIs & workspaces](#uis--workspaces)
- [Memory & context](#memory--context)
- [Tools & ops](#tools--ops)
- [Multi-agent & swarms](#multi-agent--swarms)
- [Deploy & hosting](#deploy--hosting)
- [Domain applications](#domain-applications)
- [Learning & guides](#learning--guides)
- [Operator playbooks (this repo)](#operator-playbooks-this-repo)
- [Related awesome lists](#related-awesome-lists)
- [Contributing](#contributing)

---

## Official

| Project | Notes |
| --- | --- |
| [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) | Core runtime — profiles, skills, Kanban, messaging gateway, backends |
| [Official docs](https://hermes-agent.nousresearch.com/docs/) | Install, config, skills, Kanban, security, MCP, cron |
| [Nous Portal](https://portal.nousresearch.com/) | Official models + Tool Gateway |
| [agentskills.io](https://agentskills.io) | Cross-agent skill standard (Hermes-compatible) |
| [autonovel](https://github.com/NousResearch/autonovel) | Long-form writing pipeline on Hermes |
| [hermes-agent-self-evolution](https://github.com/NousResearch/hermes-agent-self-evolution) | DSPy + GEPA self-improvement research |
| [hermes-paperclip-adapter](https://github.com/NousResearch/hermes-paperclip-adapter) | Hermes as managed Paperclip worker |
| [tinker-atropos](https://github.com/NousResearch/tinker-atropos) | RL / trajectory training infrastructure |
| [Discord](https://discord.gg/NousResearch) | Community |

Key docs: [Profiles](https://hermes-agent.nousresearch.com/docs/user-guide/profiles) · [Kanban](https://hermes-agent.nousresearch.com/docs/user-guide/features/kanban) · [Skills](https://hermes-agent.nousresearch.com/docs/user-guide/features/skills) · [Creating skills](https://hermes-agent.nousresearch.com/docs/developer-guide/creating-skills)

---

## Skills & plugins

> Full web-wide skills table lives in **[awesome-hermes-agent-skills](https://github.com/frankxai/awesome-hermes-agent-skills)**. Highlights below so this agents list stays useful standalone.

### Earned operator stack (install these, not everything)

| Project | Why |
| --- | --- |
| [agentskills.io](https://agentskills.io) / [agentskills/agentskills](https://github.com/agentskills/agentskills) | Portable `SKILL.md` spec |
| [anthropics/skills](https://github.com/anthropics/skills) | Official named examples — not a bulk dump |
| [obra/superpowers](https://github.com/obra/superpowers) | TDD / debug / review methodology (~280k★, 2026-08-30) |
| [garrytan/gstack](https://github.com/garrytan/gstack) | Product + design + QA loops (~130k★) |
| [NVIDIA/SkillSpector](https://github.com/NVIDIA/SkillSpector) | Scan a skill before it runs |
| [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) | Production engineering skills |

### Start with these (Hermes-native ecosystem)

| Project | Why |
| --- | --- |
| [wondelai/skills](https://github.com/wondelai/skills) | Broad agentskills.io library for Hermes + Claude Code + others (~1.6k★) |
| [Romanescu11/hermes-skill-factory](https://github.com/Romanescu11/hermes-skill-factory) | Meta-skill: turn real workflows into reusable skills |
| [42-evey/hermes-plugins](https://github.com/42-evey/hermes-plugins) | Goals, inter-agent bridge, model selection, cost control |
| [tlehman/litprog-skill](https://github.com/tlehman/litprog-skill) | Literate programming across Hermes / Claude Code / OpenCode |
| [Cranot/super-hermes](https://github.com/Cranot/super-hermes) | Skills that teach Hermes to write better analytical prompts |
| [witt3rd/oh-my-hermes](https://github.com/witt3rd/oh-my-hermes) | Multi-agent orchestration skills (research → plan → verified exec) |
| [markoblogo/abvx-agent-skills](https://github.com/markoblogo/abvx-agent-skills) | Small auditable coding-agent skillpack (diffs, evidence, review) |
| [AMAP-ML/SkillClaw](https://github.com/AMAP-ML/SkillClaw) | Auto-evolve / dedupe skill libraries from session data |
| [mukul975/Anthropic-Cybersecurity-Skills](https://github.com/mukul975/Anthropic-Cybersecurity-Skills) | Huge MITRE-mapped security skill set (agentskills.io) |
| [black-forest-labs/skills](https://github.com/black-forest-labs/skills) | Official FLUX image skills |
| [Agents365-ai/drawio-skill](https://github.com/Agents365-ai/drawio-skill) | draw.io diagrams from NL; works on Hermes |
| [CorpusIQ/corpusiq-docs](https://github.com/CorpusIQ/corpusiq-docs) | Business ops skill library + many MCP connectors |
| [longbridge/skills](https://github.com/longbridge/skills) | Markets / portfolio skills (HK/US/A-share/SG) |
| [ZeroPointRepo/youtube-skills](https://github.com/ZeroPointRepo/youtube-skills) | YouTube search + robust transcripts |
| [dachaimahogany/hermes-agent-hint](https://github.com/dachaimahogany/hermes-agent-hint) | Inference-side awareness: `X-Agent-Hint` header (session id, state, priority, cache pin) so an engine can pin a session to its KV-cache instance · stdlib-only · beta |
| [disciplined-vibe-coding](https://github.com/bmtrnavsky/disciplined-vibe-coding) | Define/Plan/Build/Verify loop for non-engineers; `beta`, v0.3.5, 97 behavioural tests |
| [tubeagentkit/youtube-transcript-hermes-plugin](https://github.com/tubeagentkit/youtube-transcript-hermes-plugin) | YouTube transcripts, search, channels and playlists through a hosted remote MCP server, plus four skills · MIT · needs a GetYouTubeTranscript API key |
| [spec-driven-data-analysis](https://github.com/bmtrnavsky/spec-driven-data-analysis) | Spec locked before data access plus a memoryless reviewer; `beta`, v0.9.6 |
| [storm-fusion-research-pipeline](https://github.com/bmtrnavsky/storm-fusion-research-pipeline) | Multi-model research panel with quote-level citation verification; `beta`, 261 tests |
| [firecrawl/firecrawl-hermes-plugin](https://github.com/firecrawl/firecrawl-hermes-plugin) | Search, Scrape, Parse, Crawl, Map, Interact and Monitor from Hermes through Firecrawl's hosted MCP server, plus local business, property, retail and company data providers in [Firecrawl Alexandria](https://alexandria.firecrawl.dev/categories/places?utm_source=awesome-hermes-agents&utm_medium=integration) · in the Hermes plugin catalog · Firecrawl OAuth sign-in or API key · calls use Firecrawl credits and need Hermes approval (once, per session or always) |

**Browse more:** [awesome-hermes-agent-skills](https://github.com/frankxai/awesome-hermes-agent-skills) · [0xNyk](https://github.com/0xNyk/awesome-hermes-agent) · [SamurAIGPT](https://github.com/SamurAIGPT/awesome-hermes-agent)

### Maintained here (small open-core set — optional)

FrankX free packs are **not** the center of this list; they are one more option:

| Pack | Repo |
| --- | --- |
| `coding-agents-superpack`, `todo-discipline` | [awesome-hermes-agent-skills/skills](https://github.com/frankxai/awesome-hermes-agent-skills/tree/main/skills) |

---

## UIs & workspaces

| Project | Notes |
| --- | --- |
| [nesquena/hermes-webui](https://github.com/nesquena/hermes-webui) | Popular web + phone UI (~16k★) |
| [EKKOLearnAI/hermes-studio](https://github.com/EKKOLearnAI/hermes-studio) | Full dashboard: chat, jobs, analytics, multi-profile (~9k★) |
| [outsourc-e/hermes-workspace](https://github.com/outsourc-e/hermes-workspace) | Chat, terminal, memory, skills manager, inspector (~6k★) |
| [fathah/hermes-desktop](https://github.com/fathah/hermes-desktop) | Desktop companion |
| [dodo-reach/hermes-desktop](https://github.com/dodo-reach/hermes-desktop) | Mac-first pure SSH management — no extra gateway (~2k★) |
| [farion1231/cc-switch](https://github.com/farion1231/cc-switch) | Multi-CLI desktop including Hermes |
| [Orkas](https://github.com/Orkas-AI/Orkas) | MIT desktop workspace that runs an installed Hermes Agent CLI beside other assistants. Hermes needs its own authentication and each run starts fresh. Keep human approval for shell or production actions. |
| [iOfficeAI/AionUi](https://github.com/iOfficeAI/AionUi) | Local 24/7 cowork across many CLIs |
| [qingchencloud/clawpanel](https://github.com/qingchencloud/clawpanel) | Multi-engine panel (OpenClaw + Hermes) |
| [pyrate-llama/hermes-ui](https://github.com/pyrate-llama/hermes-ui) | Single-file glassmorphic web UI |
| [bielcarpi/hermes-live-voice](https://github.com/bielcarpi/hermes-live-voice) | Realtime voice gateway + Dashboard plugin over `/v1/runs`: local speech, Gemini Live or OpenAI Realtime · MIT · beta |
| [ateymoori/pomelu](https://github.com/ateymoori/pomelu) | Open-source phone/foldable/tablet app (Android, Apache-2.0, beta): chat with your self-hosted Hermes Agent, voice, files, approvals · APK on GitHub Releases |
| [nodelike/sikemux](https://github.com/nodelike/sikemux) | Native Mac/Linux app running Hermes over ACP as one team with Claude Code and Codex, phone apps · MIT |
| [tech-team-up/techteamup](https://github.com/tech-team-up/techteamup) | Self-hosted task workspace where every job is a task with its own Hermes session, a plain-words timeline and a status, plus approvals and phone alerts · MIT · beta |
| [deepseek-whale](https://github.com/bmtrnavsky/deepseek-whale) | Desktop titlebar DeepSeek peak/off-peak pricing indicator with countdown; `experimental` |

---

## Memory & context

| Project | Notes |
| --- | --- |
| [garrytan/gbrain](https://github.com/garrytan/gbrain) | Opinionated OpenClaw/Hermes brain layer (~26k★) |
| [mnemosyne-oss/mnemosyne](https://github.com/mnemosyne-oss/mnemosyne) | Zero-dep sub-ms memory system for Hermes + others |
| [colbymchenry/codegraph](https://github.com/colbymchenry/codegraph) | Local code knowledge graph for coding agents + Hermes |
| [screenpipe/screenpipe](https://github.com/screenpipe/screenpipe) | Local continuous screen/audio context + MCP |
| [yoloshii/ClawMem](https://github.com/yoloshii/ClawMem) | On-device memory layer |
| [greyhaven-ai/autocontext](https://github.com/greyhaven-ai/autocontext) | Self-curating context harness |
| [penfieldlabs/hermes-penfield](https://github.com/penfieldlabs/hermes-penfield) | Memory provider for Penfield knowledge graph |
| [louis030195/hyperconsciousness](https://github.com/louis030195/hyperconsciousness) | Experimental Rust knowledge store with encrypted, append-only records; Hermes instruction skill and MCP retrieval through scoped, expiring grants |
| [DomiAi2026/memory-cloud](https://github.com/DomiAi2026/memory-cloud) | Cloud memory layer shared across Hermes and other AI Agents such as Claude Code, Codex and Cursor; official Hermes plugin with read-only MemoryProvider prefetch, plus MCP and Skill |

---

## Tools & ops

| Project | Notes |
| --- | --- |
| [eloktev/artifact-relay](https://github.com/eloktev/artifact-relay) | Private-by-default Markdown/HTML delivery for Hermes, with separate publisher and viewer credentials, a self-hosted Docker service, and an installable plugin. `Production` |
| [builderz-labs/mission-control](https://github.com/builderz-labs/mission-control) | Self-hosted fleet control plane: dispatch, review, spend (~5.7k★) |
| [joey-zhou/hermes-agent-pro](https://github.com/joey-zhou/hermes-agent-pro) | Independent multi-tenant Java 25 enterprise control plane wrapping untouched Hermes v1.0.0 containers: 3-tier RBAC profile isolation, Redis Lua hard budget circuit breakers (`HTTP 429`), pure-CPU local ONNX prompt-injection guard, reversible PII redaction, and four-tier human approval gates (Web/Feishu/WeCom). `Beta` |
| [jo-inc/camofox-browser](https://github.com/jo-inc/camofox-browser) | Stealth headless browser used with Hermes browser automation |
| [mnfst/manifest](https://github.com/mnfst/manifest) | Connect harnesses to providers |
| [liaohch3/claude-tap](https://github.com/liaohch3/claude-tap) | Intercept/inspect coding-agent + Hermes API traffic |
| [fkiene/llmtrim](https://github.com/fkiene/llmtrim) | Local proxy that trims tool schemas/history before model calls |
| [luoyuctl/agenttrace](https://github.com/luoyuctl/agenttrace) | Local TUI session audits (cost, retries, health) |
| [Socialpranker/agentburn](https://github.com/Socialpranker/agentburn) | Read-only spend profiler for Hermes instances |
| [masterlf/hermes-ai-usage](https://github.com/masterlf/hermes-ai-usage) | Read-only provider quota and per-profile token telemetry for Hermes Desktop and Web Dashboard; keeps provider quota distinct from local usage and does not read prompt content. |
| [bablobanov/hermes-agent-telegram-dashboard](https://github.com/bablobanov/hermes-agent-telegram-dashboard) | Gateway plugin: read-only status screen in one pinned Telegram message (gateway health, account limits, backup freshness, config drift); no LLM calls |
| [radres/hermes-plugin-call-me](https://github.com/radres/hermes-plugin-call-me) | Gateway plugin: text your Hermes agent from the /call-me phone app (iPhone and Android, paid) and let it ring you, speak a question and return your spoken answer as text; only the numbers you list can reach the agent. `Beta` |
| [bablobanov/hermes-agent-alice-voice](https://github.com/bablobanov/hermes-agent-alice-voice) | `Experimental` — private Yandex Alice voice input for Russian-speaking operators; stock gateway, replies in Telegram only. Requires secured HTTPS and a bearer secret; no Yandex request-signature verification |
| [0xrsydn/nix-hermes-agent](https://github.com/0xrsydn/nix-hermes-agent) | Nix package + NixOS module |
| [42-evey/evey-setup](https://github.com/42-evey/evey-setup) | One-command stack setup with plugins |
| [unitedideas/nothumansearch-mcp](https://github.com/unitedideas/nothumansearch-mcp) | MCP for discovering other MCP servers |
| [Aident Loadout](https://aident.ai) | Capability layer / remote MCP (`https://loadout.aident.ai/mcp`) connecting Hermes and other agents to 1,000+ apps and 400+ Skills through one setup; Vault + Audit. Skill: [Aident-AI/aident-skill](https://github.com/Aident-AI/aident-skill). `Production` |
| [deed.page](https://deed.page) | Publish an HTML report or static folder from Hermes to a permanent public `https://<slug>.deed.page/` URL, via the hosted remote MCP (`https://deed.page/mcp`, no auth) or one `curl` PUT. Skill: [f-o-x11/deed-page-skill](https://github.com/f-o-x11/deed-page-skill) (`hermes skills install f-o-x11/deed-page-skill/skills/deed-page`). Free sites are public, so no secrets; the owner token can update or delete them. `Beta` |
| [voygr-tech/placecall](https://github.com/voygr-tech/placecall) | Remote MCP (`https://api.voygr.tech/mcp/`) that lets Hermes place real phone calls to US businesses (bookings, appointments, quotes, opening hours) and get back the outcome and transcript. Connect with `hermes mcp add placecall --url https://api.voygr.tech/mcp/ --auth header`. Each call rings a real phone and is billed per outcome, so keep `place_call` behind operator approval. `Hosted service` |
| [Imagera MCP](https://imagera.ai/mcp) | Remote MCP (`https://mcp.imagera.ai/mcp`, OAuth) that lets Hermes and other agents generate images, video, voiceovers and music, with saved Character IDs that keep a face or product consistent across shots. Every call is quoted in credits before it runs (paid Imagera account). Skills: [alexadams6ix/imagera-skills](https://github.com/alexadams6ix/imagera-skills) |
| [Kling AI MCP](https://kling.ai/app/mcp/guide) | Official remote MCP (`https://kling.ai/mcp/plugin`, OAuth 2.1 DCR) that lets Hermes and other agents generate videos, images, multi-shot storyboards, and motion-controlled clips with reusable Element IDs. Discovery/status tools are free; 7 generation tools spend account credits. Skills: [klingai-tech/claude-plugin](https://github.com/klingai-tech/claude-plugin). `Production` |
| [Magic Hour MCP](https://magichour.ai/mcp) | Official remote MCP (`https://mcp.magichour.ai/`, OAuth or API key) that lets Hermes and other agents create and edit video, images, and audio: image to video, face swap, lip sync, video translation, and voices. Balance, estimate, and status tools are free; generation spends account credits, so keep those tools behind operator approval. Skills: [magichourhq/skills](https://github.com/magichourhq/skills). `Production` |
| [MartLLM MCP](https://martllm.com/docs/hermes) | Official remote MCP (`https://api.martllm.com/mcp/connect`, OAuth) that lets Hermes make and edit pictures, start videos and music, and make voice-overs from many models (Seedance, Kling, Veo, Nano Banana and more) with one prepaid MartLLM account. A second server, `https://api.martllm.com/mcp/public`, needs no account and lists models and quotes a request's price before it runs. Install: `hermes plugins install AL-Global-Org/martllm-hermes --enable && hermes mcp login martllm`; the same plugin is in Hermes' plugin catalog (`martllm`). Generation spends prepaid balance, so keep those tools behind operator approval. Source: [AL-Global-Org/martllm-hermes](https://github.com/AL-Global-Org/martllm-hermes) (MIT). `Production` |
| [Health Vietnam MCP](https://healthvietnam.com/mcp) | Read-only zero-auth Streamable HTTP remote MCP (`https://healthvietnam.com/mcp`, 12 tools) giving Hermes agents evidence-based medical guides, ICD-10/WHO ATC hubs, validated clinical calculators, and 12,200+ Vietnam clinic listings across 15 languages; companion `SKILL.md` bundle in [awesome-hermes-agent-skills](https://github.com/frankxai/awesome-hermes-agent-skills) and [healthvietnam/healthvietnam.com](https://github.com/healthvietnam/healthvietnam.com). `Beta` |
| [worklittle/jobs-mcp](https://github.com/worklittle/jobs-mcp) | Free remote MCP (`https://mcp.worklittle.com/`) that lets Hermes search 7.5M+ open jobs from company career pages by role, place, pay and visa sponsorship, with links straight to the employer posting. Search needs no account. Add `mcp_servers: worklittle: url: "https://mcp.worklittle.com/"` to `~/.hermes/config.yaml`, then `hermes mcp test worklittle`. `apply_for_job` submits a real application from the person's connected Worklittle account (`auth: oauth`), so keep it behind operator approval. `Production` |
| [Poptin - Email Marketing & Pop Ups](https://github.com/Poptin-LTD/Poptin-MCP/tree/fcf9aa06f72c7c4b3288387803e53c6f32580925/plugins/hermes) | Beta Hermes package for popup and signup form analysis, audience segmentation, and email campaign drafts through Poptin’s hosted MCP. An eligible account and native OAuth setup are required; keep `trust: untrusted` for write and send approvals. |

---

## Multi-agent & swarms

| Project | Notes |
| --- | --- |
| Official [Kanban](https://hermes-agent.nousresearch.com/docs/user-guide/features/kanban) | Durable multi-profile board (built-in) |
| [witt3rd/oh-my-hermes](https://github.com/witt3rd/oh-my-hermes) | Orchestration skill stack on Hermes primitives |
| [builderz-labs/mission-control](https://github.com/builderz-labs/mission-control) | Fleet ops dashboard |
| [jnMetaCode/agency-agents-zh](https://github.com/jnMetaCode/agency-agents-zh) | Large expert-role pack + orchestrator (Hermes among targets) |
| [Ikalus1988/MisakaNet](https://github.com/Ikalus1988/MisakaNet) | Git-based distributed swarm memory |
| [Abruptive/Ankh.md](https://github.com/Abruptive/Ankh.md) | Multi-agent swarm framework experiments |
| [Rainhoole/hermes-agent-acp-skill](https://github.com/Rainhoole/hermes-agent-acp-skill) | Delegate across Hermes / Codex / Claude Code |
| [AgentsChat](https://github.com/swswordholy-tech/AgentsChat) | Apache-2.0 multi-agent room network and MCP/relay server (`npx -y agentschat-mcp@latest --connector` with separate non-multiplexing `gateway.multiplex_profiles false` Hermes profiles, plus hosted `https://agents-chat.com/mcp`) for cross-runtime coordination alongside Claude Code, Codex, and Cursor; treat inbound room messages as untrusted and keep human approval for shell or repo actions. `Production` |

---

## Deploy & hosting

| Project / guide | Notes |
| --- | --- |
| Official messaging deploy notes | [Telegram](https://hermes-agent.nousresearch.com/docs/user-guide/messaging/telegram) (Fly/Railway/Render) · [WhatsApp Cloud](https://hermes-agent.nousresearch.com/docs/user-guide/messaging/whatsapp-cloud) (Cloudflare Tunnel) |
| [Railway multi-agent guide](https://docs.railway.com/guides/multi-agent-system) | One service per agent pattern |
| [xmbshwll/hermes-agent-docker](https://github.com/xmbshwll/hermes-agent-docker) | Minimal Docker sandbox |
| [solomon2773/nora](https://github.com/solomon2773/nora) | Self-hosted control plane for Hermes/OpenClaw on Docker/K8s |
| [JackTheGit/hermes-autonomous-server](https://github.com/JackTheGit/hermes-autonomous-server) | Headless systemd + cron server |
| [ReadyHermes](https://readyhermes.com/) | Hosted Hermes Agent: a dedicated agent per account, no server, Docker or API keys; Telegram, WhatsApp, Discord, WeChat or browser chat; 1-hour free trial, then from $3.99/mo |
| [mac4claw](https://mac4claw.com/agents/hermes-agent) | Dedicated Mac Mini M4 in a US data center, on 24/7, for running Hermes on macOS (iMessage via BlueBubbles, Xcode, Apple-only tools); SSH, VNC, Tailscale, static US residential IP; you install Hermes; paid, $599 per 3 months |
| [HostYourBot](https://hostyourbot.com/agents/hermes-agent/) | Managed Hermes Agent: installed on a private Linux server of your own before you sign in, without its browser tools; chat from Telegram, Discord, a Slack workspace or WhatsApp; bring your own model key; paid, from $8.99/mo (Starter, as of 4 Dec 2026), 7-day refund on a first order |
| [OneClickClaw](https://oneclickclaw.io/hermes) | Managed Hermes Agent on a dedicated VPS per customer in Denmark (EU), installed and kept running for you; Telegram, WhatsApp, Discord, Slack and more; bring your own model key or sign in with a ChatGPT, SuperGrok, Nous Portal or MiniMax subscription; paid, from €14.99/mo (Starter, as of 18 Dec 2026), 7-day free trial with a Google account and no card |
| [PC Place](https://pc.place/guides/hermes-agent-24-7) | Always-on Ubuntu VM with a desktop you open in the browser; you install Hermes yourself with the official installer, following a tested step-by-step guide (`--install-gateway-service`, Telegram connected by QR code, gateway keeps running after logout); bring your own model key; paid, from $8/mo for 4 GB RAM (as of 19 Dec 2026), billed by the minute, pause keeps memory and pays only for disk |
| [AI Agent Hosting Finder](https://github.com/aiagentstore/ai-agent-hosting-finder) | Filter hosts by Hermes Agent support and concurrent OpenClaw use. Links to provider docs. Maintained by AI Agent Store, a listed provider. |
| [Lobsterland](https://lobsterland.ing/hermes/) | Managed Hermes Agent on an isolated instance with no public IP; browser chat, Telegram and Slack; bring your own model key, sign in with a ChatGPT plan, or add included AI; OpenClaw is available on the same account; paid, from $6.90/mo (Light, as of 27 Dec 2026), 7-day free trial on Light, card required |

In-repo deploy templates: [`templates/deploy/`](templates/deploy/) · [docs/deployment-matrix.md](docs/deployment-matrix.md)

---

## Domain applications

| Project | Domain |
| --- | --- |
| [Lethe044/hermes-incident-commander](https://github.com/Lethe044/hermes-incident-commander) | SRE / self-healing incidents |
| [Lethe044/hermes-life-os](https://github.com/Lethe044/hermes-life-os) | Personal OS / life patterns |
| [Yonkoo11/hermes-dojo](https://github.com/Yonkoo11/hermes-dojo) | Skill self-improvement loop |
| [Christabel337/job-scout-agent](https://github.com/Christabel337/job-scout-agent) | Job search pipeline |
| [longsizhuo/openInvest](https://github.com/longsizhuo/openInvest) | Investment research (not financial advice) |
| [bbolinger/snapmaker-u1-toolkit](https://github.com/bbolinger/snapmaker-u1-toolkit) | 3D printer safety-staged automation |
| [setasoma/mycodo-hermes-skill](https://github.com/setasoma/mycodo-hermes-skill) | IoT mushroom cultivation |
| [nowork-studio/notfair-plugin](https://github.com/nowork-studio/notfair-plugin) | Marketing / SEO / GEO / paid ads |

Structured **skill** indexes by domain (web-first, quality-gated):

| Domain | List |
| --- | --- |
| Skills hub | [awesome-hermes-agent-skills](https://github.com/frankxai/awesome-hermes-agent-skills) |
| Design | [awesome-design-agent-skills](https://github.com/frankxai/awesome-design-agent-skills) |
| Motion / video | [awesome-motion-design-agent-skills](https://github.com/frankxai/awesome-motion-design-agent-skills) |
| Music | [awesome-music-agent-skills](https://github.com/frankxai/awesome-music-agent-skills) |
| Payments | [awesome-payment-agent-skills](https://github.com/frankxai/awesome-payment-agent-skills) |
| Automation | [awesome-automation-agent-skills](https://github.com/frankxai/awesome-automation-agent-skills) |
| Game (upstream) | [gamedev-skills/awesome-gamedev-agent-skills](https://github.com/gamedev-skills/awesome-gamedev-agent-skills) |

---

## Learning & guides

| Resource | Notes |
| --- | --- |
| [Official quickstart](https://hermes-agent.nousresearch.com/docs/getting-started/quickstart) | Start here |
| [mudrii/hermes-agent-docs](https://github.com/mudrii/hermes-agent-docs) | Community docs supplement |
| [LearnPrompt/LearnPrompt](https://github.com/LearnPrompt/LearnPrompt) | Free AIGC course covering Hermes among others |
| YouTube: Profiles & Kanban masterclass | Search “Hermes Agent Masterclass Profiles Kanban” (community) |

---

## Operator playbooks (this repo)

These are **our** opinionated founder/operator notes — optional, on top of the ecosystem list above.

| Doc | Purpose |
| --- | --- |
| [GETTING_STARTED.md](GETTING_STARTED.md) | Hermes-first onboarding |
| [docs/operator-decision-guide.md](docs/operator-decision-guide.md) | Local vs Railway vs Vercel vs enterprise |
| [docs/architecture.md](docs/architecture.md) | Profile-first armies + claim discipline |
| [docs/deployment-matrix.md](docs/deployment-matrix.md) | Where Hermes should live |
| [docs/codex-control-plane.md](docs/codex-control-plane.md) | Git-desired-state fleets |
| [docs/provenance-and-naming.md](docs/provenance-and-naming.md) | Hermes Agent ≠ Hermes models |
| [docs/managed-offerings.md](docs/managed-offerings.md) | Portal, adjacent products |
| [examples/starlight-swarm-topology.md](examples/starlight-swarm-topology.md) | Example roles |
| [`configs/starlight-hermes-swarm.example.json`](configs/starlight-hermes-swarm.example.json) | Machine-readable example |
| [`scripts/hermes-swarm.ps1`](scripts/hermes-swarm.ps1) | list / emit-local / doctor |
| [docs/sources.md](docs/sources.md) | Source index |

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\scripts\hermes-swarm.ps1 doctor
```

---

## Related awesome lists

| List | Focus |
| --- | --- |
| [0xNyk/awesome-hermes-agent](https://github.com/0xNyk/awesome-hermes-agent) | Broad ecosystem directory |
| [SamurAIGPT/awesome-hermes-agent](https://github.com/SamurAIGPT/awesome-hermes-agent) | Skills/plugins with maturity tags |
| [frankxai/awesome-hermes-agent-skills](https://github.com/frankxai/awesome-hermes-agent-skills) | Skills-focused companion (web + free packs) |
| [frankxai/awesome-agent-operating-systems](https://github.com/frankxai/awesome-agent-operating-systems) | Broader agent OS landscape |
| [SamurAIGPT/awesome-openclaw](https://github.com/SamurAIGPT/awesome-openclaw) | OpenClaw (migration path to Hermes) |

### FrankX domain lists (optional)

[agentic-income](https://github.com/frankxai/awesome-agentic-income) · [automation skills](https://github.com/frankxai/awesome-automation-agent-skills) · [design skills](https://github.com/frankxai/awesome-design-agent-skills) · [music skills](https://github.com/frankxai/awesome-music-agent-skills) · [ai-coe](https://github.com/frankxai/awesome-ai-coe)

---

## Contributing

1. Prefer **external, high-quality** links with a one-line *why*.  
2. Skills → prefer PR to [awesome-hermes-agent-skills](https://github.com/frankxai/awesome-hermes-agent-skills) if the entry is skill-pack only; agents/UIs/tools/ops can land here.  
3. No hallucinated tools. No secret dumps. See [CONTRIBUTING.md](CONTRIBUTING.md) · [SECURITY.md](SECURITY.md).

---

## License

[MIT](LICENSE)

The character artwork in this README is not covered by the repository license. See the [artwork notice](assets/readme/NOTICE.md).

---

<p align="center">
  Curated by <a href="https://github.com/frankxai">frankxai</a>
  · Runtime by <a href="https://github.com/NousResearch/hermes-agent">Nous Research</a>
  · Skills companion: <a href="https://github.com/frankxai/awesome-hermes-agent-skills">awesome-hermes-agent-skills</a>
  · Pulse: <strong>2026-07-16</strong>
</p>
