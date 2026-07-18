# The AI Ecosystem Handbook

**A beginner-to-intermediate guide and long-term reference for developers, business users, students, and AI enthusiasts.**

*Last updated: 18 July 2026*

> [!IMPORTANT]
> **How to read this handbook.** The AI field changes monthly. Every model name, version number, and price below is date-stamped to **mid-July 2026**. Anything marked ⚠️ was drawn from secondary sources and should be re-verified before you rely on it. Discontinued or superseded products are marked 🪦. This document favors plain facts over marketing claims.

> [!NOTE]
> **Vocabulary used throughout.** This handbook is strict about four words that people mix up:
> - **Company** — an organization (e.g., *OpenAI*, *Anthropic*).
> - **Model** — the underlying neural network / weights (e.g., *GPT-5.6*, *Claude Opus 4.8*).
> - **Product** — an application people use, often wrapping one or more models (e.g., *ChatGPT*, *Claude Code*).
> - **Agent** — a product/system that plans and acts autonomously using tools, not just a single model call (e.g., *Codex*, *Devin*).

---

## Table of Contents

1. [AI Fundamentals](#1-ai-fundamentals)
2. [Common Misconceptions](#2-common-misconceptions)
3. [AI Companies and Their Ecosystems](#3-ai-companies-and-their-ecosystems)
4. [AI Agents](#4-ai-agents)
5. [AI Coding Tools](#5-ai-coding-tools)
6. [AI Search and Research Tools](#6-ai-search-and-research-tools)
7. [Image Generation](#7-image-generation)
8. [Video Generation](#8-video-generation)
9. [Voice AI](#9-voice-ai)
10. [Best AI by Task](#10-best-ai-by-task)
11. [Which AI Should I Use? (Decision Trees)](#11-which-ai-should-i-use-decision-trees)
12. [Pricing Overview](#12-pricing-overview)
13. [Current State of AI (Latest)](#13-current-state-of-ai-latest)
14. [Glossary (A–Z)](#14-glossary-az)
15. [Quick Cheat Sheets](#15-quick-cheat-sheets)

**Part II — Cost, Prompting & Efficiency** *(added 18 Jul 2026)*

16. [AI Pricing & Cost Optimization](#16-ai-pricing--cost-optimization)
17. [Token Optimization & Cost Saving](#17-token-optimization--cost-saving)
18. [Common Mistakes That Waste Tokens](#18-common-mistakes-that-waste-tokens)
19. [Prompt Engineering Best Practices](#19-prompt-engineering-best-practices)
20. [Choosing the Right Model](#20-choosing-the-right-model)
21. [AI Agents In Depth](#21-ai-agents-in-depth)
22. [Using AI Agents Efficiently](#22-using-ai-agents-efficiently)
23. [Cost Comparison Tables](#23-cost-comparison-tables)
24. [Provider-Specific Optimization](#24-provider-specific-optimization)
25. [Practical Workflows](#25-practical-workflows)
26. [Final Cheat Sheet](#26-final-cheat-sheet)

**Part III — Reference Maps** *(added 18 Jul 2026)*

27. [Product → Model → Agent Map](#27-product--model--agent-map)
28. [Product Pages: Available Models & Agents](#28-product-pages-available-models--agents)

> [!NOTE]
> **Callout legend used throughout this handbook:** ⚠️ *Warning* (limitation / common mistake) · 💡 *Tip* (helpful advice) · ✅ *Best Practice* (recommended workflow) · 🚀 *Pro Tip* (advanced technique) · 🧠 *Remember* (key concept people forget). Pricing and model availability marked ⚠️ change often — re-verify before relying on them.

---

## 1. AI Fundamentals

### What is Artificial Intelligence?

**Artificial Intelligence (AI)** is the broad field of building software that performs tasks we normally associate with human intelligence — recognizing images, understanding language, making decisions, planning. It is an umbrella term. Most of what people call "AI" today is a narrow subset called **machine learning**, where a system learns patterns from data instead of following hand-written rules.

*Example:* A spam filter that learns which emails are junk from millions of examples is AI. So is a self-driving car's lane detector, and so is ChatGPT — but they are very different technologies under one label.

### What is Generative AI?

**Generative AI** is the class of models that *create* new content — text, images, audio, video, code — rather than just classifying or predicting a label. It works by learning the statistical structure of its training data and then producing new samples that fit that structure.

*Example:* Ask a model "write a haiku about rain" and it generates novel text; ask an image model for "a red bicycle in the snow" and it paints a new picture. Neither is retrieved from a database — both are generated.

### What is an LLM?

A **Large Language Model (LLM)** is a generative AI model trained on enormous amounts of text to predict the next **token** (a word or word-fragment). By doing this billions of times, it learns grammar, facts, reasoning patterns, and style. Modern LLMs (GPT-5.6, Claude Opus 4.8, Gemini 3.x) are built on the **Transformer** architecture.

An LLM's core trick is deceptively simple: given some text, predict what comes next. Everything else — answering questions, writing code, translating — emerges from doing that extremely well.

*Example:* Given "The capital of France is," an LLM assigns very high probability to "Paris" and emits it.

### What is a Multimodal Model?

A **multimodal model** accepts and/or produces more than one type of data ("modality") — for example text **and** images **and** audio. A text-only model is *unimodal*; a model that can look at a photo and describe it, or listen to speech and answer, is *multimodal*.

*Example:* You upload a photo of a fridge's contents and ask "what can I cook?" — the model reads the image and replies in text. Gemini, GPT-5.6, and Claude are all multimodal to varying degrees.

### What is a Reasoning Model?

A **reasoning model** is an LLM trained to "think" before answering — spending extra computation to work through intermediate steps (a **chain of thought**) rather than answering instantly. This "test-time compute" dramatically improves performance on math, logic, and coding, at the cost of speed and price.

*Example:* Asked a hard math olympiad problem, a reasoning model internally drafts, checks, and revises a solution before giving the final answer — much like showing your work.

### What is an Embedding Model?

An **embedding model** converts text (or images) into a list of numbers — a **vector** — that captures meaning. Similar meanings produce nearby vectors. Embeddings are the backbone of semantic search, recommendation, and **RAG** (retrieval systems).

*Example:* "car," "automobile," and "vehicle" land close together in vector space, while "banana" is far away. A search engine can then find relevant documents by comparing vectors instead of matching exact words.

### What is an AI Agent?

An **AI agent** is a system that uses an LLM as its "brain" to autonomously pursue a goal across multiple steps: it plans, calls **tools** (search, code execution, APIs), observes results, and adjusts — looping until the task is done. A plain model answers once; an agent acts repeatedly.

*Example:* "Book me a table for four on Friday" → the agent checks a calendar, searches restaurants, calls a booking API, and confirms — several actions, not one reply.

### Key Distinctions

> [!NOTE]
> These five comparisons are the most commonly confused ideas in the whole field. Learn them and most marketing suddenly makes sense.

**AI Model vs AI Agent**

| | AI Model | AI Agent |
|---|---|---|
| **What it is** | The trained network (weights) that maps input → output | A system that *uses* a model to plan and act |
| **Behavior** | One request, one response | Loops: plan → act → observe → repeat |
| **Tools** | None by itself | Search, code, browsers, APIs, files |
| **Example** | GPT-5.6, Claude Opus 4.8 | Codex, Claude Code, Devin |

The model is the engine; the agent is the whole car built around it.

**LLM vs Chatbot**

An **LLM** is the underlying model. A **chatbot** is a *product* — a conversational interface wrapped around one or more LLMs, plus a system prompt, memory, safety layers, and often tools. ChatGPT is a chatbot; GPT-5.6 is the LLM inside it. You can build many different chatbots on the same LLM.

**AI Assistant vs AI Agent**

An **AI assistant** helps you *interactively* — you stay in the loop, ask, and it responds (Siri, a Copilot chat panel). An **AI agent** works *autonomously* toward a goal with minimal supervision, taking many actions on its own. The line is a spectrum: assistants suggest, agents execute. Many products (Copilot, ChatGPT) now offer both a chat "assistant" mode and an autonomous "agent" mode.

**Agent vs Workflow Automation**

| | Workflow Automation | AI Agent |
|---|---|---|
| **Logic** | Fixed, pre-defined steps (if-this-then-that) | Dynamic — the model decides the next step |
| **Flexibility** | Breaks if the situation changes | Adapts to new situations |
| **Tools** | Zapier, Make, n8n | Devin, Manus, Operator/ChatGPT Agent |
| **Predictability** | Very high | Lower (non-deterministic) |

Rule of thumb: if the steps never change, use automation; if the path must be figured out each time, use an agent. Many real systems combine both.

**Prompt Engineering vs Fine-tuning vs RAG**

Three different ways to make a model do what you want, from cheapest/lightest to heaviest:

| Technique | What it does | When to use | Cost/Effort |
|---|---|---|---|
| **Prompt engineering** | Carefully word the input (instructions, examples) | First thing to try; steering tone/format | Lowest |
| **RAG (Retrieval-Augmented Generation)** | Fetch relevant documents at query time and feed them to the model | Give the model *current* or *private* knowledge it wasn't trained on | Medium |
| **Fine-tuning** | Further-train the model's weights on your own data | Teach a durable new *skill/style*, not just facts | Highest |

*Example:* To build a support bot for your product — start with a good prompt; add **RAG** over your help-center docs so answers stay current; **fine-tune** only if you need a very specific voice or format the prompt can't reliably produce. RAG changes *what the model knows*; fine-tuning changes *how the model behaves*.

---

## 2. Common Misconceptions

> [!WARNING]
> Almost every item below is something confidently repeated online that is simply wrong. Getting these right will put you ahead of most casual commentary.

**"ChatGPT is GPT."** — *Incorrect.* **ChatGPT** is a product (a chatbot app). **GPT-5.6** and its predecessors are the *models* inside it. The same models are sold via API and power other products; ChatGPT also adds memory, tools, search, and safety layers that the raw model doesn't have. Confusing the app with the model is like confusing "Instagram" with "the camera."

**"Claude is an AI model."** — *Partly incorrect.* **Claude** is the *product family / brand* (the app, Claude Code, the API). The **models** are named Claude **Opus 4.8**, **Sonnet 5**, **Haiku 4.5**, and **Fable 5**. People say "Claude" as shorthand, but precisely speaking Claude is the product and Opus/Sonnet/Haiku/Fable are the models.

**"AI agents are smarter than models."** — *Incorrect.* An agent is not smarter than the model it runs on — it's the *same* model given tools and a loop. Agents accomplish more because they can act repeatedly and use external resources, but their reasoning ceiling is set by the underlying model. A weak model wrapped in an agent is still a weak reasoner.

**"Bigger models are always better."** — *Incorrect.* Bigger models cost more, run slower, and are often overkill. A well-chosen small or mid-size model frequently beats a giant one on a specific, well-scoped task — and does it faster and cheaper. In 2026 the industry deliberately routes most work to small models and escalates only hard steps to frontier models.

**"More parameters = better performance."** — *Incorrect.* Parameter count is one factor among many: data quality, training method, architecture (e.g., **Mixture-of-Experts**), and reasoning/test-time compute matter as much or more. Modern 8–30B models routinely outperform older 100B+ models. Parameters are a rough proxy, not a scoreboard.

**"AI remembers everything."** — *Incorrect.* By default an LLM has **no memory** between separate conversations — each request is stateless. Within one conversation it only "remembers" what fits in its **context window**. Products add memory features on top (stored notes, summaries), but that's engineering around the model, not an inherent property. Long chats can and do "forget" earlier details once they scroll out of context.

**"Local AI is always private."** — *Mostly true but not automatic.* Running a model on your own machine keeps prompts off third-party servers, which is a real privacy win. But "local" tools can still phone home for telemetry, updates, or optional cloud features, and some "local" apps route certain actions to the cloud. Privacy depends on the specific tool's configuration, not on the word "local."

**"Every AI searches the internet."** — *Incorrect.* By default most LLMs answer only from their frozen training data (with a **knowledge cutoff**) and cannot browse. Web access is a *separate feature* that must be enabled (a search tool or an agent). If it isn't on, the model is guessing from memory — a common source of outdated answers.

**"AI can replace all software developers."** — *Incorrect.* AI tools massively speed up coding — boilerplate, tests, refactors, prototypes — and change what a developer's day looks like. But building real systems still requires judgment: architecture, requirements, debugging subtle failures, security, and deciding *what* to build. Current agents are powerful assistants that need supervision, not autonomous replacements for engineering teams.

---

## 3. AI Companies and Their Ecosystems

> [!NOTE]
> This section separates **companies** (the org), their **models** (the weights), and their **products** (the apps). Model specs — context window, multimodality, coding, reasoning, speed, cost — are given as compact tables. All specifics are as of mid-July 2026 and marked ⚠️ where they came from secondary sources. "Cost level" is relative (💲 cheap → 💲💲💲💲 premium).

### OpenAI

**Overview.** The San Francisco lab that popularized generative AI with GPT and ChatGPT. Backed heavily by Microsoft; both a research lab and a large consumer/enterprise product company.

#### Models

**GPT-5.6 family** (released 9 July 2026 ⚠️) — three tiers sharing one architecture:

| Model | Purpose | Context | Multimodal | Coding | Reasoning | Speed | Cost |
|---|---|---|---|---|---|---|---|
| **GPT-5.6 "Sol"** | Flagship; complex reasoning & agentic coding | ~1M ⚠️ | Yes | Excellent | Excellent | Moderate | 💲💲💲💲 |
| **GPT-5.6 "Terra"** | Balanced everyday model | ~1M ⚠️ | Yes | Strong | Strong | Fast | 💲💲💲 |
| **GPT-5.6 "Luna"** | Most cost-efficient | ~1M ⚠️ | Yes | Good | Good | Very fast | 💲 |

- **Strengths:** top-tier reasoning (leads GPQA-style benchmarks ⚠️), strong agentic coding, token-efficient, huge ecosystem.
- **Weaknesses:** flagship is pricey and slower; closed weights; naming churn.
- **Best use cases:** hard reasoning, agentic coding, general assistant, high-volume tasks (Luna).
- 🪦 **Superseded:** GPT-5 (Aug 2025) and GPT-5.5 → folded into the 5.6 line.

#### AI Products

- **ChatGPT** — the flagship chatbot (web/mobile/desktop) with search, memory, data analysis, image input/output, and voice.
- **Codex** — OpenAI's agentic coding system (CLI, IDE extension, cloud, and inside ChatGPT).
- **Sora** — text-to-video model/product. 🪦 *The standalone consumer Sora app was discontinued 26 Apr 2026; Sora 2 continues via API, itself flagged for a possible sunset — verify.* ⚠️
- **Operator** — 🪦 *Discontinued 31 Aug 2025; folded into **ChatGPT Agent** (autonomous browsing/task execution).*
- **Deep Research** — agentic multi-source research mode inside ChatGPT (up to ~250 runs/mo on the top tier).
- **ChatGPT Atlas** — an agentic web browser (macOS-first) with an Agent Mode.

### Anthropic

**Overview.** A San Francisco AI-safety-focused lab founded by former OpenAI researchers. Known for the Claude family, a reliability/honesty focus, and for creating the **Model Context Protocol (MCP)**.

#### Models

Anthropic uses named tiers — **Haiku** (fast/cheap), **Sonnet** (balanced), **Opus** (most capable) — plus a new top **"Mythos" class**:

| Model | Purpose | Context | Multimodal | Coding | Reasoning | Speed | Cost |
|---|---|---|---|---|---|---|---|
| **Claude Fable 5** (Jun 2026) | New top "Mythos-class"; most capable | ~200K+ ⚠️ | Yes | Excellent | Excellent | Moderate | 💲💲💲💲 |
| **Claude Opus 4.8** (May 2026) | High-end reasoning & coding; honesty focus | ~200K | Yes | Excellent | Excellent | Moderate | 💲💲💲💲 |
| **Claude Sonnet 5** (Jun 2026) | Near-Opus quality at lower cost; default for Free/Pro | ~200K (1M enterprise) | Yes | Excellent | Strong | Fast | 💲💲 |
| **Claude Haiku 4.5** | Fastest/cheapest tier | ~200K | Yes | Good | Good | Very fast | 💲 |

- **Strengths:** leading coding (tops SWE-bench-style tests ⚠️), strong long-document synthesis, reliability/safety, big context.
- **Weaknesses:** Anthropic-only ecosystem; no first-party image/video generation.
- **Best use cases:** software engineering, careful analysis, long-context document work, agentic coding.

#### AI Products

- **Claude** — the chatbot (web/mobile/desktop) with web search, Research mode, and MCP connectors.
- **Claude Code** — a terminal-first agentic coding tool (also IDE and web), with subagents.

### Google DeepMind

**Overview.** Google's merged AI research org (DeepMind + Google Brain). Deep integration across Search, Android, Workspace, and Google Cloud.

#### Models

**Gemini** family. As of mid-2026 the current generation is **Gemini 3.5 / Omni** ⚠️ (3.5 Flash and Omni announced at I/O 2026; a 3.5 Pro sits at the top). Google is known for very large context windows.

| Model | Purpose | Context | Multimodal | Coding | Reasoning | Speed | Cost |
|---|---|---|---|---|---|---|---|
| **Gemini 3.5 Pro** ⚠️ | Flagship multimodal + reasoning | ~1M–2M | Yes (text/img/audio/video) | Excellent | Excellent | Moderate | 💲💲💲💲 |
| **Gemini 3.5 Flash** ⚠️ | Fast, cheap, agentic | ~1M | Yes | Strong | Strong | Very fast | 💲 |
| **Gemini Omni** ⚠️ | Any-input generative (→ incl. video out) | Large | Yes | — | — | Moderate | 💲💲💲 |
| **Gemini Spark** ⚠️ | On-device model for Android | Small | Partial | Basic | Basic | Instant | Free (device) |

- **Strengths:** enormous context, strong multimodality, tight Google ecosystem, competitive coding.
- **Weaknesses:** fast-moving naming; behavior varies across tiers.
- **Best use cases:** long documents/codebases, Google Workspace users, multimodal tasks.
- 🪦 **Superseded:** Gemini 3.1 Pro → 3.5.

#### AI Products

- **Gemini** — the assistant app + integration across Search (AI mode), Android, and Workspace.
- **NotebookLM** — a research/notes tool that grounds answers in *your* uploaded sources (and generates "Audio Overviews").
- **Jules** — an autonomous, asynchronous coding agent (GitHub-integrated).
- **Antigravity** — Google's agent-first developer platform (desktop IDE + `agy` CLI). 🪦 *replacing the older **Gemini CLI***. ⚠️
- **Veo / Imagen / Nano Banana** — video and image generation (see §7–8).

### xAI

**Overview.** Elon Musk's AI company, tightly integrated with the X platform and its own "Colossus" supercomputers.

#### Models

**Grok** family. Current release is **Grok 4.5** (~July 2026 ⚠️); Grok 5 is reportedly in training but **unreleased**.

| Model | Purpose | Context | Multimodal | Coding | Reasoning | Speed | Cost |
|---|---|---|---|---|---|---|---|
| **Grok 4.5** ⚠️ | Flagship coding/agentic/knowledge | ~500K ⚠️ | Yes | Strong–Excellent | Strong | Moderate | 💲💲💲 |
| **Grok 4.3** ⚠️ | Prior gen; video input, doc generation | Large | Yes | Strong | Strong | Fast | 💲💲 |

- **Strengths:** real-time knowledge via X, fast iteration, strong on recent events.
- **Weaknesses:** many public specs come from low-quality sources ⚠️; content moderation controversies.
- **Best use cases:** real-time/social-media context, current events, general chat + coding.

#### AI Products

- **Grok** — chatbot inside X and standalone apps.
- **Grok Build** — an app/coding builder surface. ⚠️

### Meta

**Overview.** Parent of Facebook/Instagram/WhatsApp. Historically the champion of *open-weight* models (Llama), now pivoting toward a proprietary "superintelligence" effort.

#### Models

| Model | Purpose | Context | Multimodal | Coding | Reasoning | Speed | Cost |
|---|---|---|---|---|---|---|---|
| **Muse Spark** ⚠️ (Apr 2026) | New **closed-weight** flagship from Meta Superintelligence Labs | ⚠️ | ⚠️ | ⚠️ | ⚠️ | ⚠️ | ⚠️ |
| **Llama 4 Scout / Maverick** (2025, open) | Open-weight MoE, natively multimodal | up to ~10M (Scout) | Yes | Strong | Strong | Fast | Free (open) |

- **Strengths:** Llama's open weights power a huge self-host ecosystem; giant context on Scout.
- **Weaknesses:** strategy in flux — the shift from open Llama to closed **Muse Spark** is a major change ⚠️.
- **Best use cases:** self-hosted/on-prem deployments (Llama), privacy-sensitive builds.

#### AI Products

- **Meta AI** — assistant embedded across WhatsApp, Instagram, Facebook, and Ray-Ban smart glasses.
- **Llama** — downloadable open-weight models.

### Mistral AI

**Overview.** A French lab and Europe's leading independent model maker, known for efficient open-weight models and the *Le Chat* assistant.

#### Models

| Model | Purpose | Context | Multimodal | Coding | Reasoning | Speed | Cost |
|---|---|---|---|---|---|---|---|
| **Mistral Large 3** ⚠️ (Dec 2025) | Flagship; large open-weight MoE (Apache 2.0) | Large | Partial | Strong | Strong | Fast | 💲💲 / Free (open) |
| **Mistral Small 4** ⚠️ (Mar 2026) | Efficient smaller MoE | Medium | Partial | Good | Good | Very fast | 💲 / Free |

- **Strengths:** strong open-weight options, permissive licensing, efficiency, European data-residency appeal.
- **Weaknesses:** slightly behind the very top on frontier reasoning.
- **Best use cases:** self-hosting, EU compliance, cost-sensitive deployments.

#### AI Products

- **Le Chat** — consumer/business assistant.
- **La Plateforme** — developer API.
- **Voxtral / Codestral** — speech and code-specialized models.

### Microsoft

**Overview.** Distributes AI at massive scale through Windows, Office/Microsoft 365, GitHub, and Azure. Long partnered with OpenAI; now also building its own **MAI** models to reduce dependence.

#### Models

**MAI** family (launched Jun 2026 ⚠️): **MAI-Thinking-1** (reasoning), **MAI-Code-1-Flash** (now default in GitHub Copilot for individual VS Code users), plus image/voice/transcription models. Microsoft also *serves* OpenAI, Anthropic, and others through Azure and Copilot.

- **Strengths:** unmatched distribution; model-agnostic platform; deep enterprise integration.
- **Weaknesses:** in-house models are new and less proven than OpenAI/Anthropic frontier models.
- **Best use cases:** enterprises already on Microsoft 365/Azure/GitHub.

#### AI Products

- **Copilot** — assistant across Microsoft 365 (Word, Excel, Outlook, Teams), Windows, and GitHub.
- **Microsoft Foundry / Azure AI** — platform to build with many models.

### Amazon

**Overview.** Cloud leader (AWS). Provides both its own **Nova** models and a marketplace of third-party models via **Bedrock**.

#### Models

**Nova 2** generation (from Dec 2025): **Nova 2 Lite** (cheap reasoning), **Nova 2 Pro** (multimodal reasoning agent), **Nova 2 Sonic** (speech-to-speech), **Nova 2 Omni** (multimodal).

- **Strengths:** cost-efficiency, tight AWS integration, speech models, agent tooling (Nova Act for browser automation).
- **Weaknesses:** not a frontier-reasoning leader; less consumer mindshare.
- **Best use cases:** AWS-native apps, cost-sensitive enterprise workloads, voice agents.

#### AI Products

- **Amazon Bedrock** — managed platform hosting Nova + many third-party models.
- **Nova Act / Nova Forge** — browser-automation agents and custom-model building.
- **Alexa+** — the LLM-upgraded Alexa assistant.

### Alibaba (Qwen)

**Overview.** Chinese tech giant; its **Qwen** models are among the most widely used, historically open-weight, now moving toward closed flagships.

#### Models

**Qwen 3.7** series (May–Jun 2026 ⚠️): **Qwen3.7-Max** (text flagship) and **Qwen3.7-Plus** (multimodal agent), ~1M context, API-only. Many earlier Qwen models remain **open-weight** and popular for self-hosting.

- **Strengths:** strong multilingual (200+ languages), large open-weight back-catalog, agent framework with MCP/tool-calling.
- **Weaknesses:** newest flagships are closed/API-only ⚠️; China-hosting considerations for some buyers.
- **Best use cases:** multilingual apps, self-hosting (older open Qwen), cost-sensitive agents.

#### AI Products

- **Qwen Chat** — assistant.
- **Alibaba Cloud Model Studio** — API/platform.

### DeepSeek

**Overview.** A Chinese lab that shook the industry in early 2025 by matching frontier reasoning at a fraction of the training cost, released as open weights.

#### Models

**DeepSeek V4** (Apr 2026 ⚠️): **V4-Pro** (quality/reasoning) and **V4-Flash** (low-latency), both ~1M context. Famous predecessors: **R1** (reasoning) and **V3**.

- **Strengths:** exceptional price/performance (among the cheapest APIs), strong reasoning, open weights.
- **Weaknesses:** data-hosting/compliance concerns for some organizations; capacity/rate limits at times.
- **Best use cases:** cost-sensitive reasoning and coding, self-hosting, high-volume inference.
- ⚠️ *A "DeepSeek R2" is widely rumored but **not** released as of mid-July 2026.*

#### AI Products

- **DeepSeek** app/chat and the **DeepSeek API**; downloadable open weights.

### Moonshot AI (Kimi)

**Overview.** A fast-rising Chinese lab (maker of **Kimi**), a leading open-weight player in 2026, known for very long context and agentic coding.

#### Models

- **Kimi K3** (Jul 2026 ⚠️) — flagship, ~1M context; debuted near the top of some leaderboards.
- **Kimi K2.6 / K2.7-Code** — general and agentic-coding models; "Agent Swarm" runs many parallel sub-agents. ⚠️

- **Strengths:** long context, strong agentic coding, competitive open weights, low cost.
- **Weaknesses:** many specs from leak/secondary sources ⚠️; smaller ecosystem outside China.
- **Best use cases:** long-context tasks, agentic coding, cost-sensitive open-weight deployments.

#### AI Products

- **Kimi** chatbot, **Kimi API**, and open weights.

### Cohere

**Overview.** An enterprise-focused lab (Toronto/US) specializing in secure, deployable models for business — RAG, search, and agents rather than consumer chat.

#### Models

**Command** family: **Command A+** (2026 flagship, open Apache-2.0 MoE, runs on ~2 GPUs), plus **Command R+** (RAG-optimized), and **Embed** / **Rerank** models for search.

- **Strengths:** enterprise RAG, citation/grounding, private deployment, multilingual, efficient hardware footprint.
- **Weaknesses:** not aimed at consumer chat or frontier-reasoning leaderboards.
- **Best use cases:** enterprise search, RAG, on-prem/VPC agents.

#### AI Products

- **North** — enterprise agent/work platform.
- **Command / Embed / Rerank** — models via API and private cloud.

### Perplexity

**Overview.** Not a foundation-model trainer — an **answer engine** that combines web search with LLMs to produce cited answers. Builds its own lightweight **Sonar** models on top of others.

#### Models

- **Sonar / Sonar Pro / Sonar Reasoning Pro / Sonar Deep Research** — search-grounded models optimized for fast, cited answers (Sonar runs on very fast inference hardware).

- **Strengths:** real-time, cited, verifiable answers; fast; good source transparency.
- **Weaknesses:** depends on underlying models; not for offline or private-data-only tasks by default.
- **Best use cases:** quick research with citations, current-events lookups, fact-finding.

#### AI Products

- **Perplexity** — the answer engine (Free/Pro/Max).
- **Labs** — generates dashboards, spreadsheets, slides, and simple web apps from a prompt.
- **Comet** — an agentic browser (now free).

### IBM

**Overview.** Enterprise incumbent focused on governed, auditable AI for regulated industries via **watsonx**.

#### Models

**Granite 4.1** (2026): open-weight (Apache-2.0), cryptographically signed enterprise models at 3B/8B/30B with up to ~512K context, plus Speech/Vision/Guardian variants.

- **Strengths:** governance, safety (Guardian), efficiency, transparency, on-prem.
- **Weaknesses:** not a frontier-capability leader; aimed at enterprise, not consumers.
- **Best use cases:** regulated industries, on-prem/governed deployments, tool-calling agents.

#### AI Products

- **watsonx.ai** — platform for building/governing models.
- **Granite** — open enterprise models.

### Hugging Face

**Overview.** Not a frontier-model lab but the **central hub** of the open-source AI ecosystem — the "GitHub of AI." Hosts hundreds of thousands of models, datasets, and demos.

- **Products:** the **Model/Dataset Hub**, **Spaces** (hosted demos), the **Transformers** library, and inference/training tools. If a model is open-weight, it is almost certainly on Hugging Face.
- **Best use cases:** finding, sharing, comparing, and deploying open models.

### Stability AI

**Overview.** Pioneer of open-source image generation with **Stable Diffusion**.

- **Models:** **Stable Diffusion 3.5** (Large 8B / Medium 2.5B) remains the flagship; no major new base model surfaced in 2026 ⚠️. Older **SDXL** is still the most-used community base.
- **Strengths:** the richest open ecosystem (LoRAs, ControlNet, inpainting); cheap local generation.
- **Weaknesses:** ceded the quality lead to Black Forest Labs / Midjourney; text rendering weaker.

### Black Forest Labs

**Overview.** A German lab (founded by original Stable Diffusion researchers) that became the open-weight image leader with **FLUX**.

- **Models:** **FLUX.2** (Nov 2025) in `[pro]`, `[flex]`, `[dev]` (open), and `[klein]` (on-device) variants; photorealistic up to 4 MP with strong prompt adherence and multi-reference consistency.
- **Strengths:** best open-weight photorealism, editing (FLUX Kontext line).
- **Best use cases:** high-quality local/self-hosted image generation and editing.

### Runway

**Overview.** A creative-AI company focused on professional **video** generation and editing tools for filmmakers.

- **Models/Products:** **Gen-4.5** ⚠️ text/image-to-video (5–10s clips, up to 4K, native audio, consistent characters), plus a suite of editing tools.
- **Best use cases:** commercial/cinematic video, ads, short-form social video.

### Midjourney

**Overview.** An independent, bootstrapped lab producing one of the most aesthetically admired **image** generators. No outside funding.

- **Models/Products:** **Midjourney V8.1** (default since Jun 2026 ⚠️) — best-in-class aesthetics/illustration/anime, native HD, inpainting ("Vary Region"), character consistency ("Omni Reference"), and image-to-video.
- **Weaknesses:** text rendering remains weak; primarily accessed via web app/Discord.
- **Best use cases:** art, concept design, illustration, anime, mood boards.

---

## 4. AI Agents

### What agents are

An **AI agent** wraps a model in a loop so it can pursue a goal over many steps, deciding its own actions. Where a chatbot answers, an agent *does* — writing files, running code, browsing, calling APIs — checking results and continuing until finished.

### How agents work — the four pillars

1. **Planning.** The agent breaks a goal into steps and decides an order. Advanced agents replan when something fails (e.g., ReAct: reason → act → observe → repeat).
2. **Tool use (function calling).** The agent calls external tools — a code runner, web search, a database, a file system, or any API — via structured **function calls**. **MCP (Model Context Protocol)** is the now-standard way to connect agents to tools/data.
3. **Memory.** Short-term memory is the **context window** (the current task). Long-term memory uses external stores (files, **vector databases**) so the agent can recall facts across steps or sessions.
4. **Reflection.** The agent reviews its own output — catching errors, running tests, critiquing a draft — and iterates. This "self-check" loop is a big reason agents outperform single calls.

**Multi-agent systems.** Several specialized agents collaborate — e.g., a "planner," a "coder," and a "reviewer" — coordinated by an orchestrator. This can improve quality on complex tasks but adds cost and complexity.

> [!NOTE]
> An agent is only as capable as (a) the model it runs on, (b) the tools it's given, and (c) how well its loop/prompting is engineered. Better tools and scaffolding often help more than swapping the model.

### Popular AI agents

| Agent | Description | Best for | Limitations |
|---|---|---|---|
| **Codex** (OpenAI) | GPT-5-class agentic coding across CLI, IDE, cloud, and ChatGPT | Parallel autonomous coding, long tool-call chains | Tied to OpenAI models + ChatGPT subscription; usage costs |
| **Claude Code** (Anthropic) | Terminal-first coding agent with subagents | Complex multi-file refactors, context-efficient engineering | Anthropic models only; no offline |
| **Cursor Agent** | Agent mode inside the Cursor IDE + cloud background agents | AI-native IDE workflows, parallel repo tasks | Cloud-centric; credit-based costs |
| **Devin** (Cognition) | Autonomous "AI software engineer," async end-to-end tasks | Fire-and-forget engineering tasks | Consumption (ACU) costs can escalate; needs supervision |
| **Manus** | General-purpose autonomous agent (research, browsing, code) | Broad multi-step tasks beyond coding | Credit burn; ⚠️ ownership/regulatory status contested |
| **OpenHands** (All Hands AI) | Open-source, model-agnostic coding-agent platform | Self-hosted / private autonomous agents | Setup effort; you supply model keys/cost |
| **OpenAI Operator** | 🪦 Discontinued (Aug 2025) → merged into **ChatGPT Agent** | (Historical) autonomous web tasks | No longer a standalone product |
| **Gemini CLI** (Google) | Open-source terminal agent, huge context, Search grounding | Whole-codebase context, generous free tier | 🪦 Being sunset in favor of **Antigravity** ⚠️ |
| **Jules** (Google) | Autonomous **async** coding agent, GitHub-integrated | Background "assign and forget" coding tasks | Bundled into Google AI plans; not standalone |
| **Windsurf** (Cognition) | Agentic IDE (Cascade); acquired by Cognition | AI-native IDE with full Claude access | Cloud-based; pricing less transparent ⚠️ |
| **Cline** | Open-source VS Code agent, **bring-your-own-key** | Private/flexible autonomous coding | You manage model keys/cost |
| **Roo Code** | 🪦 **Archived May 2026** (was a Cline fork) | (Historical) multi-mode coding | No longer maintained |
| **Aider** | Open-source terminal pair-programmer, git-first | CLI coding with automatic commits, any model | Terminal-only; no rich GUI |
| **Continue** | Open-source IDE assistant/agent, BYOK | Customizable in-IDE agent (VS Code/JetBrains) | ⚠️ reportedly acquired by Cursor |
| **Bolt** (StackBlitz) | In-browser AI full-stack app builder | Rapid full-stack web prototypes | Token costs can spike on big projects |
| **Lovable** | "Vibe-coding" app builder for non-developers | Fast AI-app prototypes without coding | Credit burn; struggles on complex logic |
| **Replit Agent** | Autonomous app builder in Replit's cloud (Agent 3) | End-to-end no/low-code app building + deploy | Effort-based cost; can fail on complex tasks |

---

## 5. AI Coding Tools

> [!NOTE]
> **"Uses own API?"** = the tool bills you through its own subscription vs. **BYOK** (bring your own API key). **Offline** = can run fully with local models. All details are mid-July 2026 ⚠️.

| Tool | Own API? | Multi-model? | Agent support? | IDE integration | Best language support | Pricing (2026) | Offline |
|---|---|---|---|---|---|---|---|
| **Cursor** | Own sub (BYOK optional) | Yes (+ own *Composer*) | Yes (Agent + cloud) | Standalone VS Code fork | All major (JS/TS, Python strong) | Free; Pro $20; Pro+ $60; Ultra $200 | Limited (local models) |
| **Windsurf** | Own sub | Yes (Claude focus) | Yes (Cascade) | Standalone (VS Code-based) | All major | Paid tiers ⚠️ | No |
| **VS Code Copilot** (GitHub) | Own sub (usage credits) | Yes (model picker) | Yes (Agent Mode + cloud agent) | VS Code, JetBrains, CLI | All major | Free; Pro $10; Pro+ $39; Business $19/seat | No |
| **Claude Code** | Sub or pay-per-token | Anthropic only | Yes (subagents) | CLI + VS Code/JetBrains | All major (esp. strong coding) | Pro $20; Max $100/$200 | No |
| **Cline** | **BYOK** | Yes | Yes | VS Code extension | All major | Free (pay provider) | **Yes** |
| **Roo Code** | 🪦 Archived May 2026 | — | — | (was VS Code) | — | — | — |
| **Aider** | **BYOK** | Yes (100+ models) | Yes (CLI, git-first) | Terminal (works beside any editor) | All major | Free (pay provider) | **Yes** |
| **Continue** | **BYOK** | Yes (100+, local) | Yes | VS Code, JetBrains, Neovim | All major | Free/open | **Yes** |
| **Zed** | BYOK / own | Yes (+ own *Zeta*) | Yes (parallel agents) | Native Rust editor (very fast) | All major (Rust/systems strong) | Free editor; paid AI tiers | Partial |
| **Warp** | Credits + BYOK | Yes | Yes (agentic terminal) | AI-native **terminal** (not IDE) | All major | Free; Build $20; Business $50/seat | No |

> [!TIP]
> **Choosing quickly:** want a polished all-in-one IDE → **Cursor** or **Windsurf**; already in VS Code → **Copilot** or **Cline**; live in the terminal → **Claude Code**, **Aider**, or **Warp**; need free + offline/private → **Cline**, **Aider**, or **Continue** with local models; want the fastest native editor → **Zed**.

---

## 6. AI Search and Research Tools

| Tool | What it is | Notable strength | Status 2026 |
|---|---|---|---|
| **Perplexity** (+ Labs) | Cited answer engine + deliverable generator | Best citation accuracy; fast deep research (3–10 min) | Active, expanding (Comet browser now free) |
| **ChatGPT Search / Deep Research** | Web search + agentic multi-source research in ChatGPT | Broadest ecosystem; deep polished reports (50–200 sources) | Active; also ChatGPT Atlas browser |
| **Gemini (Deep Research)** | Google-native research assistant | Best for Google Workspace/Drive workflows | Active |
| **Claude (Research mode)** | Agentic research over web + Workspace + MCP | Deep synthesis, due diligence, long documents | Active |
| **Genspark** | Autonomous "super agent" orchestrating many LLMs + tools | End-to-end task automation (reports, slides, even calls) | Active, fast-growing |
| **You.com** | Multi-mode AI search workspace | Connected search → write → code | Active (lower profile) |
| **Phind** | (Developer-focused AI search) | — | 🪦 **Shut down Jan 2026** |
| **Kagi AI** | Privacy-first, subscription search + assistant | No ads/tracking; paid-only | Active |
| **Deep Research (cross-lab)** | Agentic mode in OpenAI/Gemini/Claude/Perplexity/Grok | Multi-source cited reports in minutes | Standard feature across labs |

**Which is best for…**

- **Academic research:** ChatGPT Deep Research or Claude Research (thorough, well-synthesized, cited) — always verify primary sources.
- **Coding:** Claude / ChatGPT (with search); Phind is gone 🪦.
- **Current news:** Perplexity or Grok (real-time, cited); Gemini via Google.
- **Business / market analysis:** Gemini Deep Research or Perplexity Labs (dashboards/reports).
- **Medical information:** Perplexity or Claude for cited, cautious summaries — **not a substitute for a clinician**; verify against primary medical sources.
- **Legal information:** Claude or ChatGPT for general explanation with citations — **not legal advice**; laws vary by jurisdiction and change; confirm with primary sources or a lawyer.

> [!WARNING]
> AI search tools still hallucinate citations and can misread sources. For anything consequential (medical, legal, financial, academic), treat AI output as a **starting point** and verify against the original source.

---

## 7. Image Generation

| Tool | Current ver. (2026) | Realism | Text rendering | Logos | Product mockups | Anime | Illustration | Editing / Inpainting |
|---|---|---|---|---|---|---|---|---|
| **GPT Image** (OpenAI) | GPT Image 2 ⚠️ | Excellent | **Best-in-class** | Strong | Strong | Good | Strong | Full conversational edit/inpaint |
| **Midjourney** | V8.1 ⚠️ | Excellent | Weak | Fair | Fair | **Excellent** | **Excellent** | Vary Region, Omni Reference |
| **Flux** (BFL) | FLUX.2 | **Excellent** (open lead) | Strong | Good | Strong | Good | Strong | FLUX Kontext editing |
| **Stable Diffusion** | SD 3.5 | Good | Weak | Fair | Fair | Good (LoRAs) | Good | **Most mature** (ControlNet/inpaint) |
| **Ideogram** | 3.0 ⚠️ | Strong | **Excellent** | **Excellent** | Strong | Fair | Good | Magic Fill / Extend |
| **Adobe Firefly** | Image 4 | Strong | Strong | Strong | **Strong** | Fair | Strong | Deep Photoshop integration |
| **Recraft** | V4.1 ⚠️ | Strong | Strong | **Excellent (real SVG)** | **Excellent** | Fair | Strong (design) | Design-oriented editing |
| **Imagen** (Google) | 🪦 Imagen 4 → **Nano Banana** (Gemini image) | Excellent | Strong | Strong | Strong | Good | Strong | Gemini-native editing |

> [!NOTE]
> **Google's current image model is the Gemini-native "Nano Banana" family**, not Imagen 4 — Imagen 4 endpoints are being deprecated (shutdown ~Aug 2026 ⚠️).

**Quick picks:** photoreal + accurate text → **GPT Image** or **Ideogram**; art/illustration/anime → **Midjourney**; open-weight/self-host → **Flux** or **Stable Diffusion**; logos/vectors/design → **Recraft** or **Ideogram**; commercially-safe + Photoshop → **Adobe Firefly**.

---

## 8. Video Generation

| Tool | Current ver. ⚠️ | Max clip | Resolution | Native audio? | Strengths |
|---|---|---|---|---|---|
| **Veo** (Google) | Veo 3.1 | 4–8s native (60s+ via extend) | up to 4K | **Yes** (dialogue/SFX) | Best audio+video sync, realism, enterprise access |
| **Sora** (OpenAI) | Sora 2 | ~25s | HD | **Yes** | Controllability, world persistence, "Cameo" self-insert. 🪦 *consumer app closed Apr 2026* |
| **Runway** | Gen-4.5 | 5 or 10s | up to 4K | Yes (+lip-sync) | Cinematic/commercial, consistent characters |
| **Kling** (Kuaishou) | Kling 3.0 | 3–15s (up to 3 min via extend) | up to 4K/60fps | Yes | Strong motion/physics realism |
| **Pika** | 2.2 (2.5 emerging) ⚠️ | 5–10s | 720p–1080p | Limited/None ⚠️ | Creative effects (Pikaffects, keyframes) |
| **Luma Dream Machine** | Ray 3 / Ray 3.14 | Short clips | up to 1080p (HDR on Ray 3) | Partial | Cinematic lighting, filmmaking workflow |
| **Hailuo** (MiniMax) | Hailuo 02 / 2.3 ⚠️ | up to 10s | 1080p | Limited ⚠️ | Physics realism, budget-friendly, free tier |

**Quick picks:** best all-round + audio → **Veo**; most controllable/creative → **Sora** (access permitting); professional/commercial → **Runway** or **Kling**; social/effects → **Pika**; budget → **Hailuo**.

---

## 9. Voice AI

| Tool | Current offering ⚠️ | Strengths | Best use cases |
|---|---|---|---|
| **ElevenLabs** | Eleven v3 | Most expressive TTS; audio tags; 70+ languages; multi-speaker; STT (Scribe) | Audiobooks, dubbing, dramatic VO, agents |
| **OpenAI Voice** | gpt-realtime-2.1 (+ mini) | Low-latency voice agents, reliable interruption, live translation | Production voice agents, translation |
| **Google** | Gemini Flash TTS / Chirp 3 | 70+ languages, multi-speaker, voice cloning (gated) | Enterprise/Cloud TTS, multilingual |
| **Cartesia** | Sonic 3.5 | Very low latency (SSM architecture), natural, instant cloning | Real-time conversational agents |
| **PlayHT / PlayAI** | PlayHT 3.0 (+ Mini) | 800+ voices, 140+ languages, low-latency streaming | Podcasts, audiobooks, marketing, agents |

**Quick picks:** most expressive/creative → **ElevenLabs**; lowest-latency agents → **Cartesia** or **OpenAI Voice**; multilingual scale → **PlayHT** or **Google**.

---

## 10. Best AI by Task

> [!NOTE]
> Recommendations reflect mid-July 2026 and are opinions grounded in current benchmarks and common usage — not absolute truth. "Best free" means a usable free tier. Re-verify before committing money.

| Task | Best overall | Best free | Best paid | Fastest | Highest quality |
|---|---|---|---|---|---|
| **Writing** | Claude (Opus 4.8) | Claude / ChatGPT free | ChatGPT Pro / Claude Max | Gemini Flash | Claude Opus 4.8 |
| **Coding** | Claude Code + Claude Opus 4.8 | Gemini CLI / Cline (BYOK) | Claude Max / Cursor Ultra | Gemini Flash / Grok | Claude Opus 4.8 / GPT-5.6 Sol |
| **Research** | ChatGPT Deep Research | Perplexity free | Perplexity Max / ChatGPT Pro | Perplexity (Sonar) | Claude / ChatGPT Deep Research |
| **Math** | GPT-5.6 (Sol) reasoning | DeepSeek (web) | ChatGPT Pro / Gemini Ultra | — | GPT-5.6 Sol / Gemini 3.5 Pro |
| **Data analysis** | ChatGPT (Advanced Data Analysis) | Gemini free | ChatGPT Pro | Gemini Flash | Claude / GPT-5.6 |
| **Business** | Gemini (Workspace) / Copilot (M365) | Gemini free | Copilot / Gemini Ultra | Gemini Flash | Gemini 3.5 Pro / Claude |
| **Marketing** | ChatGPT / Claude | ChatGPT free | ChatGPT Pro | Gemini Flash | Claude Opus 4.8 |
| **Graphic design** | GPT Image / Recraft | Ideogram free / SD (local) | Midjourney / Adobe Firefly | GPT Image | Midjourney V8.1 |
| **Video editing** | Runway | Kling free / Hailuo free | Veo (via Gemini Ultra) | Hailuo | Veo 3.1 / Sora 2 |
| **Presentations** | Gamma / Genspark Slides | Gamma free | Perplexity Labs / Copilot | Gemini | Claude/GPT for content + design tool |
| **Automation** | ChatGPT Agent / Manus | n8n (self-host) | Devin / Zapier AI | — | Claude Code (agentic) |
| **Translation** | DeepL / Gemini | Google Translate | DeepL Pro | Google | Gemini 3.5 Pro / Claude |
| **Learning** | Claude / ChatGPT + NotebookLM | NotebookLM / Claude free | ChatGPT Pro | Gemini Flash | Claude Opus 4.8 |
| **Medical** ⚠️ | Claude / ChatGPT (verify!) | Perplexity free | OpenEvidence / ChatGPT Pro | — | Claude Opus 4.8 |
| **Legal** ⚠️ | Claude / ChatGPT (verify!) | Perplexity free | Harvey / CoCounsel (pro) | — | Claude Opus 4.8 |
| **Finance** ⚠️ | ChatGPT / Claude (verify!) | Perplexity free | ChatGPT Pro + data tools | Gemini Flash | GPT-5.6 Sol / Claude |

> [!WARNING]
> For **medical, legal, and financial** tasks, AI provides general information only. It is **not** a doctor, lawyer, or financial adviser; it can be confidently wrong; always verify with a qualified professional and primary sources.

---

## 11. Which AI Should I Use? (Decision Trees)

**"I need help coding."**

```
Are you a developer working in a codebase?
├─ Yes → Want a full IDE?
│        ├─ Yes → Cursor or Windsurf
│        └─ No, I live in the terminal → Claude Code (or Aider/Warp)
│        └─ Already in VS Code → GitHub Copilot or Cline
└─ No / non-coder building an app → Lovable, Bolt, or Replit Agent
Need it free & private/offline? → Cline, Aider, or Continue with local models
```

**"I need to write."**

```
What kind of writing?
├─ Long-form / nuanced / careful tone → Claude (Opus 4.8)
├─ Quick drafts / brainstorming → ChatGPT or Gemini (free)
├─ Marketing copy at volume → ChatGPT / Claude
└─ Inside Google Docs/Office → Gemini (Workspace) / Copilot (M365)
```

**"I need research."**

```
How deep?
├─ Quick, cited answer → Perplexity
├─ Deep multi-source report → ChatGPT Deep Research or Claude Research
├─ Current news / real-time → Perplexity or Grok
└─ Grounded in MY documents → NotebookLM (or Claude with your files)
```

**"I need automation."**

```
Are the steps fixed and predictable?
├─ Yes → Workflow automation (Zapier, Make, n8n)
└─ No, steps must be decided each run →
     ├─ Coding/engineering tasks → Claude Code, Codex, or Devin
     ├─ General web/computer tasks → ChatGPT Agent or Manus
     └─ Self-hosted / private → OpenHands
```

**"I need images."**

```
What style?
├─ Photoreal + accurate text → GPT Image or Ideogram
├─ Art / illustration / anime → Midjourney
├─ Logos / vectors / design mockups → Recraft or Ideogram
├─ Commercially safe (licensed) → Adobe Firefly
└─ Open-weight / local / free → Flux or Stable Diffusion
```

**"I need videos."**

```
What's the priority?
├─ Best all-round + synced audio → Veo
├─ Maximum control / creativity → Sora (if accessible)
├─ Professional / commercial look → Runway or Kling
├─ Fun effects / social clips → Pika
└─ Budget / free tier → Hailuo or Kling free
```

---

## 12. Pricing Overview

> [!NOTE]
> Consumer prices are USD/month, mid-July 2026 ⚠️. Higher tiers mostly buy **more usage**, not exclusive intelligence. API prices are per **1M tokens** (input / output) and change often — treat as ballpark.

### Consumer subscriptions

| Provider | Free | Mid ("Plus/Pro") | High ("Pro/Max/Ultra") |
|---|---|---|---|
| **ChatGPT** | $0 | Plus **$20** | Pro **$100** (5×) / **$200** (20×) |
| **Claude** | $0 (Sonnet 5) | Pro **$20** | Max **$100** (5×) / **$200** (20×) |
| **Gemini / Google AI** | $0 | AI Pro **$19.99** | AI Ultra **$99.99** / **$200** ⚠️ |
| **Perplexity** | $0 | Pro **$20** | Max **$200** |

### API pricing (per 1M tokens, input / output) ⚠️

| Model | Input | Output | Notes |
|---|---|---|---|
| **GPT-5.6 Sol** | ~$5 | ~$30 | Terra ~$2.50/$15; Luna ~$1/$6; ~1M context |
| **Claude Opus 4.8** | ~$5 | ~$25 | Sonnet 5 cheaper (~$2 input) |
| **Gemini 3.x Flash** | ~$0.50 | ~$3 | Flash-Lite ~$0.10/$0.40 |
| **DeepSeek V4** | ~$0.14–0.27 | ~$0.28–1.10 | Among the cheapest frontier-class APIs |

> [!TIP]
> **Cost-saving patterns:** cache repeated prompts (often ~90% cheaper on cached input); route easy calls to small/cheap models and escalate only hard steps to a flagship; for high volume or privacy, consider open-weight models (Llama, Qwen, DeepSeek, Mistral) self-hosted.

---

## 13. Current State of AI (Latest)

*Snapshot as of 18 July 2026. ⚠️ Much of this moves monthly.*

**Current leading models (leadership is task-dependent — there is no single "best").**

- **Reasoning:** GPT-5.6 "Sol" and Claude Opus 4.8 trade the top spots; Gemini 3.5 Pro close behind. ⚠️
- **Coding:** Claude Opus 4.8 and GPT-5.6 lead software-engineering benchmarks; Gemini strong on very large codebases. ⚠️
- **Anthropic's new top tier:** Claude **Fable 5** (a new "Mythos" class above Opus). ⚠️
- **Open-weight:** DeepSeek V4, Qwen (older open models), Llama 4, Mistral Large 3, and Kimi K3 lead the open field; best price/performance often DeepSeek. ⚠️

**Current leading agents.**

- **Coding:** Codex (OpenAI), Claude Code (Anthropic), Cursor, plus Gemini's Antigravity and Grok Build rising. ⚠️
- **General/computer use:** ChatGPT Agent (ex-Operator), Manus, Genspark.

**Current trends (last 6–12 months).**

1. **Agentic AI went mainstream** — the industry shifted from "answer questions" to "complete work." A large majority of new enterprise AI features now embed at least one agent. ⚠️
2. **MCP (Model Context Protocol) became the universal standard** for connecting agents to tools and data, with first-party support across OpenAI, Google, Microsoft, GitHub, and more; now under open governance. ⚠️
3. **Reasoning / test-time compute** is a primary axis of improvement — "thinking longer" often beats making the base model bigger.
4. **Inference got much cheaper** — roughly an order-of-magnitude cost drop for comparable capability over ~12 months.
5. **Small models + routing** — 1–12B models handle most agent steps; frontier models are reserved for the hard parts.
6. **On-device / edge AI** — distillation and quantization pushed capable models onto phones and laptops (e.g., Gemini Spark, FLUX klein).
7. **Agentic browsers** — ChatGPT Atlas and Perplexity Comet execute multi-step tasks, not just render pages.

**What changed recently (notable moves).**

- OpenAI shipped the **GPT-5.6** family (Sol/Terra/Luna). ⚠️
- Anthropic added **Fable 5**, **Opus 4.8**, and **Sonnet 5**.
- Google moved to **Gemini 3.5 / Omni**, and is **replacing Gemini CLI with Antigravity**; **Imagen 4** is being deprecated for the Gemini-native "Nano Banana" image family. ⚠️
- **Windsurf** was acquired by **Cognition** (makers of Devin). **Roo Code** was **archived**. **Phind** and **OpenAI Operator** were **discontinued** (Operator → ChatGPT Agent). **Manus**'s ownership is contested. ⚠️
- Meta pivoted toward a **closed** flagship (**Muse Spark**), a big departure from open Llama. ⚠️

---

## 14. Glossary (A–Z)

**Agent** — A system that uses a model to plan and take actions with tools over multiple steps toward a goal.

**Chain of Thought (CoT)** — A model working through intermediate reasoning steps before answering; improves accuracy on hard problems.

**Context Window** — The maximum amount of text (in **tokens**) a model can consider at once — its short-term working memory. Exceed it and earlier content is dropped.

**Embedding** — A numeric vector representing the meaning of text/image; similar meanings sit close together. Powers semantic search and RAG.

**Fine-tuning** — Further-training a model's weights on custom data to durably change its behavior, style, or skills.

**Function Calling** — A model emitting a structured request to run an external function/tool (e.g., `get_weather(city)`), enabling actions. See **Tool Calling**.

**Hallucination** — When a model states something false or fabricated with confidence; a fundamental limitation, mitigated (not eliminated) by RAG, tools, and verification.

**Inference** — Running a trained model to produce output (as opposed to *training* it). Your API/subscription cost is mostly inference cost.

**Knowledge Cutoff** — The date after which a model has no built-in knowledge; anything newer requires web/tools.

**LLM (Large Language Model)** — A model trained on massive text to predict the next token; the core of modern chatbots.

**MCP (Model Context Protocol)** — An open standard (originated by Anthropic) for connecting AI agents to external tools and data sources; the 2026 industry default.

**MoE (Mixture-of-Experts)** — An architecture where only a subset of the network ("experts") activates per token, giving large capacity at lower compute. "Active parameters" ≪ "total parameters."

**Multimodal** — A model that handles more than one data type (text, image, audio, video).

**Parameter** — A learned weight in the network. Counts (e.g., 8B, 671B) roughly indicate capacity but don't alone determine quality.

**Prompt** — The input/instructions you give a model.

**Prompt Engineering** — Crafting prompts (instructions, examples, structure) to get better outputs — the cheapest way to steer a model.

**RAG (Retrieval-Augmented Generation)** — Fetching relevant documents at query time and feeding them to the model so it can answer with current or private knowledge.

**Reasoning (Model)** — A model that spends extra "thinking" compute at inference to solve harder problems (see **Chain of Thought**, **test-time compute**).

**Reflection** — An agent reviewing and correcting its own output (e.g., running tests, self-critique) before finalizing.

**RLHF (Reinforcement Learning from Human Feedback)** — A training method that aligns a model with human preferences using human ratings; a key reason chatbots are helpful and polite.

**System Prompt** — Hidden top-level instructions that set a model's role, rules, and behavior for a session, above the user's messages.

**Temperature** — A sampling setting controlling randomness: low = focused/deterministic, high = creative/varied.

**Token** — The unit of text a model reads/writes — roughly ¾ of a word in English. Context windows and pricing are measured in tokens.

**Tool Calling** — An agent invoking external tools (search, code, APIs, files) to act in the world; see **Function Calling** and **MCP**.

**Top-p (Nucleus Sampling)** — An alternative to temperature: sample from the smallest set of tokens whose probabilities sum to *p*, trimming unlikely options.

**Transformer** — The neural-network architecture (2017, "Attention Is All You Need") underlying virtually all modern LLMs; its **attention** mechanism weighs how tokens relate.

**Vector Database** — A store optimized for embeddings, enabling fast similarity search over meaning; the backbone of RAG and long-term agent memory.

**Workflow (Automation)** — A fixed, predefined sequence of steps (if-this-then-that). Contrast with an **agent**, which decides steps dynamically.

---

## 15. Quick Cheat Sheets

> [!NOTE]
> Fast answers for common questions, mid-July 2026 ⚠️. When two options are listed, the first is the more common default.

**Which AI for coding?**
Claude Code / Claude Opus 4.8 for engineering quality · Cursor for an AI-native IDE · GitHub Copilot inside VS Code · Cline / Aider for free + BYOK + offline · Codex for parallel autonomous coding.

**Which AI for images?**
GPT Image or Ideogram (text/photoreal) · Midjourney (art/anime) · Recraft (logos/vectors/mockups) · Adobe Firefly (commercially safe) · Flux / Stable Diffusion (open-weight/local).

**Which AI for research?**
Perplexity (quick + cited) · ChatGPT / Claude Deep Research (deep reports) · Grok (real-time news) · NotebookLM (your own documents).

**Which AI for business?**
Gemini (Google Workspace) · Copilot (Microsoft 365) · Claude (analysis/writing) · Perplexity Labs (dashboards/decks).

**Which AI is fastest?**
Small/flash tiers: Gemini 3.5 Flash, GPT-5.6 Luna, Claude Haiku 4.5, DeepSeek V4-Flash. For search answers, Perplexity Sonar.

**Which AI has the biggest context?**
Gemini (~1–2M tokens) and Llama 4 Scout (up to ~10M, open) lead; most flagships are ~200K–1M.

**Which AI is cheapest?**
Open-weight self-hosted (Llama, Qwen, Mistral, DeepSeek) is cheapest at scale; among APIs, DeepSeek V4 and Gemini Flash-Lite. Free tiers: Gemini, ChatGPT, Claude, Perplexity.

**Which AI has the best reasoning?**
GPT-5.6 "Sol" and Claude Opus 4.8 are at the top; Gemini 3.5 Pro and Claude Fable 5 are close. ⚠️

---

# Part II — Cost, Prompting & Efficiency

> [!NOTE]
> This half of the handbook is practical and actionable. It assumes you understand the concepts in Part I (see [§1 Fundamentals](#1-ai-fundamentals) and [§14 Glossary](#14-glossary-az)). All prices are **approximate, mid-July 2026, and change often** — treat them as ratios, not quotes.

---

## 16. AI Pricing & Cost Optimization

Almost every paid AI API bills by the **token** — roughly ¾ of a word (see [Glossary](#14-glossary-az)). You pay for what goes *in* and what comes *out*, so the same question can cost wildly different amounts depending on how much text surrounds it.

### How AI Billing Works

| Cost component | What it is | Typical relative cost | Notes |
|---|---|---|---|
| **Input tokens** | Everything you send (prompt + history + files) | Baseline (1×) | Grows every turn as history accumulates |
| **Output tokens** | Everything the model generates | ~4–6× input price | The expensive half — long answers cost most |
| **Cached input tokens** | Repeated input the provider has "remembered" | ~10% of normal input (≈90% off) | Only for identical, recent prefixes |
| **Context-window usage** | Total tokens held in a single request | Scales linearly with size | A 200K-token request costs ~100× a 2K one |
| **Thinking / reasoning tokens** | Hidden chain-of-thought a reasoning model generates | Billed as **output** | Can be 2–10× the visible answer's length |
| **Image generation** | Per-image, by resolution/quality | ~$0.01–$0.20 / image | Not token-based; "HD" and 4K cost more |
| **Video generation** | Per-second of output | ~$0.10–$0.75 / second | The most expensive modality by far |
| **Audio (TTS/STT)** | Per-character (TTS) or per-minute (STT) | ~$0.10–$0.30 / min | Voice agents add real-time premiums |
| **Tool usage** | Web search, code execution, retrieval calls | Per-call fees + the tokens they return | Search results are billed as input tokens |

> [!IMPORTANT]
> **Output is the costly side, and reasoning tokens are billed as output.** A reasoning model that "thinks" for 3,000 hidden tokens to give a 200-token answer bills you for ~3,200 output tokens. This is why using a reasoning model for a trivial task is so wasteful (see [§17](#17-token-optimization--cost-saving)).

### Approximate API prices (per 1M tokens, input / output) ⚠️

| Model | Input | Output | Cached input |
|---|---|---|---|
| **GPT-5.6 Sol** | ~$5 | ~$30 | ~$0.50 |
| **GPT-5.6 Terra / Luna** | ~$2.50 / ~$1 | ~$15 / ~$6 | ~90% off |
| **Claude Opus 4.8** | ~$5 | ~$25 | ~$0.50 |
| **Claude Sonnet 5** | ~$2 | ~$10 | ~90% off |
| **Gemini 3.x Flash / Flash-Lite** | ~$0.50 / ~$0.10 | ~$3 / ~$0.40 | ~90% off |
| **DeepSeek V4** | ~$0.14–0.27 | ~$0.28–1.10 | Automatic on hits |

*The cheapest frontier-class API (DeepSeek) is ~30–50× cheaper per token than the priciest flagship. Choosing the right model is the single biggest lever on your bill.*

### API vs Chat subscription pricing

There are two ways to pay, and mixing them up wastes money:

- **Chat subscription** (ChatGPT Plus $20, Claude Pro $20, etc.) — a **flat monthly fee** for a person using the app. Best when *one human* is chatting interactively. You can't easily predict per-message cost, but you also can't get a surprise bill.
- **API / pay-as-you-go** — billed **per token**, no seat. Best when *software* calls the model (apps, agents, batch jobs, many users). Costs scale with usage and can spike.

> [!TIP] 💡 Tip
> If you're a single user chatting all day, a **subscription is almost always cheaper** than the API. If you're building a product or running agents, the **API** is the only sane option — but set a spending cap.

### Hidden costs users often overlook

- **Conversation history is re-sent every turn.** By message 30, you may be paying to process 20,000 tokens of prior chat *on every new question*. (Fix: [summarize/trim history](#17-token-optimization--cost-saving).)
- **Reasoning tokens you never see** still bill as output.
- **System prompts and tool definitions** count as input on *every* call — a 2,000-token system prompt across 10,000 calls is 20M input tokens.
- **Retrieved search/RAG chunks** are input tokens; pulling 20 documents "just in case" is expensive.
- **Failed/looping agent steps** bill fully even when the run produces nothing useful (see [§22](#22-using-ai-agents-efficiently)).
- **Retries on errors** silently double cost.

> [!WARNING] ⚠️ Warning
> A common shock: "vibe-coding" app builders and autonomous agents bill by token *behind a friendly UI*. Users have reported four-figure bills from a single afternoon because an agent looped or re-read a large codebase repeatedly. Always set spend caps and watch usage dashboards.

**Real-world example.** You paste a 40-page contract (≈30,000 tokens) and ask 10 follow-up questions in one chat. If the document rides along in context every turn, you pay ~30,000 input tokens × 10 = **300,000 input tokens** just for the document — before any answers. With **RAG** (retrieve only the relevant clause per question), you might send ~2,000 tokens per turn instead: **~20,000 total**, a ~15× saving.

---

## 17. Token Optimization & Cost Saving

You can usually cut AI costs **50–90%** without hurting quality — mostly by sending less and choosing the right model. Each practice below lists *why it saves*, *rough savings*, *when to use*, and *drawbacks*.

> [!NOTE]
> Savings percentages are directional estimates, not guarantees — they depend on your baseline habits.

**1. Write concise prompts.** *Why:* fewer input tokens per call. *Savings:* 10–30% on input. *When:* always. *Drawback:* under-specifying can cause re-asks — be concise, not vague.

**2. Avoid unnecessary context.** *Why:* every extra paragraph, file, or example is billed. *Savings:* 20–60% when you were over-stuffing. *When:* whenever you paste "for safety." *Drawback:* cutting genuinely needed context causes wrong answers.

**3. Reuse context effectively (caching).** *Why:* cached input is ~90% cheaper. *Savings:* up to 90% on the repeated prefix. *When:* stable system prompts, long docs reused across calls. *Drawback:* caches expire quickly and require identical prefixes.

**4. Split large tasks into stages.** *Why:* a small model handles the easy stages; only the hard stage hits a premium model. *Savings:* 30–70%. *When:* multi-step jobs (extract → analyze → write). *Drawback:* more orchestration to build.

**5. Use cheaper models for simple work.** *Why:* flash/mini tiers are 5–30× cheaper. *Savings:* 70–95% on those tasks. *When:* classification, formatting, extraction, simple Q&A. *Drawback:* weaker on hard reasoning — know the line.

**6. Escalate only difficult tasks to premium reasoning models.** *Why:* reasoning tokens are pricey; reserve them. *Savings:* huge on mixed workloads. *When:* route by difficulty (a "router" checks first). *Drawback:* misrouting sends hard tasks to weak models.

**7. Use caching when available.** *Why:* see #3 — providers auto-discount repeated prefixes. *Savings:* up to 90%. *When:* agents, chatbots with fixed instructions. *Drawback:* provider-specific rules.

**8. Use RAG instead of re-pasting documents.** *Why:* retrieve only relevant chunks vs. the whole file each turn. *Savings:* 10–20× on document-heavy chats. *When:* knowledge bases, long PDFs, repeated queries. *Drawback:* retrieval setup + occasional missed context.

**9. Compress conversation history.** *Why:* old turns re-sent every message add up fast. *Savings:* 30–80% in long chats. *When:* conversations past ~15–20 turns. *Drawback:* aggressive trimming loses detail.

**10. Summarize previous chats.** *Why:* replace 10,000 tokens of history with a 500-token summary. *Savings:* up to 90% of history cost. *When:* long-running sessions/agents. *Drawback:* summary may drop a needed fact.

**11. Use structured outputs (JSON/schema).** *Why:* the model stops writing chatty filler; shorter, parseable output. *Savings:* 20–50% on output. *When:* app pipelines, data extraction. *Drawback:* less natural for human-facing prose.

**12. Choose the correct context size.** *Why:* you pay for the window you fill, not the max available. *Savings:* proportional. *When:* always — don't dump a whole repo for a one-file question. *Drawback:* too little context → wrong answers.

**13. Know when *not* to use reasoning models.** *Why:* reasoning burns hidden thinking tokens. *Savings:* 3–10× on trivial tasks. *When:* formatting, lookups, simple rewrites, chit-chat. *Drawback:* using a fast model on a genuinely hard proof will fail — match model to difficulty.

> [!TIP] ✅ Best Practice
> The highest-leverage habit is **model routing**: default everything to a cheap fast model, and escalate to a premium reasoning model only when the task is genuinely hard. This one pattern often beats every other optimization combined.

> [!NOTE] 🧠 Remember
> Output tokens (including hidden reasoning) usually dominate the bill. If you want to save money, the fastest wins are *shorter outputs* and *not paying a reasoning model to think about easy things*.

---

## 18. Common Mistakes That Waste Tokens

> [!WARNING] ⚠️ Warning
> These are the most common ways people quietly 5–10× their own bill. Each lists why it wastes tokens, a better alternative, and rough savings.

| Mistake | Why it wastes tokens | Better alternative | Est. savings |
|---|---|---|---|
| **Multiple unrelated questions in one prompt** | Forces one giant context + long mixed answer | Separate, focused chats/calls | 20–40% |
| **Repeating the same context each turn** | Re-billed every message | Caching, RAG, or a running summary | 50–90% |
| **Uploading unnecessary files** | Whole file becomes input tokens | Upload only relevant excerpts / use RAG | 10–20× |
| **Asking for full rewrites repeatedly** | Regenerates the entire output each time | Request diffs / edit specific sections | 40–70% |
| **Reasoning models for trivial tasks** | Pays for hidden thinking tokens | Use a fast/flash model | 3–10× |
| **Letting agents loop indefinitely** | Bills every failed step | Set max-steps + spend caps + checkpoints | Unbounded |
| **Not defining output format** | Model rambles; long outputs | Specify length + structured output | 20–50% |
| **Excessive "think step by step" prompting** | Forces long visible CoT you may not need | Ask for the answer; add CoT only for hard problems | 30–60% |
| **Overusing internet search** | Each result set is billed as input | Search only when facts are fresh/unknown | 20–50% |
| **Poor prompt structure** | Causes clarifying loops and re-asks | Use the [prompt anatomy](#19-prompt-engineering-best-practices) | 10–40% |

**Example.** Asking a reasoning model "reformat this list as bullet points" might spend 1,500 hidden thinking tokens on a task a flash model does in ~50 output tokens — a ~20–30× overspend on a one-second job.

---

## 19. Prompt Engineering Best Practices

Good prompting is the cheapest way to improve results (see [§1](#1-ai-fundamentals)). A great prompt removes ambiguity so the model gets it right the first time — saving both quality *and* tokens.

### Anatomy of a great prompt

A strong prompt has six parts (you don't always need all six, but naming them helps):

1. **Goal** — what you actually want, in one clear sentence.
2. **Context** — the background the model needs (and *only* that).
3. **Constraints** — rules, length, tone, what to avoid, tech stack.
4. **Examples** — one or two samples of the style/format you want ("few-shot").
5. **Output format** — structure: markdown, JSON, table, bullet count.
6. **Success criteria** — how you'll judge a good answer (so the model self-checks).

> [!TIP] 🚀 Pro Tip
> Put durable instructions (role, rules, format) in a **system prompt** so they can be **cached** and reused, and keep the per-message user prompt short. This improves consistency *and* cuts cost.

### Poor → Better → Excellent

**Example task: get help writing a function.**

❌ **Poor:** `write code for users`
*Why it fails:* no language, no goal, no I/O — the model guesses and you iterate expensively.

✅ **Better:** `Write a Python function to validate email addresses.`
*Why it's better:* language + clear goal. Still missing edge cases, format, and constraints.

⭐ **Excellent:**
```
Goal: Write a Python function `is_valid_email(s: str) -> bool`.
Constraints: standard library only; handle empty strings and missing @;
             no external regex packages; add a short docstring.
Examples: is_valid_email("a@b.com") -> True; is_valid_email("a@") -> False
Output: just the function in one code block, no explanation.
```
*Why it's excellent:* zero ambiguity → correct on the first try, minimal output tokens, easy to test. **Fewer round-trips = lower cost.**

### Copy-paste templates

**Coding**
```
Goal: <what the code should do, incl. function signature>
Stack/constraints: <language, libraries allowed, style>
Input/Output examples: <1–2>
Output format: code only, one block.
```

**Research**
```
Question: <specific question>
Scope: <time range, regions, source types>
Depth: <quick answer | detailed report>
Output: bullet summary + a sources list with links.
Flag anything uncertain or time-sensitive.
```

**Writing**
```
Goal: <e.g., 200-word product email>
Audience: <who> | Tone: <e.g., warm, concise>
Must include: <key points> | Avoid: <jargon/claims>
Output: final text only.
```

**Debugging**
```
Here is the error: <paste exact message>
Here is the relevant code: <minimal snippet, not the whole repo>
What I tried: <briefly>
Goal: find the root cause and give the minimal fix (a diff, not a rewrite).
```

**Data Analysis**
```
Data: <schema or sample rows>
Question: <what to compute/find>
Constraints: <assumptions, exclusions>
Output: the result + the steps/formula used, as a table.
```

**Marketing**
```
Product: <one line> | Audience: <segment>
Goal: <e.g., 3 ad headlines + 1 caption>
Tone/brand: <voice> | Avoid: <banned claims>
Output: numbered options.
```

**Image Generation**
```
Subject: <main thing> | Style: <photo/illustration/3D/anime>
Composition: <framing, angle> | Lighting/mood: <...>
Details: <colors, setting> | Aspect ratio: <16:9 etc.>
Avoid: <unwanted elements>
```

**Automation**
```
Trigger: <when it runs>
Steps: <ordered actions and tools to use>
Decision rules: <if X then Y>
Stop/guardrails: <max steps, when to ask a human>
Output: <what to return/log>
```

**Business Planning**
```
Objective: <goal + timeframe>
Context: <market, constraints, budget>
Deliverable: <e.g., 1-page plan with milestones + risks>
Output format: sections with headers; end with next 3 actions.
```

> [!NOTE] 🧠 Remember
> The model can't read your mind, but it *can* follow structure. Time spent making the prompt unambiguous is repaid in fewer retries and lower bills.

---

## 20. Choosing the Right Model

Use this rating scale consistently: **★☆☆☆☆ = weak → ★★★★★ = best-in-class** (as of mid-July 2026 ⚠️). "Cost efficiency" is *value per dollar* (more stars = cheaper for what you get), and "Speed" more stars = faster.

| Model | Cost eff. | Speed | Intelligence | Context | Reasoning | Coding | Writing | Vision |
|---|---|---|---|---|---|---|---|---|
| **GPT-5.6 Sol** ⚠️ | ★★☆☆☆ | ★★★☆☆ | ★★★★★ | ~1M | ★★★★★ | ★★★★★ | ★★★★☆ | ★★★★☆ |
| **GPT-5.6 Luna** ⚠️ | ★★★★★ | ★★★★★ | ★★★☆☆ | ~1M | ★★★☆☆ | ★★★☆☆ | ★★★☆☆ | ★★★☆☆ |
| **Claude Opus 4.8** | ★★☆☆☆ | ★★★☆☆ | ★★★★★ | 200K | ★★★★★ | ★★★★★ | ★★★★★ | ★★★★☆ |
| **Claude Sonnet 5** | ★★★★☆ | ★★★★☆ | ★★★★☆ | 200K–1M | ★★★★☆ | ★★★★★ | ★★★★★ | ★★★★☆ |
| **Claude Haiku 4.5** | ★★★★★ | ★★★★★ | ★★★☆☆ | 200K | ★★★☆☆ | ★★★☆☆ | ★★★★☆ | ★★★☆☆ |
| **Gemini 3.5 Pro** ⚠️ | ★★★☆☆ | ★★★☆☆ | ★★★★★ | 1–2M | ★★★★★ | ★★★★☆ | ★★★★☆ | ★★★★★ |
| **Gemini 3.5 Flash** ⚠️ | ★★★★★ | ★★★★★ | ★★★★☆ | ~1M | ★★★★☆ | ★★★★☆ | ★★★★☆ | ★★★★☆ |
| **Grok 4.5** ⚠️ | ★★★☆☆ | ★★★★☆ | ★★★★☆ | ~500K | ★★★★☆ | ★★★★☆ | ★★★☆☆ | ★★★★☆ |
| **DeepSeek V4** ⚠️ | ★★★★★ | ★★★★☆ | ★★★★☆ | ~1M | ★★★★☆ | ★★★★☆ | ★★★☆☆ | ★★★☆☆ |
| **Llama 4 (open)** | ★★★★★ | ★★★★☆ | ★★★☆☆ | up to ~10M | ★★★☆☆ | ★★★☆☆ | ★★★☆☆ | ★★★☆☆ |
| **Mistral Large 3** ⚠️ | ★★★★☆ | ★★★★☆ | ★★★★☆ | Large | ★★★★☆ | ★★★★☆ | ★★★★☆ | ★★★☆☆ |

**When to pick what**

- **Best for hard reasoning / math / architecture:** GPT-5.6 Sol, Claude Opus 4.8, Gemini 3.5 Pro. *Avoid for:* high-volume trivial tasks (too slow/expensive).
- **Best for coding day-to-day:** Claude Sonnet 5 or Opus 4.8. *Avoid* the flagship for tiny edits — use a flash model.
- **Best for writing:** Claude Opus 4.8 / Sonnet 5. *Avoid for:* real-time cheap bulk generation.
- **Best value / high volume:** Gemini Flash, Claude Haiku 4.5, DeepSeek V4, GPT-5.6 Luna. *Avoid for:* frontier reasoning.
- **Best vision / multimodal:** Gemini 3.5 Pro. *Avoid for:* text-only jobs where a cheaper model suffices.
- **Best huge-context / whole-codebase:** Gemini (1–2M) or Llama 4 Scout (open). *Avoid* stuffing max context when a slice would do.
- **Best self-host / privacy / cheapest at scale:** Llama 4, Qwen, Mistral, DeepSeek (open weights). *Avoid* if you lack GPU/ops capacity.

> [!TIP] ✅ Best Practice
> Match the model to the *task's difficulty*, not to its brand prestige. A five-star flagship on a one-star task is just an expensive way to be slow.

---

## 21. AI Agents In Depth

This section expands [§4 AI Agents](#4-ai-agents) with the operational detail that matters when you actually deploy one: what models they run, whether they're local or cloud, how autonomous they are, and what they cost. Read [§4](#4-ai-agents) first for the concepts.

> [!NOTE]
> **Autonomy scale:** Low = suggests, you apply · Medium = acts with per-step approval · High = runs many steps unattended. **Approval:** how often a human must confirm.

### Coding agents — deep comparison

| Agent | Supported models | Local / Cloud | Autonomy | Human approval | Cost model |
|---|---|---|---|---|---|
| **Codex** (OpenAI) | OpenAI only | Both (CLI local, cloud sandboxes) | High | Optional per-step | ChatGPT sub / API usage |
| **Claude Code** | Anthropic only | Local CLI (calls cloud API) | Med–High | Configurable | Pro/Max sub or per-token |
| **Cursor Agent** | All frontier + own Composer | Cloud (local editor) | Med–High | Per-step or background | Sub + credits |
| **Devin** | Cognition-managed routing | Cloud | High | Low (async) | ACU consumption |
| **OpenHands** | Any (BYOK) | Self-host or cloud | High | Configurable | Your model keys |
| **Aider** | Any (BYOK) | Local | Medium | Per-commit | Your model keys |
| **Cline / Continue** | Any (BYOK) | Local (VS Code) | Medium | Per-step | Your model keys |
| **Jules** (Google) | Gemini | Cloud | High | Low (async) | Google AI plan |
| **Bolt / Lovable / Replit Agent** | Claude / mixed | Cloud | High | Low | Token / credit consumption |

**Typical agent workflow (coding).** Receive task → **plan** steps → read relevant files → **edit/write code** → **run tests** (tool use) → **reflect** on failures → repeat → open a PR or report. Tool integrations usually include a file system, a shell/code runner, git, web search, and increasingly **MCP** servers for external data.

**Per-agent quick notes**

- **Codex** — *Purpose:* parallel autonomous coding. *Ideal projects:* well-scoped features, refactors across many files, batch fixes. *Limitations:* OpenAI-locked; supervise for architecture. *Cost:* moderate–high on long runs.
- **Claude Code** — *Purpose:* context-efficient engineering with subagents. *Ideal:* complex multi-file refactors, codebase Q&A. *Limitations:* Anthropic-only, no offline. *Cost:* predictable on a Max sub.
- **Devin** — *Purpose:* fire-and-forget "AI engineer." *Ideal:* independent tickets you can hand off. *Limitations:* needs review; ACU cost can escalate. *Cost:* consumption-based.
- **OpenHands** — *Purpose:* self-hosted autonomy. *Ideal:* privacy-sensitive teams. *Limitations:* setup effort. *Cost:* only your model tokens.
- **Aider / Cline / Continue** — *Purpose:* cheap, flexible, BYOK. *Ideal:* solo devs controlling spend. *Limitations:* less "hands-off." *Cost:* lowest (you pick the model).
- **Bolt / Lovable / Replit Agent** — *Purpose:* build whole apps from prompts. *Ideal:* prototypes, non-developers. *Limitations:* token bills spike; weaker on complex logic. *Cost:* watch usage closely.

### The token economics of agents

Agents can *save* or *waste* tokens depending on the task. Understanding this is the difference between a useful tool and a runaway bill.

> [!IMPORTANT]
> **When an agent SAVES tokens** — when it replaces many manual back-and-forth chat turns with one planned run (no re-pasting context), when it uses cheap models for routine steps, and when caching/RAG keep each step lean.
>
> **When an agent INCREASES tokens** — every autonomous step re-reads context, so a 10-step task can cost 10× a single answer. Reflection loops re-process prior output. Reading a whole codebase each step is brutal.
>
> **When agents become expensive** — indefinite loops, no max-step cap, a premium reasoning model on every trivial step, and re-scanning large files repeatedly.
>
> **When automation is worth the cost** — repetitive, well-defined, high-volume work where the agent's time savings exceed the extra tokens; or tasks a human would take hours on. One-off trivial edits are cheaper by hand in a chat.

> [!TIP] 🚀 Pro Tip
> Give agents a **cheap default model** and only let them **escalate** to a reasoning model for genuinely hard steps. Cap total steps, and prefer agents that support **prompt caching** so the fixed system prompt isn't re-billed every step.

---

## 22. Using AI Agents Efficiently

A dedicated playbook for getting agent benefits without the runaway costs.

### Delegate to an agent vs. keep manual

| Delegate to an agent ✅ | Keep manual / use plain chat ❌ |
|---|---|
| Repetitive, well-defined tasks (batch fixes, migrations) | One-off trivial edits |
| Multi-file changes with clear acceptance tests | Tasks needing your judgment/taste each step |
| Long-running background jobs (async) | Quick questions with a one-line answer |
| Work you can verify with tests | Ambiguous goals you haven't scoped yet |

### Core efficiency principles

- **Plan before execution.** Have the agent (or you) write the plan first, review it, *then* run. A wrong plan executed autonomously wastes every downstream token. *(Cheapest single habit.)*
- **Long-running agents vs interactive chats.** Use async agents for big, verifiable jobs; use interactive chat for exploration where you'd otherwise let an agent flail expensively.
- **Multi-step workflows.** Break into stages; use a cheap model for extract/format stages and reserve a premium model for the one hard stage (see [§17](#17-token-optimization--cost-saving)).
- **Batch processing.** Group similar items into one structured request instead of one call each — amortizes the system prompt and cuts overhead.
- **Parallel agents.** Faster wall-clock time, but they **multiply token cost**. Parallelize only when speed genuinely matters.
- **Agent memory.** Store durable facts in files/vector DBs, not in an ever-growing context window. Load only what a step needs.
- **Context reuse.** Keep the system prompt stable so it can be **cached**; summarize history instead of resending it.

### Cheapest vs most expensive: the same task

**Task: fix a failing test in a medium codebase.**

> [!WARNING] ⚠️ Most expensive approach
> Point a **premium reasoning model** agent at the *whole repo* with **no step cap**. It re-reads every file on each of 15 reflection steps, "thinks" thousands of hidden tokens per step, and loops twice on a flaky test. → tens of thousands of tokens, possibly a multi-dollar single fix.

> [!TIP] ✅ Cheapest sensible approach
> Give the agent **only the failing test + the one implicated file**, a **cheap/fast model** as default, a **5-step cap**, and instructions to return a **diff**. Escalate to a reasoning model *only* if the cheap model fails. → a fraction of the tokens, usually the same fix.

**Example workflow (content pipeline).** Cheapest: cheap model drafts 50 product descriptions in one **batch** structured request → premium model only *reviews* the 5 flagged as weak. Most expensive: premium reasoning model writes all 50 one-by-one in separate chats, each re-explaining the brand voice. The first can be **10–20× cheaper** for near-identical output.

---

## 23. Cost Comparison Tables

Relative recommendations by task (mid-July 2026 ⚠️). "Avoid" = technically works but wastes money or is a poor fit.

| Task | Cheapest option | Balanced option | Highest quality | Avoid |
|---|---|---|---|---|
| **Simple coding** | Haiku 4.5 / Gemini Flash / DeepSeek | Sonnet 5 | Opus 4.8 | Reasoning flagship for one-liners |
| **Large codebase** | Gemini Flash (huge ctx) | Gemini 3.5 Pro / Sonnet 5 | Opus 4.8 + Claude Code | Re-reading whole repo each step |
| **Quick research** | Perplexity free / Gemini Flash | Perplexity Pro | ChatGPT/Claude Deep Research | Deep-research agent for a fact lookup |
| **Deep research** | Gemini Deep Research | Perplexity Max | ChatGPT/Claude Deep Research | Cheap model with no sources |
| **Brainstorming** | Gemini Flash / Haiku 4.5 | Sonnet 5 | Opus 4.8 | Premium reasoning (overkill) |
| **Documentation** | Gemini Flash / DeepSeek | Sonnet 5 | Opus 4.8 | Reasoning model + full rewrites |
| **Bug fixing** | Cheap model first | Sonnet 5 / Cursor | Opus 4.8 / Codex | Whole-repo context, no step cap |
| **Image generation** | SD / Flux (local) | Ideogram / GPT Image | Midjourney / Firefly | 4K when a draft would do |
| **Video generation** | Hailuo / Kling free | Runway / Kling | Veo 3.1 / Sora 2 | Max resolution for rough cuts |
| **Voice / audio** | Google / PlayHT | Cartesia | ElevenLabs | Real-time premium for batch TTS |

> [!NOTE] 🧠 Remember
> These are *relative* — the cheap option is often 90%+ as good for everyday work. Spend the premium tier where quality actually moves the needle.

---

## 24. Provider-Specific Optimization

Each provider has its own cost levers. General advice — verify current specifics ⚠️.

### OpenAI (GPT-5.6)
Route across **Sol / Terra / Luna** by difficulty; most traffic should hit Luna. Use **prompt caching** for stable system prompts (~90% off repeated input). Keep a single reusable system prompt to maximize cache hits. **Subscription (ChatGPT Plus/Pro)** for personal chatting; **API** for apps. Watch reasoning-token spend on Sol.

### Anthropic (Claude)
Default to **Sonnet 5**; escalate to **Opus 4.8** only for the hardest work; use **Haiku 4.5** for bulk. **Prompt caching** and long-context are strong — cache big documents/system prompts. **Claude Max** subscription is cost-predictable for heavy Claude Code users; the **API** for products. Use MCP connectors instead of pasting data.

### Google (Gemini)
**Flash / Flash-Lite** are among the cheapest capable models — great defaults; reserve **3.5 Pro** for hard multimodal/reasoning. Exploit the **huge context** for whole-codebase tasks, but don't fill it needlessly. Deep **Workspace** integration favors business users; free tier is generous.

### xAI (Grok)
Best when you need **real-time X / current events**. Pricing is mid-range ⚠️; reserve for tasks where its live knowledge adds value rather than as a general default.

### Mistral
**Open weights** mean the cheapest option is **self-hosting** at scale; the API is competitively priced for EU data-residency needs. Use **Small 4** for routine work, **Large 3** for harder tasks.

### DeepSeek
Among the **cheapest frontier-class APIs**; automatic caching on repeated prefixes. Excellent price/performance for reasoning and coding at volume. Consider **data-hosting/compliance** before sending sensitive data; self-host the open weights if needed.

### Perplexity
Pay for **search + synthesis**, not raw tokens. Use the **free/Pro** tiers for cited research; **Sonar API** when you need cited web answers inside your own app. Don't use it for offline or purely private-data tasks.

> [!TIP] 🚀 Pro Tip
> **Model routing across providers** is the ultimate optimization: cheap open model (DeepSeek/Llama) for bulk, a mid model (Sonnet 5 / Gemini Flash) for standard work, and a flagship (Opus 4.8 / GPT-5.6 Sol / Gemini 3.5 Pro) only for the hard 5–10%.

### Rate limits & subscription vs API — rule of thumb

| You are… | Use | Why |
|---|---|---|
| One person chatting | **Subscription** | Flat fee, no surprise bills |
| Building an app / many users | **API** | Per-token scales; set spend caps |
| Running heavy coding agents solo | **Max-tier subscription** | Predictable, often cheaper than API |
| High-volume batch / private data | **Self-hosted open weights** | Cheapest at scale, full control |

---

## 25. Practical Workflows

Recommended stacks by role (mid-July 2026 ⚠️). "Estimated cost" is a rough monthly range for typical individual use.

| Role | Best model | Best agent/tool | Est. cost/mo | Why this combination |
|---|---|---|---|---|
| **Solo developer** | Claude Sonnet 5 | Cline (BYOK) or Claude Code | $20–40 | Cheap, flexible, private; escalate to Opus only when stuck |
| **Software engineer** | Claude Opus 4.8 | Claude Code or Cursor | $100–200 | Handles complex multi-file work; sub is cost-predictable |
| **Content creator** | Claude Opus 4.8 (text) + Midjourney (image) | ChatGPT / Gemini | $30–60 | Best writing + best visuals; free tiers cover overflow |
| **Designer** | GPT Image / Midjourney | Recraft (vectors) + Firefly (safe) | $30–70 | Covers concept art, logos, and licensed commercial assets |
| **Startup founder** | Gemini 3.5 Pro or Claude | Perplexity (research) + Genspark (automation) | $40–100 | Broad coverage: research, docs, decks, light automation |
| **Student** | Claude / ChatGPT free | NotebookLM (your notes) | $0–20 | Free tiers + source-grounded study; upgrade only if needed |
| **Researcher** | Claude Opus 4.8 | ChatGPT/Claude Deep Research | $20–200 | Deep synthesis with citations; verify primary sources |
| **Business analyst** | Gemini 3.5 Pro | Gemini Deep Research + Perplexity Labs | $20–100 | Workspace integration + dashboards/reports |

> [!TIP] ✅ Best Practice
> Start each role on the **free/cheap** stack, measure where quality actually falls short, and upgrade only that piece. Most people over-buy the flagship and under-use routing.

**Example — solo developer, cheapest effective setup.** Cline in VS Code with **DeepSeek V4** or **Gemini Flash** as the default model for routine edits, switching to **Claude Sonnet 5** for tricky logic. Cost is a few dollars of API usage rather than a $100+ subscription, and everything sensitive can run through a self-hostable model if needed.

---

## 26. Final Cheat Sheet

*A one-page summary of Part II. All picks mid-July 2026 ⚠️.*

### Recommended stacks

| Stack | Pick |
|---|---|
| **Cheapest** | DeepSeek V4 / Gemini Flash-Lite + open-weight self-host; free tiers of Gemini/Claude |
| **Best overall** | Claude Opus 4.8 + GPT-5.6 Sol + Gemini 3.5 Pro (route by task) |
| **Best free** | Gemini (free) + Claude (free, Sonnet 5) + Perplexity free + NotebookLM |
| **Best coding** | Claude Opus 4.8 via Claude Code, or Cursor; Cline/Aider for cheap/private |
| **Best research** | Perplexity (quick) + ChatGPT/Claude Deep Research (deep) |
| **Best creative** | Claude/GPT (text) + Midjourney (image) + ElevenLabs (voice) |
| **Best image** | GPT Image / Ideogram (text) · Midjourney (art) · Flux/SD (open) |
| **Best automation** | ChatGPT Agent / Manus (general) + Claude Code (coding) + n8n (fixed) |
| **Best business** | Gemini (Workspace) / Copilot (M365) + Perplexity Labs |

### Quick decision guides

**How to minimize token usage:** shorten prompts → send only needed context → cache stable prefixes → summarize history → use structured outputs → pick the smallest context that works.

**How to minimize API bills:** route cheap-by-default, escalate rarely → cap output length → avoid reasoning models on easy tasks → batch similar calls → set spend caps.

**Model vs agent:** need *one answer or draft*? → **model (chat)**. Need *many steps, tools, and files handled autonomously*? → **agent** — but scope it and cap steps.

**Chat vs API vs agent:**

```
Are you one person doing this interactively?
├─ Yes, occasional        → Chat (subscription)
├─ Yes, heavy coding      → Max-tier subscription + coding agent
└─ No — software/many users/automation
     ├─ Single request in code      → API call
     └─ Multi-step autonomous task  → Agent (with caps + caching)
```

**Cheapest-path flowchart for any task:**

```
Is the task genuinely hard (reasoning/architecture)?
├─ No  → cheap/flash model, short output, no reasoning
└─ Yes → try a mid model first
          └─ still failing? → escalate to a flagship reasoning model
Repetitive & high-volume? → batch + route + cache
Involves a big document?  → RAG, don't paste it every turn
```

### Top 25 productivity tips

1. Lead with a clear one-sentence goal.
2. Specify the output format (and length) every time.
3. Give one or two examples of what "good" looks like.
4. Put stable instructions in a system prompt.
5. Ask for a diff, not a full rewrite, when editing.
6. Break big jobs into named stages.
7. Let the model plan first; review the plan; then execute.
8. Use structured (JSON/table) outputs for anything a program will read.
9. Keep one task per conversation.
10. Use search/tools only when facts are fresh or unknown.
11. Prefer the right small model over a slow flagship.
12. Use NotebookLM (or RAG) to ground answers in *your* sources.
13. Save reusable prompts as templates ([§19](#19-prompt-engineering-best-practices)).
14. Cap agent steps and always set a spend limit.
15. Verify anything consequential against primary sources.
16. Use voice/dictation for fast prompt entry where supported.
17. Batch similar items into a single request.
18. Ask the model for its uncertainty/assumptions.
19. Keep a "known-good" model per task type.
20. Turn recurring work into a saved workflow or scheduled task.
21. Use vision input (screenshots) instead of describing UIs in words.
22. Chain cheap-extract → premium-analyze → cheap-format.
23. Review agent output with tests, not vibes.
24. Keep sensitive data on self-hostable/open models.
25. Re-verify model names and prices before quoting them ⚠️.

### Top 25 cost-saving tips

1. Route cheap-by-default; escalate only hard tasks.
2. Never use a reasoning model for trivial work.
3. Cache stable system prompts and long documents (~90% off).
4. Summarize conversation history past ~15 turns.
5. Use RAG instead of re-pasting documents.
6. Cap output length explicitly.
7. Use structured outputs to kill filler text.
8. Send only the files/lines actually needed.
9. Prefer a subscription for solo interactive use.
10. Prefer the API (with caps) for apps and automation.
11. Self-host open weights for high-volume/private workloads.
12. Batch many small tasks into one call.
13. Set a hard max-steps on every agent.
14. Give agents a cheap default model.
15. Avoid whole-repo re-reads each agent step.
16. Kill looping agents fast; add checkpoints.
17. Use flash/mini tiers for classification and formatting.
18. Don't fill a 1M context window for a 2K question.
19. Turn off "extended thinking" for easy prompts.
20. Consolidate multiple asks into fewer round-trips.
21. Use DeepSeek/Gemini Flash-Lite as bulk workhorses.
22. Watch the provider's usage dashboard weekly.
23. Reuse a stable prompt prefix to maximize cache hits.
24. Generate draft-resolution images/video before final renders.
25. Measure before upgrading — most work doesn't need the flagship.

> [!NOTE] 🧠 Remember
> Two habits capture ~80% of the savings: **route by difficulty** (cheap default, rare escalation) and **send less** (cache, summarize, RAG, structured output). Everything else is refinement.

> [!NOTE]
> **This handbook has three parts.** Part I ([§1–§15](#table-of-contents)) is the reference; Part II ([§16–§26](#table-of-contents)) is the practical cost/prompting playbook; Part III ([§27–§28](#table-of-contents)) maps products → models → agents. Cross-references are linked throughout.

---

# Part III — Reference Maps

> [!NOTE]
> Part III answers three questions at a glance: **which company owns a tool, which models it runs, and which agent (if any) it exposes.** It complements [§3 Companies](#3-ai-companies-and-their-ecosystems), [§4 Agents](#4-ai-agents), and [§21 Agents In Depth](#21-ai-agents-in-depth). All specifics are mid-July 2026 ⚠️.

---

## 27. Product → Model → Agent Map

Read each row as: **this company** ships **this product**, which runs **these models** and exposes **this agent** (or none). "Agent" means an autonomous, tool-using system (see [§4](#4-ai-agents)); a plain chatbot has *no* agent.

### Model-owning companies

| Company | Product / Tool | Available Models | Available Agents |
|---|---|---|---|
| **OpenAI** | ChatGPT | GPT-5.6 (Sol/Terra/Luna); GPT Image 2 (images) ⚠️ | ChatGPT Agent, Deep Research |
| OpenAI | Codex | GPT-5.6 (coding-tuned) ⚠️ | Codex Agent |
| OpenAI | Sora | Sora 2 (video) | None |
| OpenAI | ChatGPT Atlas | GPT-5.6 | Atlas browser agent |
| OpenAI | API / Platform | GPT-5.6 family, GPT Image, Sora, embeddings | Agents SDK (build-your-own) |
| **Anthropic** | Claude (app) | Fable 5, Opus 4.8, Sonnet 5, Haiku 4.5 | None (Research mode is a feature) |
| Anthropic | Claude Code | Opus 4.8, Sonnet 5 | Claude Code agent (+ subagents) |
| Anthropic | Claude Platform (API) | Fable 5, Opus 4.8, Sonnet 5, Haiku 4.5 | Build-your-own (MCP) |
| **Google** | Gemini (app) | Gemini 3.5 Pro/Flash, Omni ⚠️ | None (Deep Research is a feature) |
| Google | NotebookLM | Gemini models | NotebookLM (source-grounded) |
| Google | Jules | Gemini models | Jules (async coding agent) |
| Google | Antigravity | Gemini models | Antigravity agents (🪦 replaces Gemini CLI) ⚠️ |
| Google | Veo / Imagen / Nano Banana | Veo 3.1, Nano Banana (Imagen 4 🪦) | None |
| **xAI** | Grok (in X) | Grok 4.5, 4.3 ⚠️ | None |
| xAI | Grok Build | Grok 4.5 ⚠️ | Grok Build agent ⚠️ |
| **Meta** | Meta AI | Muse Spark (closed) ⚠️, Llama 4 | None |
| Meta | Llama (open weights) | Llama 4 Scout / Maverick | Build-your-own |
| **Mistral** | Le Chat | Mistral Large 3, Small 4 ⚠️ | None |
| Mistral | La Plateforme (API) | Large 3, Small 4, Codestral, Voxtral | Build-your-own |
| **Microsoft** | Copilot (M365 / Windows) | OpenAI GPT-5.6 + MAI models ⚠️ | Copilot agents |
| Microsoft | GitHub Copilot | MAI-Code-1-Flash (default), OpenAI, Anthropic, Gemini ⚠️ | Copilot coding agent |
| Microsoft | Azure AI Foundry | MAI models + many third-party | Build-your-own |
| **Amazon** | Amazon Bedrock | Nova 2 (Lite/Pro/Sonic/Omni) + third-party | Bedrock Agents |
| Amazon | Nova Act | Nova 2 Lite | Nova Act (browser agent) |
| Amazon | Alexa+ | Nova 2 + partners | Alexa+ assistant |
| **Alibaba** | Qwen Chat | Qwen 3.7 Max/Plus; older open Qwen ⚠️ | Qwen-Agent |
| Alibaba | Model Studio (API) | Qwen 3.7 family + open Qwen | Build-your-own |
| **DeepSeek** | DeepSeek (app) | V4-Pro, V4-Flash; R1, V3 ⚠️ | None |
| DeepSeek | DeepSeek API / open weights | V4 family, R1, V3 | Build-your-own |
| **Moonshot AI** | Kimi | Kimi K3, K2.6, K2.7-Code ⚠️ | Agent Swarm |
| **Cohere** | North | Command A+, Command R+ | North agents |
| Cohere | API | Command A+/R+, Embed, Rerank | Build-your-own |
| **Perplexity** | Perplexity | Sonar family + routed GPT/Claude/Gemini (by plan) | Deep Research |
| Perplexity | Labs | Routed frontier models | Labs (builds decks/apps) |
| Perplexity | Comet | Routed models | Comet browser agent |
| **IBM** | watsonx.ai | Granite 4.1 (+ Speech/Vision/Guardian) | Build-your-own |
| **Hugging Face** | Hub / Spaces | Hosts most open models (Llama, Qwen, Mistral, DeepSeek…) | Build-your-own (Transformers) |
| **Stability AI** | Stable Diffusion | SD 3.5, SDXL (images) | None |
| **Black Forest Labs** | FLUX | FLUX.2 (pro/flex/dev/klein) (images) | None |
| **Runway** | Runway | Gen-4.5 (video) ⚠️ | None |
| **Midjourney** | Midjourney | V8.1 (images) ⚠️ | None |

### Third-party tools & their agents (don't train their own frontier models)

| Company / Maker | Product / Tool | Available Models | Available Agents |
|---|---|---|---|
| Anysphere | **Cursor** | OpenAI, Anthropic, Gemini, DeepSeek + own Composer | Cursor Agent (+ cloud/background) |
| Cognition | **Windsurf** | Anthropic (Claude) + others | Cascade agent |
| Cognition | **Devin** | Cognition-managed routing | Devin (autonomous engineer) |
| Microsoft/GitHub | **GitHub Copilot** | MAI, OpenAI, Anthropic, Gemini | Copilot agent |
| Cline Bot | **Cline** | Any (BYOK) | Cline agent |
| — | **Aider** | Any (BYOK, 100+) | Aider CLI agent |
| Continue Dev | **Continue** | Any (BYOK, local) | Continue agent |
| Zed Industries | **Zed** | Any (BYOK) + own Zeta | Zed agents (parallel) |
| Warp | **Warp** | Multiple (BYOK) | Warp terminal agent |
| All Hands AI | **OpenHands** | Any (BYOK) | OpenHands agent |
| StackBlitz | **Bolt** | Anthropic (Claude) | Bolt app-builder agent |
| Lovable | **Lovable** | Claude / mixed | Lovable app-builder agent |
| Replit | **Replit Agent** | Claude / mixed | Replit Agent 3 |
| Genspark | **Genspark** | ~9 LLMs orchestrated | Super Agent |

> [!NOTE] 🧠 Remember
> A **product** can run many **models** and may or may not include an **agent**. "Claude" (the app) has no agent; "Claude Code" (also Anthropic) *is* an agent running the same models. Owning the tool ≠ owning the model — Cursor and Perplexity run *other* companies' models.

## 28. Product Pages: Available Models & Agents

Deeper per-product detail for the most-used tools. Each page lists the models it can run and the agents it exposes. Status: ✅ current · 🪦 discontinued/superseded. Dates and versions are mid-July 2026 ⚠️.

### OpenAI — ChatGPT

**Available Models**

| Model | Release | Status | Best For | Notes |
|---|---|---|---|---|
| GPT-5.6 Sol | Jul 2026 | ✅ | Hard reasoning, agentic coding | Flagship; slower/pricier |
| GPT-5.6 Terra | Jul 2026 | ✅ | Balanced everyday use | Default for most chat |
| GPT-5.6 Luna | Jul 2026 | ✅ | Fast, cheap, high-volume | Lightweight tier |
| GPT-5 / GPT-5.5 | 2025 | 🪦 | — | Superseded by 5.6 |

**Available Agents**

| Agent | Release | Purpose | Supported Models | Notes |
|---|---|---|---|---|
| ChatGPT Agent | 2025 | Autonomous web/computer tasks | GPT-5.6 | Absorbed the former Operator |
| Deep Research | 2025 | Multi-source cited research | GPT-5.6 (reasoning) | Up to ~250 runs/mo (top tier) |

### OpenAI — Codex

**Available Models**

| Model | Release | Status | Best For | Notes |
|---|---|---|---|---|
| GPT-5.6 (coding-tuned) | 2026 | ✅ | Agentic multi-file coding | Runs across CLI/IDE/cloud/ChatGPT ⚠️ |

**Available Agents**

| Agent | Release | Purpose | Supported Models | Notes |
|---|---|---|---|---|
| Codex Agent | 2025→ | Parallel autonomous coding | OpenAI only | Long tool-call chains |

### OpenAI — Sora & Operator

**Available Models**

| Model | Release | Status | Best For | Notes |
|---|---|---|---|---|
| Sora 2 | 2026 | ✅ (API) | Text-to-video | 🪦 consumer app closed Apr 2026 |

**Available Agents**

| Agent | Release | Purpose | Supported Models | Notes |
|---|---|---|---|---|
| Operator | 2025 | Autonomous browsing | — | 🪦 discontinued → ChatGPT Agent |

### Anthropic — Claude

**Available Models**

| Model | Release | Status | Best For | Notes |
|---|---|---|---|---|
| Claude Fable 5 | Jun 2026 | ✅ | Most capable ("Mythos" tier) | Top of range ⚠️ |
| Claude Opus 4.8 | May 2026 | ✅ | Coding, reasoning, writing | Honesty/reliability focus |
| Claude Sonnet 5 | Jun 2026 | ✅ | Balanced default | Free/Pro default |
| Claude Haiku 4.5 | 2025 | ✅ | Fast, cheap, bulk | Lightweight tier |

**Available Agents**

| Agent | Release | Purpose | Supported Models | Notes |
|---|---|---|---|---|
| — | — | Claude app has no agent | — | Research mode is a feature, not an agent |

### Anthropic — Claude Code

**Available Models**

| Model | Release | Status | Best For | Notes |
|---|---|---|---|---|
| Claude Opus 4.8 | May 2026 | ✅ | Complex multi-file work | |
| Claude Sonnet 5 | Jun 2026 | ✅ | Everyday coding | Cost-efficient default |

**Available Agents**

| Agent | Release | Purpose | Supported Models | Notes |
|---|---|---|---|---|
| Claude Code | 2025 | Terminal-first coding agent | Anthropic only | Subagents; IDE + web |

### Google — Gemini

**Available Models**

| Model | Release | Status | Best For | Notes |
|---|---|---|---|---|
| Gemini 3.5 Pro | 2026 | ✅ | Multimodal + reasoning | Huge context ⚠️ |
| Gemini 3.5 Flash | 2026 | ✅ | Fast, cheap, agentic | ⚠️ |
| Gemini Omni | 2026 | ✅ | Any-input → incl. video | ⚠️ |
| Gemini 3.1 | 2025–26 | 🪦 | — | Superseded by 3.5 |

**Available Agents**

| Agent | Release | Purpose | Supported Models | Notes |
|---|---|---|---|---|
| — | — | Gemini app has no agent | — | Deep Research is a feature |

### Google — NotebookLM & Jules

**Available Models**

| Model | Release | Status | Best For | Notes |
|---|---|---|---|---|
| Gemini models | current | ✅ | Grounded research / coding | Model chosen by the product |

**Available Agents**

| Agent | Release | Purpose | Supported Models | Notes |
|---|---|---|---|---|
| NotebookLM | 2023→ | Answers grounded in *your* sources | Gemini | Audio Overviews |
| Jules | 2025 (GA) | Async background coding | Gemini | GitHub-integrated |

### Perplexity — Perplexity & Labs

**Available Models**

| Model | Release | Status | Best For | Notes |
|---|---|---|---|---|
| Sonar / Sonar Pro | current | ✅ | Fast cited answers | Runs on fast inference HW |
| Routed GPT / Claude / Gemini | current | ✅ | Higher-quality answers | Availability by plan |

**Available Agents**

| Agent | Release | Purpose | Supported Models | Notes |
|---|---|---|---|---|
| Deep Research | 2025 | Multi-source cited reports | Sonar + routed | Fast (3–10 min) |
| Labs | 2025 | Builds dashboards/decks/apps | Routed frontier | 50/mo Pro, unlimited Max |
| Comet | 2026 | Agentic browser | Routed | Now free |

### Cursor (Anysphere)

**Available Models**

| Model | Release | Status | Best For | Notes |
|---|---|---|---|---|
| OpenAI / Anthropic / Gemini / DeepSeek | current | ✅ | All coding tasks | Bring-your-own or included |
| Composer 2.5 | May 2026 | ✅ | Fast in-IDE edits | Cursor's own model ⚠️ |

**Available Agents**

| Agent | Release | Purpose | Supported Models | Notes |
|---|---|---|---|---|
| Cursor Agent | 2024→ | In-IDE autonomous edits | All above | + cloud/background agents |

> [!NOTE] 🧠 Remember
> Notice the pattern: chatbots (ChatGPT, Claude, Gemini) list models but **"None"** under agents, while coding/research tools list an agent that runs those same models. This is the single most common source of confusion the map in [§27](#27-product--model--agent-map) resolves.

---

> [!NOTE]
> **Maintaining this handbook.** Because model names, versions, and prices shift monthly, re-verify any ⚠️ item against official pages before quoting it, and update the date at the top when you revise. Structure (fundamentals, misconceptions, categories, glossary) stays stable; specifics are the parts that age.

*End of handbook — 18 July 2026.*



