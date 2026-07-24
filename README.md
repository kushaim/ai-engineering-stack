# AI Engineering Stack

> The field-tested toolbox behind [R21 Digital](https://www.r21digital.com/) and my open-source work — the models, agent/MCP infrastructure, retrieval, voice, and app stack I actually build and ship production systems with.

Not a link dump. Every tool here I've either shipped with, run in production, or evaluated hands-on for a real project. Grouped by what it does, with an honest one-liner each. **★ = day-to-day core.**

**Profile:** [github.com/kushaim](https://github.com/kushaim) · **Flagship:** [practice-fusion-mcp](https://github.com/kushaim/practice-fusion-mcp)

---

## 🤖 LLM Providers & Model APIs

- ★ **[Anthropic / Claude](https://www.anthropic.com/)** — primary model family for agentic + tool-calling work.
- ★ **[OpenRouter](https://openrouter.ai/)** — single gateway for multi-model routing (cost/latency per task).
- ★ **[Groq](https://groq.com/)** — low-latency inference for fast agent steps.
- **[OpenAI](https://openai.com/api/)** — GPT models via the API.
- **[Google AI Studio / Gemini](https://aistudio.google.com/)** + **[Vertex AI](https://cloud.google.com/vertex-ai)** — Gemini models, prompt tooling, GCP-hosted inference.
- **[Mistral AI](https://mistral.ai/)** — open-weight models.
- **[Moonshot / Kimi](https://platform.moonshot.ai/)** — long-context model API.
- **[xAI / Grok](https://x.ai/)** — Grok model console.
- **[Hugging Face](https://huggingface.co/models)** — model hub, hosted inference, Spaces.
- **[NVIDIA NIM](https://build.nvidia.com/)** — GPU-served model endpoints.

## 🔌 Agents, MCP & Orchestration

- ★ **[Model Context Protocol (MCP)](https://modelcontextprotocol.io/)** — the standard I write servers/tools against ([my published server](https://github.com/kushaim/practice-fusion-mcp)).
- ★ **[Make.com](https://www.make.com/)** — production automation orchestration for client work.
- ★ **[n8n](https://n8n.io/)** — self-hostable workflow automation + AI nodes; paired with **[n8n-mcp](https://github.com/czlonkowski/n8n-mcp)**.
- **[Relevance AI](https://relevanceai.com/)** — agent + tool marketplace platform.
- **[Rasa](https://github.com/RasaHQ/rasa)** — open-source conversational NLU/dialogue framework.
- **[Huginn](https://github.com/huginn/huginn)** — self-hosted "agents that watch and act."

## 🧠 RAG, Retrieval, Search & Scraping

- ★ **[Pinecone](https://www.pinecone.io/)** — vector DB for RAG + agent memory.
- ★ **[Exa](https://exa.ai/)** — neural search API for agents.
- ★ **[Tavily](https://tavily.com/)** — search/extract API purpose-built for LLMs.
- ★ **[Firecrawl](https://www.firecrawl.dev/)** — turn sites into LLM-ready markdown.
- **[LangSmith / LangChain](https://smith.langchain.com/)** — tracing + eval for LLM apps.
- **[Brave Search API](https://brave.com/search/api/)** — privacy-first web search.
- **[SerpApi](https://serpapi.com/)** — structured search-engine results.
- **[Apify](https://apify.com/)** — full-stack scraping + data extraction.
- **[SearXNG](https://docs.searxng.org/)** — self-hosted metasearch.

## 🎙️ Voice, Speech & Transcription

- ★ **[ElevenLabs](https://elevenlabs.io/)** — TTS / voice generation.
- ★ **[Deepgram](https://deepgram.com/)** — real-time speech-to-text.
- **[AssemblyAI](https://www.assemblyai.com/)** — transcription + audio intelligence.
- **[Speechmatics](https://www.speechmatics.com/)** — multilingual STT.
- **[Vapi](https://vapi.ai/)** / **[Retell AI](https://www.retellai.com/)** — voice-agent frameworks.
- **[faster-whisper](https://github.com/SYSTRAN/faster-whisper)** — local, private transcription (my default — no paid API).

## 🖥️ Backend, Data & Infra

- ★ **[Supabase](https://supabase.com/)** — Postgres + auth + storage for most products.
- ★ **[PostgreSQL](https://www.postgresql.org/)** — primary relational store.
- ★ **[Vercel](https://vercel.com/)** — deploy target for Next.js apps.
- ★ **[AWS](https://aws.amazon.com/)** — SES (email), EC2/PM2 hosting, HIPAA-eligible infra.
- **[Redis](https://redis.io/)** — cache / queues / rate-limiting.
- **[Railway](https://railway.com/)** + **[DigitalOcean](https://www.digitalocean.com/)** — container/VPS hosting.
- **[Clerk](https://clerk.com/)** — auth + user management.
- **[Firebase](https://firebase.google.com/)** — realtime/auth where it fits.

## ✉️ Email & Messaging Infra

- ★ **[AWS SES](https://aws.amazon.com/ses/)** — transactional email standard across R21.
- **[Postmark](https://postmarkapp.com/)** / **[SendGrid](https://sendgrid.com/)** — transactional email.
- **[WAHA](https://waha.devlike.pro/)** — self-hosted WhatsApp HTTP API.
- **[AgentMail](https://agentmail.to/)** — inboxes for agents.

## 🎨 Frontend, App Builders & Design

- ★ **[Next.js](https://nextjs.org/)** + **[React](https://react.dev/)** + **[Tailwind CSS](https://tailwindcss.com/)** — core web stack.
- ★ **[v0 by Vercel](https://v0.app/)** — AI UI generation.
- **[Figma](https://www.figma.com/)** — design + handoff.
- **[21st.dev](https://21st.dev/)** — component library / inspiration.
- **[Retool](https://retool.com/)** / **[Appsmith](https://github.com/appsmithorg/appsmith)** — internal tools & admin panels.
- **[WeWeb](https://www.weweb.io/)** · **[Firebase Studio](https://studio.firebase.google.com/)** · **[Emergent](https://app.emergent.sh/)** — no/low-code builders (evaluated).

## 💻 AI Coding Environments

- ★ **[Claude Code](https://www.anthropic.com/claude-code)** — primary agentic dev environment.
- **[Warp](https://www.warp.dev/)** — agentic terminal.
- **[Windsurf](https://windsurf.com/)** · **[Kiro](https://kiro.dev/)** · **[Factory](https://factory.ai/)** · **[Qoder](https://qoder.com/)** · **[Cosine](https://cosine.sh/)** · **[Kilo Code](https://kilocode.ai/)** — evaluated AI IDEs / agents.
- **[Replit](https://replit.com/)** · **[Bolt.new](https://bolt.new/)** · **[Blink](https://blink.new/)** — prototyping sandboxes.

## 🎬 Media Generation

- **[Runway](https://runwayml.com/)** · **[Remotion](https://www.remotion.dev/)** (programmatic video) · **[Shotstack](https://shotstack.io/)** (video API).
- **[Midjourney](https://midjourney.com/)** · **[Stability AI](https://stability.ai/)** · **[DALL·E](https://openai.com/index/dall-e-3/)** — image generation.
- **[Kie.ai](https://kie.ai/)** — aggregated media-generation APIs.

## 🧰 Self-Hostable Building Blocks

- **[Sentry](https://github.com/getsentry/sentry)** — error tracking + performance.
- **[Metabase](https://github.com/metabase/metabase)** — BI / dashboards.
- **[Cal.com](https://github.com/calcom/cal.com)** — scheduling infrastructure.
- **[Chatwoot](https://github.com/chatwoot/chatwoot)** — omni-channel support desk.
- **[Mautic](https://github.com/mautic/mautic)** · **[EspoCRM](https://github.com/espocrm/espocrm)** · **[OpenProject](https://github.com/opf/openproject)** — open-source marketing/CRM/PM.

## 📊 Data, Payments & Discovery APIs

- **[Stripe](https://stripe.com/)** — payments & billing.
- **[RevenueCat](https://www.revenuecat.com/)** — in-app subscriptions.
- **[Mapbox](https://www.mapbox.com/)** — maps / geodata.
- **[Twelve Data](https://twelvedata.com/)** — market data API.
- **[Apollo](https://www.apollo.io/)** — B2B data + enrichment.
- **[PageSpeed Insights](https://pagespeed.web.dev/)** + **[Google Search Console](https://search.google.com/search-console)** — performance + GEO/SEO.

---

<sub>Maintained by <a href="https://github.com/kushaim">Carlos Jimenez</a> — Forward-Deployed / Applied AI Engineer. Curated from a working practitioner's toolbox; opinions are field notes, not endorsements.</sub>
