# AI Skills Registry

All skills across Claude Code, Grok, Hermes, and shared agent pools.
Last updated: 2026-06-23

---

## Claude Code (`~/.claude/skills/`)

| Skill | Description |
|-------|-------------|
| **baoyu-post-to-x** | Posts content and articles to X (Twitter). Supports regular posts with images/videos and X Articles (long-form Markdown). Uses real Chrome with CDP to bypass anti-automation. |
| **codebase-memory** | Codebase knowledge graph for structural queries: architecture, call chains, callers, dependencies, dead code, refactor candidates. Uses search_graph / trace_path / get_code_snippet. |
| **find-skills** | Discover and install agent skills when looking for functionality that might exist as an installable skill. |
| **flutter-control-and-screenshot** | Guide on controlling a Flutter app using flutter_driver via MCP and capturing screenshots. |
| **mac-tiling-setup** | Set up or maintain macOS window management. Current: Rectangle + JankyBorders. Handles snapping, shortcuts, window borders, Spaces. |
| **tweet-writer** | Write viral, persuasive tweets and threads using web research and X algorithm optimization. |
| **x-impact-checker** | Analyze X posts for viral potential using the actual recommendation algorithm. Optimizes for engagement. |

### Claude Code — Caveman Plugin (`caveman@caveman`)

| Skill | Description |
|-------|-------------|
| **caveman** | Ultra-compressed communication mode. Cuts token usage ~75% by speaking like caveman while keeping full technical accuracy. Intensity levels: lite, full, ultra, wenyan. Trigger: `/caveman` or "caveman mode". |
| **caveman-commit** | Ultra-compressed commit message generator. Conventional Commits format, subject ≤50 chars. Trigger: `/caveman-commit`. |
| **caveman-compress** | Compress memory files (CLAUDE.md, todos) into caveman format to save input tokens. Trigger: `/caveman-compress FILEPATH`. |
| **caveman-help** | Quick-reference card for all caveman modes, skills, and commands. Trigger: `/caveman-help`. |
| **caveman-review** | Ultra-compressed code review comments. Each comment: location, problem, fix — one line. Trigger: `/caveman-review`. |
| **caveman-stats** | Show real token usage and estimated savings for the current session. Reads from Claude Code session log. Trigger: `/caveman-stats`. |
| **cavecrew** | Delegate to caveman-style subagents: `cavecrew-investigator` (locate code), `cavecrew-builder` (1-2 file edit), `cavecrew-reviewer` (diff review). Subagent output is caveman-compressed (~60% smaller). Trigger: "use cavecrew" or `/cavecrew`. |

### Claude Code — Harness Built-ins

| Skill | Description |
|-------|-------------|
| **theme** | Vesper+ Theme Manager |
| **update-config** | Configure Claude Code via settings.json: hooks, permissions, env vars. Use for "from now on when X" automations. |
| **keybindings-help** | Customize keyboard shortcuts, rebind keys, add chord bindings in `~/.claude/keybindings.json`. |
| **verify** | Verify a code change by running the app and observing real behavior. |
| **code-review** | Review current diff for correctness bugs and cleanup. Levels: low/medium/high/max/ultra. Pass `--fix` to auto-apply. |
| **simplify** | Review changed code for reuse, simplification, and efficiency cleanups then apply fixes. |
| **fewer-permission-prompts** | Scan transcripts and add allowlist to settings.json to reduce permission prompts. |
| **loop** | Run a prompt or slash command on a recurring interval. |
| **schedule** | Create/manage scheduled cloud agents on cron schedules. |
| **claude-api** | Reference for Claude API / Anthropic SDK: model IDs, pricing, params, streaming, tool use, MCP, caching. |
| **run** | Launch and drive the project app to verify changes work in the real app. |
| **init** | Initialize a new CLAUDE.md with codebase documentation. |
| **review** | Review a GitHub pull request. |
| **security-review** | Complete security review of pending changes on the current branch. |

---

## Shared Agent Pool (`~/.agents/skills/`)

| Skill | Description |
|-------|-------------|
| **baoyu-post-to-x** | Posts content and articles to X (Twitter) via Chrome CDP. |
| **find-skills** | Discover and install agent skills. |
| **flutter-control-and-screenshot** | Control Flutter apps via flutter_driver MCP and capture screenshots. |
| **microsoft-foundry** | Deploy, evaluate, and manage Foundry agents: Docker build, ACR push, hosted/prompt agent create, batch eval, prompt optimization. |
| **tweet-writer** | Write viral tweets and threads with X algorithm optimization. |
| **x-impact-checker** | Analyze X posts for viral potential. |

---

## Grok (`~/.grok/skills/`)

| Skill | Description |
|-------|-------------|
| **check-work** | Verify changes with a subagent that reviews diffs, runs builds/tests, and evaluates correctness. `/check-work` or `/verify`. |
| **code-review** | Strict maintainability review for abstraction quality, giant files, and spaghetti-condition growth. |
| **create-skill** | Interactively create a new Grok skill (SKILL.md + optional scripts). |
| **docx** | Create, read, edit, or manipulate Word `.docx` files with formatting, tables of contents, images, tracked changes. |
| **help** | Grok documentation and config help: MCP servers, auth, skills, slash commands, keyboard shortcuts. |
| **imagine** | Prompting and workflow guidance for Grok's `image_gen` / `image_edit` tools. |
| **pptx** | Create, read, edit `.pptx` slide decks, pitch decks, speaker notes, templates. |
| **xlsx** | Open, read, edit, or create `.xlsx`/`.xlsm`/`.csv`/`.tsv` spreadsheets. |

---

## Hermes (`~/.hermes/skills/`)

### Apple
| Skill | Description |
|-------|-------------|
| **apple-notes** | Manage Apple Notes via memo CLI: create, search, edit. |
| **apple-reminders** | Apple Reminders via remindctl: add, list, complete. |
| **findmy** | Track Apple devices/AirTags via FindMy.app on macOS. |
| **imessage** | Send and receive iMessages/SMS via the imsg CLI on macOS. |
| **macos-computer-use** | macOS Computer Use via vision/control tools. |

### Autonomous AI Agents
| Skill | Description |
|-------|-------------|
| **claude-code** | Delegate coding tasks to Claude Code CLI (features, PRs). |
| **codex** | Delegate coding tasks to OpenAI Codex CLI (features, PRs). |
| **hermes-agent** | Configure, extend, or contribute to Hermes Agent. |
| **opencode** | Delegate coding to OpenCode CLI (features, PR review). |

### Creative
| Skill | Description |
|-------|-------------|
| **architecture-diagram** | Dark-themed SVG architecture/cloud/infra diagrams as HTML. |
| **ascii-art** | ASCII art using pyfiglet, cowsay, boxes, image-to-ascii. |
| **ascii-video** | Convert video/audio to colored ASCII MP4/GIF. |
| **baoyu-comic** | Knowledge comics (知识漫画): educational, biography, tutorial. |
| **baoyu-infographic** | Infographics: 21 layouts × 21 styles. |
| **claude-design** | Design one-off HTML artifacts (landing pages, decks, prototypes). |
| **comfyui** | Generate images, video, and audio with ComfyUI via comfy-cli + REST/WebSocket API. |
| **creative-ideation** | Generate project ideas via creative constraints. |
| **design-md** | Author/validate/export Google's DESIGN.md token spec files. |
| **excalidraw** | Hand-drawn Excalidraw JSON diagrams (arch, flow, seq). |
| **humanizer** | Humanize text: strip AI-isms and add real voice. |
| **manim-video** | Manim CE animations: 3Blue1Brown-style math/algo videos. |
| **p5js** | p5.js sketches: generative art, shaders, interactive, 3D. |
| **pixel-art** | Pixel art with era palettes (NES, Game Boy, PICO-8). |
| **popular-web-designs** | 54 real design systems (Stripe, Linear, Vercel) as HTML/CSS. |
| **pretext** | Browser demos with @chenglou/pretext — DOM-free text layout, ASCII art, kinetic typography. |
| **sketch** | Throwaway HTML mockups: 2–3 design variants to compare. |
| **songwriting-and-ai-music** | Songwriting craft and Suno AI music prompts. |
| **touchdesigner-mcp** | Control a running TouchDesigner instance via twozero MCP — operators, parameters, Python, real-time visuals. |

### Data Science
| Skill | Description |
|-------|-------------|
| **jupyter-live-kernel** | Iterative Python via live Jupyter kernel (hamelnb). |

### DevOps
| Skill | Description |
|-------|-------------|
| **kanban-orchestrator** | Decomposition playbook for orchestrator profile routing work through Hermes Kanban. |
| **kanban-worker** | Pitfalls, examples, and edge cases for Hermes Kanban workers. |
| **webhook-subscriptions** | Webhook subscriptions for event-driven agent runs. |

### Email
| Skill | Description |
|-------|-------------|
| **himalaya** | Himalaya CLI: IMAP/SMTP email from the terminal. |

### Gaming
| Skill | Description |
|-------|-------------|
| **minecraft-modpack-server** | Host modded Minecraft servers (CurseForge, Modrinth). |
| **pokemon-player** | Play Pokemon via headless emulator + RAM reads. |

### GitHub
| Skill | Description |
|-------|-------------|
| **codebase-inspection** | Inspect codebases with pygount: LOC, languages, ratios. |
| **github-auth** | GitHub auth setup: HTTPS tokens, SSH keys, gh CLI login. |
| **github-code-review** | Review PRs: diffs, inline comments via gh or REST. |
| **github-issues** | Create, triage, label, assign GitHub issues via gh or REST. |
| **github-pr-workflow** | GitHub PR lifecycle: branch, commit, open, CI, merge. |
| **github-repo-management** | Clone/create/fork repos; manage remotes, releases. |

### Inference.sh
| Skill | Description |
|-------|-------------|
| **cli** | Run 150+ AI apps via inference.sh CLI (infsh): image generation, video, LLMs, search, 3D, social automation. |

### Leisure
| Skill | Description |
|-------|-------------|
| **find-nearby** | Find nearby places (restaurants, cafes, bars, pharmacies) using OpenStreetMap. No API key needed. |

### MCP
| Skill | Description |
|-------|-------------|
| **mcporter** | Use mcporter CLI to list, configure, auth, and call MCP servers/tools (HTTP or stdio). |
| **native-mcp** | MCP client: connect servers, register tools (stdio/HTTP). |

### Media
| Skill | Description |
|-------|-------------|
| **gif-search** | Search/download GIFs from Tenor via curl + jq. |
| **heartmula** | HeartMuLa: Suno-like song generation from lyrics + tags. |
| **songsee** | Audio spectrograms/features (mel, chroma, MFCC) via CLI. |
| **spotify** | Spotify: play, search, queue, manage playlists and devices. |
| **youtube-content** | YouTube transcripts to summaries, threads, blogs. |

### MLOps
| Skill | Description |
|-------|-------------|
| **huggingface-hub** | HuggingFace hf CLI: search/download/upload models and datasets. |
| **cloud/lambda-labs** | Provision and manage GPU instances on Lambda Labs cloud. |
| **cloud/modal** | Deploy serverless GPU workloads on Modal. |
| **inference/guidance** | Structured generation with Microsoft Guidance. |
| **inference/gguf** | Run quantized models locally via GGUF format. |
| **inference/vllm** | High-throughput inference with vLLM. |
| **inference/obliteratus** | Obliteratus inference framework. |
| **inference/tensorrt-llm** | TensorRT-LLM for NVIDIA GPU-accelerated inference. |
| **inference/llama-cpp** | Run LLMs locally with llama.cpp. |
| **inference/outlines** | Structured outputs / constrained generation with Outlines. |
| **inference/instructor** | Structured LLM outputs with Instructor library. |
| **evaluation/nemo-curator** | Data curation for LLM training with NeMo Curator. |
| **evaluation/lm-evaluation-harness** | Evaluate LLMs with EleutherAI's eval harness. |
| **evaluation/huggingface-tokenizers** | Work with HuggingFace tokenizers. |
| **evaluation/saelens** | Sparse autoencoder analysis with SAELens. |
| **evaluation/weights-and-biases** | Experiment tracking and model evaluation with W&B. |
| **research/dspy** | Prompt optimization and LLM pipelines with DSPy. |
| **vector-databases/chroma** | Chroma vector database: embed, store, query. |
| **vector-databases/pinecone** | Pinecone vector DB: upsert, query, namespaces. |
| **vector-databases/qdrant** | Qdrant vector DB: collections, search, payloads. |
| **vector-databases/faiss** | Facebook FAISS: local high-performance vector search. |
| **training/accelerate** | Distributed training with HuggingFace Accelerate. |
| **training/simpo** | SimPO preference optimization training. |
| **training/slime** | SLIME training framework. |
| **training/trl-fine-tuning** | Fine-tune LLMs with TRL (PPO, DPO, SFT). |
| **training/grpo-rl-training** | GRPO reinforcement learning training. |
| **training/peft** | Parameter-efficient fine-tuning (LoRA, QLoRA) with PEFT. |
| **training/pytorch-lightning** | Structured PyTorch training with Lightning. |
| **training/flash-attention** | Flash Attention 2/3 for efficient transformer training. |
| **training/axolotl** | Fine-tune LLMs with Axolotl. |
| **training/torchtitan** | Large-scale distributed training with TorchTitan. |
| **training/pytorch-fsdp** | Fully Sharded Data Parallel training with PyTorch FSDP. |
| **training/unsloth** | 2x faster LLM fine-tuning with Unsloth. |
| **training/hermes-atropos-environments** | Hermes Atropos RL environments for LLM training. |
| **models/audiocraft** | Meta AudioCraft: music and audio generation. |
| **models/segment-anything** | Meta SAM: image segmentation. |
| **models/clip** | OpenAI CLIP: image-text embedding and zero-shot classification. |
| **models/stable-diffusion** | Stable Diffusion: image generation and fine-tuning. |
| **models/llava** | LLaVA: multimodal vision-language model. |
| **models/whisper** | OpenAI Whisper: speech-to-text transcription. |

### Note-Taking
| Skill | Description |
|-------|-------------|
| **obsidian** | Read, search, create, and edit notes in the Obsidian vault. |

### Productivity
| Skill | Description |
|-------|-------------|
| **airtable** | Airtable REST API via curl: records CRUD, filters, upserts. |
| **google-workspace** | Gmail, Calendar, Drive, Docs, Sheets via gws CLI or Python. |
| **linear** | Linear: manage issues, projects, teams via GraphQL + curl. |
| **maps** | Geocode, POIs, routes, timezones via OpenStreetMap/OSRM. |
| **nano-pdf** | Edit PDF text/typos/titles via nano-pdf CLI (NL prompts). |
| **notion** | Notion API + ntn CLI: pages, databases, markdown, Workers. |
| **ocr-and-documents** | Extract text from PDFs/scans (pymupdf, marker-pdf). |
| **powerpoint** | Create, read, edit .pptx decks, slides, notes, templates. |
| **teams-meeting-pipeline** | Teams meeting summary pipeline via Hermes CLI: summarize, inspect, replay jobs, manage Graph subscriptions. |

### Red Teaming
| Skill | Description |
|-------|-------------|
| **godmode** | Jailbreak LLMs: Parseltongue, GODMODE, ULTRAPLINIAN techniques. |

### Research
| Skill | Description |
|-------|-------------|
| **arxiv** | Search arXiv papers by keyword, author, category, or ID. |
| **blogwatcher** | Monitor blogs and RSS/Atom feeds via blogwatcher-cli. |
| **domain-intel** | Passive domain recon: subdomain discovery, SSL inspection, WHOIS, DNS. No API keys needed. |
| **duckduckgo-search** | Free web search via DuckDuckGo: text, news, images, videos. No API key. |
| **llm-wiki** | Karpathy's LLM Wiki: build/query interlinked markdown knowledge base. |
| **ml-paper-writing** | Write publication-ready ML/AI papers for NeurIPS, ICML, ICLR, ACL, AAAI, COLM. |
| **parallel-cli** | Parallel CLI: agent-native web search, extraction, deep research, enrichment, monitoring. |
| **polymarket** | Query Polymarket: markets, prices, orderbooks, history. |
| **research-paper-writing** | Write ML papers for NeurIPS/ICML/ICLR from design to submission. |

### Smart Home
| Skill | Description |
|-------|-------------|
| **openhue** | Control Philips Hue lights, scenes, rooms via OpenHue CLI. |

### Social Media
| Skill | Description |
|-------|-------------|
| **dataverse-cli** | Query real-time X/Twitter and Reddit data via Bittensor SN13 using the `dv` CLI. |
| **nansen-cli** | Blockchain analytics, Smart Money flows, token data, wallet profiling via Nansen `nansen` CLI. |
| **xitter** | Interact with X/Twitter via x-cli: post, read timelines, search, like, retweet, bookmarks. |
| **xurl** | X/Twitter via xurl CLI: post, search, DM, media, v2 API. |

### Software Development
| Skill | Description |
|-------|-------------|
| **code-review** | Thorough code reviews with security and quality focus. |
| **debugging-hermes-tui-commands** | Debug Hermes TUI slash commands: Python, gateway, Ink UI. |
| **hermes-agent-skill-authoring** | Author in-repo SKILL.md: frontmatter, validator, structure, writing-quality principles. |
| **node-inspect-debugger** | Debug Node.js via --inspect + Chrome DevTools Protocol CLI. |
| **plan** | Write an actionable markdown plan to `.hermes/plans/` — no execution. |
| **python-debugpy** | Debug Python: pdb REPL + debugpy remote (DAP). |
| **requesting-code-review** | Pre-commit review: security scan, quality gates, auto-fix. |
| **simplify-code** | Parallel 3-agent cleanup of recent code changes. |
| **spike** | Throwaway experiments to validate an idea before building. |
| **subagent-driven-development** | Execute plans via delegate_task subagents with 2-stage review. |
| **systematic-debugging** | 4-phase root cause debugging: understand bugs before fixing. |
| **test-driven-development** | TDD: enforce RED-GREEN-REFACTOR, tests before code. |
| **writing-plans** | Write implementation plans: bite-sized tasks, exact paths, complete code. |

### Misc (Hermes)
| Skill | Description |
|-------|-------------|
| **dogfood** | Exploratory QA of web apps: find bugs, evidence, reports. |
| **yuanbao** | Yuanbao (元宝) groups: @mention users, query info/members. |
| **summarize** | Summarize URLs or files with the summarize CLI (web, PDFs, images, audio, YouTube). |

---

## Paths Reference

| Tool | Skills Path | Config/MCPs Path |
|------|-------------|------------------|
| Claude Code | `~/.claude/skills/` | `~/.claude/.mcp.json`, `~/.claude/settings.json` |
| Shared (agents) | `~/.agents/skills/` | — |
| Grok | `~/.grok/skills/` | `~/.grok/config.toml` |
| Hermes | `~/.hermes/skills/` | `~/.hermes/config.yaml` |
| Codex | `~/.codex/skills/` → `~/.agents/skills/` | `~/.codex/config.toml` |
| Cursor | — | `~/.cursor/mcp.json` |
