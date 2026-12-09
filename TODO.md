# TODO

Topics to add to `docs/`. Remove an item once its Q&A file has content.

## Empty files

These files exist in `docs/` but have no content yet.

- [ ] [ai-engineering/frameworks/guardrails-ai.md](docs/ai-engineering/frameworks/guardrails-ai.md)
- [ ] [ai-engineering/frameworks/huggingface-transformers.md](docs/ai-engineering/frameworks/huggingface-transformers.md)
- [ ] [ai-engineering/frameworks/llamaindex.md](docs/ai-engineering/frameworks/llamaindex.md)
- [ ] [ai-engineering/rag/vector-databases.md](docs/ai-engineering/rag/vector-databases.md)
- [ ] [back-end/languages/bun-and-deno.md](docs/back-end/languages/bun-and-deno.md)
- [ ] [back-end/other/nginx.md](docs/back-end/other/nginx.md)
- [ ] [back-end/other/rest.md](docs/back-end/other/rest.md)
- [ ] [front-end/frameworks/react-server-components.md](docs/front-end/frameworks/react-server-components.md)
- [ ] [front-end/frameworks/vuejs.md](docs/front-end/frameworks/vuejs.md)
- [ ] [front-end/other/internationalization-i18n.md](docs/front-end/other/internationalization-i18n.md)
- [ ] [front-end/other/web-components.md](docs/front-end/other/web-components.md)
- [ ] [mix/authentication-and-authorization.md](docs/mix/authentication-and-authorization.md)
- [ ] [mix/cdn-and-edge-computing.md](docs/mix/cdn-and-edge-computing.md)
- [ ] [mix/eslint.md](docs/mix/eslint.md)
- [ ] [mix/macos-features.md](docs/mix/macos-features.md)
- [ ] [mix/npm.md](docs/mix/npm.md)
- [ ] [mix/os.md](docs/mix/os.md)
- [ ] [mix/package-managers.md](docs/mix/package-managers.md)
- [ ] [mix/regular-expressions.md](docs/mix/regular-expressions.md)
- [ ] [mix/websockets.md](docs/mix/websockets.md)
- [ ] [optimization/mongodb.md](docs/optimization/mongodb.md)
- [ ] [optimization/nodejs.md](docs/optimization/nodejs.md)

## AI engineering

### agents

- [x] Multi-agent orchestration (supervisor, swarm, handoffs)
- [x] Agent memory (short-term, long-term, episodic)
- [x] Agent planning and reasoning (ReAct, Plan-and-Execute, Reflexion)
- [x] Computer use and browser agents
- [x] Agent-to-agent (A2A) protocol
- [x] Human-in-the-loop and approval flows
- [x] Agent sandboxing and code execution
- [x] Agent observability and tracing
- [x] Long-running and durable agents (Temporal, Inngest)
- [x] Agent skills and plugin systems
- [x] Tool design for agents (schemas, error messages)
- [x] Agent evaluation and benchmarks (SWE-bench, τ-bench)
- [x] Agent guardrails and permission models
- [x] Coding agents architecture
- [x] Voice agents
- [x] Agent state management and checkpoints
- [x] Agent cost control and budget limits
- [x] Subagents and context isolation

### apis

- [ ] Anthropic Messages API: prompt caching and batching
- [ ] AWS Bedrock
- [ ] Azure OpenAI
- [ ] Google Vertex AI
- [ ] Mistral API
- [ ] Embeddings APIs
- [ ] Speech APIs (Whisper, TTS, Realtime voice)
- [ ] Image generation APIs
- [ ] OpenRouter and LLM gateways
- [ ] Streaming (SSE) and handling LLM rate limits
- [ ] OpenAI Responses API
- [ ] xAI Grok API
- [ ] DeepSeek API
- [ ] Groq and Cerebras fast inference APIs
- [ ] Cohere API (Command, Rerank)
- [ ] Hugging Face Inference API
- [ ] Batch APIs and async inference
- [ ] Moderation APIs

### frameworks

- [ ] LangGraph
- [ ] CrewAI
- [ ] AutoGen / Microsoft Agent Framework
- [ ] DSPy
- [ ] Haystack
- [ ] Semantic Kernel
- [ ] Pydantic AI
- [ ] Mastra
- [ ] OpenAI Agents SDK
- [ ] Claude Agent SDK
- [ ] LangChain.js
- [ ] Google Agent Development Kit (ADK)
- [ ] Smolagents
- [ ] Instructor
- [ ] Outlines and guided generation
- [ ] vLLM
- [ ] LiteLLM
- [ ] Agno

### other

- [x] LLM evaluation and evals
- [x] LLM observability (Langfuse, LangSmith, Helicone)
- [x] Tokenization and context windows
- [x] Hallucination detection and mitigation
- [x] Responsible AI and bias
- [x] Context engineering
- [x] Reasoning models and extended thinking
- [x] LLM caching strategies (semantic cache, prompt cache)
- [x] AI product UX patterns (streaming UI, generative UI)
- [x] Model distillation and quantization
- [x] Transformer architecture basics
- [x] Embeddings and vector math (cosine similarity)
- [x] Synthetic data generation
- [x] LLM data privacy and regulation (GDPR, EU AI Act)
- [x] Multilingual LLM apps
- [x] Prompt versioning and management
- [x] Testing non-deterministic AI features
- [x] Mixture of experts and model architectures
- [x] Small language models (SLMs)
- [x] LLM benchmarks and leaderboards

### rag

- [ ] Chunking strategies
- [ ] Embedding models
- [ ] Hybrid search (BM25 + vectors)
- [ ] Re-ranking
- [ ] GraphRAG and knowledge graphs
- [ ] Agentic RAG
- [ ] RAG evaluation (RAGAS)
- [ ] Document parsing and ingestion pipelines
- [ ] pgvector
- [ ] Query rewriting and HyDE
- [ ] Multimodal RAG
- [ ] Long context vs RAG
- [ ] Contextual retrieval
- [ ] Metadata filtering and access control in RAG
- [ ] Incremental indexing and knowledge freshness
- [ ] Elasticsearch / OpenSearch vector search
- [ ] Pinecone
- [ ] Qdrant / Weaviate / Chroma

### tools

- [x] GitHub Copilot
- [x] Cursor
- [x] OpenAI Codex CLI
- [x] Gemini CLI
- [x] Windsurf
- [x] v0 / Bolt / Lovable
- [x] Jupyter notebooks for AI work
- [x] Ollama
- [x] AI code review tools
- [x] Spec-driven development with AI
- [x] Aider
- [x] Cline / Roo Code
- [x] Continue.dev
- [x] Zed AI
- [x] JetBrains AI Assistant / Junie
- [x] Amazon Q Developer
- [x] Claude Desktop and MCP clients
- [x] AI-assisted testing tools

## Back-end

### cloud

- [ ] Vercel and Netlify
- [ ] Pulumi
- [ ] Ansible
- [ ] Service mesh (Istio, Linkerd)
- [ ] Fly.io / Railway / Render

### db

- [ ] PostgreSQL
- [ ] MySQL
- [ ] Neo4j
- [ ] ClickHouse
- [ ] PlanetScale / Vitess
- [ ] Neon (serverless Postgres)
- [ ] TimescaleDB and time-series databases
- [ ] Knex.js
- [ ] Kysely

### frameworks

- [ ] Hono
- [ ] AdonisJS
- [ ] Spring Boot
- [ ] tRPC
- [ ] Ruby on Rails
- [ ] Nitro / H3
- [ ] Elysia
- [ ] LoopBack
- [ ] Gin (Go)
- [ ] Phoenix (Elixir)
- [ ] Strapi

### languages

- [ ] Elixir
- [ ] Python type hints and mypy

### other

- [ ] Rate limiting and throttling
- [ ] API versioning and design
- [ ] Distributed systems (CAP, consensus)
- [ ] Idempotency and retries
- [ ] File uploads and object storage (S3)
- [ ] Logging, monitoring and alerting
- [ ] Webhooks
- [ ] Background jobs and task queues
- [ ] Full-text search design
- [ ] Multi-tenancy
- [ ] Server-Sent Events (SSE)
- [ ] Email delivery (SMTP, SES, deliverability)
- [ ] Saga pattern and distributed transactions
- [ ] Hexagonal architecture and DDD
- [ ] Secrets management (Vault, AWS Secrets Manager)

## Front-end

### frameworks

- [ ] Svelte / SvelteKit
- [ ] SolidJS
- [x] Nuxt
- [x] Astro
- [x] Remix / React Router v7
- [x] Qwik
- [x] Angular Signals
- [x] Electron / Tauri
- [x] Preact
- [x] Lit
- [x] Alpine.js
- [x] htmx
- [x] Analog
- [x] Gatsby
- [x] Ember.js
- [x] Capacitor
- [x] Flutter

### languages

- [x] SCSS / Sass
- [x] CSS Grid and Flexbox
- [x] Modern CSS (container queries, `:has()`, cascade layers)
- [x] TypeScript advanced types
- [x] JavaScript async (Promises, async iterators)
- [x] ES modules and module systems
- [x] SVG
- [x] Canvas API
- [x] WebGL / WebGPU
- [x] JavaScript functional programming
- [x] PostCSS
- [x] CSS-in-JS (styled-components, Emotion)
- [x] CSS Modules
- [x] JavaScript Proxy and Reflect
- [x] JavaScript iterators and generators
- [x] JavaScript memory management and garbage collection
- [x] Temporal API and dates in JavaScript
- [x] New JavaScript features (ES2024–ES2026)

### libs

- [x] Jotai
- [x] MobX
- [x] Framer Motion
- [x] D3.js
- [x] shadcn/ui and Radix
- [x] Material UI
- [x] Vitest
- [x] Apollo Client
- [x] Biome
- [x] SWR
- [x] Redux-Saga
- [x] XState
- [x] Recharts / Chart.js
- [x] GSAP
- [x] Immer
- [x] Chakra UI
- [x] Ant Design
- [x] Babel
- [x] Prettier
- [x] Mock Service Worker (MSW)

### other

- [x] Browser storage (cookies, localStorage, IndexedDB)
- [x] Browser rendering pipeline (reflow, repaint, compositing)
- [x] Design systems
- [x] Front-end architecture and folder structure
- [x] Forms and validation
- [x] Image and media optimization
- [x] Web APIs (Intersection Observer, Fetch, Streams)
- [x] Micro-interactions and UX
- [x] Front-end observability (Sentry, RUM)
- [x] Feature flags and A/B testing
- [x] Client-side routing
- [x] State management patterns
- [x] Rendering strategies (CSR, SSR, SSG, ISR)
- [x] Hydration and islands architecture
- [x] Web fonts and typography
- [x] Dark mode and theming
- [x] Drag and drop
- [x] Virtualized lists and infinite scroll
- [x] Offline-first and sync (CRDTs)
- [x] Web Push notifications
- [x] WebRTC
- [x] Device APIs (Clipboard, File System Access, Geolocation)
- [x] View Transitions API
- [x] Cross-browser compatibility and polyfills
- [x] HTML email development
- [x] Browser extensions
- [x] Front-end system design
- [x] Micro-frontends with Module Federation

## Mix

- [ ] Docker for developers
- [ ] System design interviews
- [ ] Data structures and algorithms (language-agnostic)
- [ ] Testing strategy (unit, integration, e2e, contract)
- [ ] Agile and Scrum
- [ ] DNS and TLS
- [ ] OAuth 2.0 and OpenID Connect
- [ ] Behavioral interview questions
- [ ] Networking fundamentals (TCP/IP, UDP, OSI)
- [ ] Cryptography basics (hashing, encryption, signing)
- [ ] Concurrency concepts (threads, locks, race conditions)
- [ ] Big-O and complexity analysis
- [ ] Design docs and RFCs
- [ ] Technical leadership and mentoring
- [ ] Estimation and planning
- [ ] Incident management and postmortems
- [ ] Open source licensing
- [ ] Semantic versioning and release management
- [ ] Vim / Neovim
- [ ] VS Code
- [ ] tmux and terminal productivity
- [ ] Make and task runners
- [ ] Unicode and character encodings
- [ ] Time zones and date handling
- [ ] Accessibility law and compliance (WCAG, ADA, EAA)
- [ ] Privacy and GDPR for developers
- [ ] Functional vs object-oriented programming
- [ ] Mocha / Chai
- [ ] Contract testing (Pact)
- [ ] Mutation testing (Stryker)
- [ ] Technical debt management
- [ ] Live coding and take-home interviews
- [ ] Architecture diagrams (C4, UML)

## Optimization

- [x] PostgreSQL
- [x] Redis
- [x] Vue.js
- [x] Images and media
- [x] Bundle size
- [x] API performance
- [x] Docker images
- [x] Kubernetes resource tuning
- [x] AWS cost optimization
- [x] MySQL
- [x] Elasticsearch
- [x] GraphQL performance (N+1, DataLoader)
- [x] Critical rendering path
- [x] HTTP caching
- [x] Mobile web performance
- [x] React Native performance
- [x] Python performance
- [x] Serverless cold starts
- [x] Lighthouse and performance budgets
- [x] Database connection pooling
- [x] Animation performance
- [x] Express / Fastify throughput
- [x] CI pipeline speed
- [x] Kafka performance tuning
