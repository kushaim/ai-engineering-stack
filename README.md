<div align="center">

# 🧰 AI Engineering Stack

### The field-tested toolbox behind [R21 Digital](https://www.r21digital.com/) & my open-source work

*The models, agent/MCP infrastructure, retrieval, voice, and app stack I actually build and ship production systems with.*

<sub>Not a link dump — every tool here I've shipped with, run in production, or evaluated hands-on for a real project. **★ = day-to-day core.**</sub>

[![Profile](https://img.shields.io/badge/GitHub-CDVolvik-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/CDVolvik)
[![Flagship](https://img.shields.io/badge/Flagship-practice--fusion--mcp-0a0a14?style=for-the-badge)](https://github.com/CDVolvik/practice-fusion-mcp)
[![Website](https://img.shields.io/badge/R21-Digital-E94560?style=for-the-badge&logo=googlechrome&logoColor=white)](https://www.r21digital.com/)

</div>

---

<div align="center">

**Core stack, at a glance**

![Claude](https://img.shields.io/badge/Claude-D97757?style=flat-square&logo=anthropic&logoColor=white)
![OpenRouter](https://img.shields.io/badge/OpenRouter-6467F2?style=flat-square&logo=openrouter&logoColor=white)
![Groq](https://img.shields.io/badge/Groq-F55036?style=flat-square)
![MCP](https://img.shields.io/badge/MCP-0a0a14?style=flat-square)
![Pinecone](https://img.shields.io/badge/Pinecone-000000?style=flat-square)
![Make](https://img.shields.io/badge/Make-6D00CC?style=flat-square&logo=make&logoColor=white)
![n8n](https://img.shields.io/badge/n8n-EA4B71?style=flat-square&logo=n8n&logoColor=white)
![ElevenLabs](https://img.shields.io/badge/ElevenLabs-000000?style=flat-square&logo=elevenlabs&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=flat-square&logo=supabase&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square)

</div>

---

## 🤖 LLM Providers & Model APIs

| | Tool | What I use it for |
|---|---|---|
| ★ | **[Anthropic / Claude](https://www.anthropic.com/)** | Primary model family for agentic + tool-calling work. |
| ★ | **[OpenRouter](https://openrouter.ai/)** | Single gateway for multi-model routing (cost/latency per task). |
| ★ | **[Groq](https://groq.com/)** | Low-latency inference for fast agent steps. |
| | **[OpenAI](https://openai.com/api/)** | GPT models via the API. |
| | **[Google AI Studio / Gemini](https://aistudio.google.com/)** · **[Vertex AI](https://cloud.google.com/vertex-ai)** | Gemini models, prompt tooling, GCP-hosted inference. |
| | **[Mistral AI](https://mistral.ai/)** | Open-weight models. |
| | **[DeepSeek](https://www.deepseek.com/)** | Cheap, capable drafting. I reach it through OpenRouter rather than direct. |
| | **[Moonshot / Kimi](https://platform.moonshot.ai/)** | Long-context model API. |
| | **[xAI / Grok](https://x.ai/)** | Grok model console. |
| | **[Hugging Face](https://huggingface.co/models)** | Model hub, hosted inference, Spaces. |
| | **[NVIDIA NIM](https://build.nvidia.com/)** | GPU-served model endpoints. |

## 🔌 Agents, MCP & Orchestration

| | Tool | What I use it for |
|---|---|---|
| ★ | **[Model Context Protocol](https://modelcontextprotocol.io/)** | The standard I write servers/tools against — [my published server](https://github.com/CDVolvik/practice-fusion-mcp). |
| ★ | **[Make.com](https://www.make.com/)** | Production automation orchestration for client work. |
| ★ | **[n8n](https://n8n.io/)** + **[n8n-mcp](https://github.com/czlonkowski/n8n-mcp)** | Self-hostable workflow automation + AI nodes. |
| | **[Relevance AI](https://relevanceai.com/)** | Agent + tool marketplace platform. |
| | **[Rasa](https://github.com/RasaHQ/rasa)** | Open-source conversational NLU / dialogue framework. |
| | **[Huginn](https://github.com/huginn/huginn)** | Self-hosted "agents that watch and act." |
| | **[Context7](https://context7.com/)** · **[Playwright MCP](https://github.com/microsoft/playwright-mcp)** | Live library docs and browser control, as MCP tools. |
| | **[ClickUp](https://clickup.com/)** · **[Metricool](https://metricool.com/)** · **[NotebookLM](https://notebooklm.google/)** | Business systems wired to agents over MCP rather than scraped. |

## 🧠 RAG, Retrieval, Search & Scraping

| | Tool | What I use it for |
|---|---|---|
| ★ | **[Pinecone](https://www.pinecone.io/)** | Vector DB for RAG + agent memory. |
| ★ | **[Exa](https://exa.ai/)** | Neural search API for agents. |
| ★ | **[Tavily](https://tavily.com/)** | Search/extract API purpose-built for LLMs. |
| ★ | **[Firecrawl](https://www.firecrawl.dev/)** | Turn sites into LLM-ready markdown. |
| | **[LangSmith / LangChain](https://smith.langchain.com/)** | Tracing + eval for LLM apps. |
| | **[Brave Search API](https://brave.com/search/api/)** | Privacy-first web search. |
| | **[SerpApi](https://serpapi.com/)** | Structured search-engine results. |
| | **[Apify](https://apify.com/)** | Full-stack scraping + data extraction. |
| | **[SearXNG](https://docs.searxng.org/)** | Self-hosted metasearch. |

## 🎙️ Voice, Speech & Transcription

| | Tool | What I use it for |
|---|---|---|
| ★ | **[ElevenLabs](https://elevenlabs.io/)** | TTS / voice generation. |
| ★ | **[Deepgram](https://deepgram.com/)** | Real-time speech-to-text. |
| ★ | **[faster-whisper](https://github.com/SYSTRAN/faster-whisper)** | Local, private transcription — my default (no paid API). |
| | **[AssemblyAI](https://www.assemblyai.com/)** | Transcription + audio intelligence. |
| | **[Speechmatics](https://www.speechmatics.com/)** | Multilingual STT. |
| | **[Vapi](https://vapi.ai/)** · **[Retell AI](https://www.retellai.com/)** | Voice-agent frameworks. |

## 🖥️ Backend, Data & Infra

| | Tool | What I use it for |
|---|---|---|
| ★ | **[Supabase](https://supabase.com/)** | Postgres + auth + storage for most products. |
| ★ | **[PostgreSQL](https://www.postgresql.org/)** | Primary relational store. |
| ★ | **[Vercel](https://vercel.com/)** | Deploy target for Next.js apps. |
| ★ | **[AWS](https://aws.amazon.com/)** | SES email, EC2/PM2 hosting, HIPAA-eligible infra. |
| | **[Redis](https://redis.io/)** | Cache / queues / rate-limiting. |
| | **[Railway](https://railway.com/)** · **[DigitalOcean](https://www.digitalocean.com/)** | Container / VPS hosting. |
| | **[Clerk](https://clerk.com/)** | Auth + user management. |
| | **[Firebase](https://firebase.google.com/)** | Realtime / auth where it fits. |

## ✉️ Email & Messaging Infra

| Tool | What I use it for |
|---|---|
| ★ **[AWS SES](https://aws.amazon.com/ses/)** | Transactional email standard across R21. |
| **[Postmark](https://postmarkapp.com/)** · **[SendGrid](https://sendgrid.com/)** | Transactional email. |
| **[WAHA](https://waha.devlike.pro/)** | Self-hosted WhatsApp HTTP API. |
| **[AgentMail](https://agentmail.to/)** | Inboxes for agents. |

## 🎨 Frontend, App Builders & Design

| | Tool | What I use it for |
|---|---|---|
| ★ | **[Next.js](https://nextjs.org/)** · **[React](https://react.dev/)** · **[Tailwind](https://tailwindcss.com/)** | Core web stack. |
| ★ | **[v0 by Vercel](https://v0.app/)** | AI UI generation. |
| | **[Figma](https://www.figma.com/)** | Design + handoff. |
| | **[21st.dev](https://21st.dev/)** | Component library / inspiration. |
| | **[Retool](https://retool.com/)** · **[Appsmith](https://github.com/appsmithorg/appsmith)** | Internal tools & admin panels. |
| | **[WeWeb](https://www.weweb.io/)** · **[Firebase Studio](https://studio.firebase.google.com/)** · **[Emergent](https://app.emergent.sh/)** | No/low-code builders (evaluated). |

## 📱 Mobile & Cross-Platform

| | Tool | What I use it for |
|---|---|---|
| ★ | **[Flutter](https://flutter.dev/)** / **[Dart](https://dart.dev/)** | One codebase to six targets. Shipped a tournament + catch-logging app that has been in the field since 2025. |
| ★ | **[PWA](https://web.dev/explore/progressive-web-apps)** | For when a store listing is the wrong answer. I write the service worker by hand because the caching rules are specific to the app and a plugin buries them. |
| | **[App Store Connect](https://appstoreconnect.apple.com/)** · **[Play Console](https://play.google.com/console/)** | Store submission, review policy, account-deletion requirements. |

## 💻 AI Coding Environments

| | Tool | What I use it for |
|---|---|---|
| ★ | **[Claude Code](https://www.anthropic.com/claude-code)** | Primary agentic dev environment. |
| ★ | **[OpenAI Codex](https://openai.com/codex/)** | Second-model adversarial review before anything public ships. It catches what Claude and I both missed. |
| | **[t3code](https://github.com/pingdotgg/t3code)** | Multi-agent orchestration over one repo. I contribute upstream to it. |
| | **[Cursor](https://cursor.com/)** | Editor-native agent work. |
| | **[Warp](https://www.warp.dev/)** | Agentic terminal. |
| | **[Windsurf](https://windsurf.com/)** · **[Kiro](https://kiro.dev/)** · **[Factory](https://factory.ai/)** · **[Qoder](https://qoder.com/)** · **[Cosine](https://cosine.sh/)** · **[Kilo Code](https://kilocode.ai/)** | Evaluated AI IDEs / agents. |
| | **[Replit](https://replit.com/)** · **[Bolt.new](https://bolt.new/)** · **[Blink](https://blink.new/)** | Prototyping sandboxes. |

## 🎬 Media Generation

| Tool | What I use it for |
|---|---|
| **[Runway](https://runwayml.com/)** · **[Remotion](https://www.remotion.dev/)** · **[Shotstack](https://shotstack.io/)** | Video generation / programmatic video. |
| **[Midjourney](https://midjourney.com/)** · **[Stability AI](https://stability.ai/)** · **[DALL·E](https://openai.com/index/dall-e-3/)** | Image generation. |
| **[Kie.ai](https://kie.ai/)** | Aggregated media-generation APIs. |

## 🧩 Self-Hostable Building Blocks

| Tool | What it is |
|---|---|
| **[Sentry](https://github.com/getsentry/sentry)** | Error tracking + performance. |
| **[Metabase](https://github.com/metabase/metabase)** | BI / dashboards. |
| **[Cal.com](https://github.com/calcom/cal.com)** | Scheduling infrastructure. |
| **[Chatwoot](https://github.com/chatwoot/chatwoot)** | Omni-channel support desk. |
| **[Mautic](https://github.com/mautic/mautic)** · **[EspoCRM](https://github.com/espocrm/espocrm)** · **[OpenProject](https://github.com/opf/openproject)** | Open-source marketing / CRM / PM. |

## 📊 Data, Payments & Discovery APIs

| Tool | What I use it for |
|---|---|
| ★ **[PostHog](https://posthog.com/)** | Product analytics — funnels on the paths that actually matter, self-hostable if the data is sensitive. |
| **[Stripe](https://stripe.com/)** | Payments & billing. |
| **[x402](https://www.x402.org/)** | Agent-payment standard. I [built a server on it](https://github.com/CDVolvik/pr-legislative-x402) so an agent can pay per call without an account. |
| **[RevenueCat](https://www.revenuecat.com/)** | In-app subscriptions. |
| **[Mapbox](https://www.mapbox.com/)** | Maps / geodata. |
| **[Twelve Data](https://twelvedata.com/)** | Market data API. |
| **[PageSpeed Insights](https://pagespeed.web.dev/)** · **[Search Console](https://search.google.com/search-console)** | Performance + GEO/SEO. |

---

<div align="center">
<sub>Maintained by <a href="https://github.com/CDVolvik">Carlos Jimenez</a> — Forward-Deployed / Applied AI Engineer.<br/>Curated from a working practitioner's toolbox; opinions are field notes, not endorsements.</sub>
</div>
