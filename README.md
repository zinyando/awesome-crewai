<p align="center">
    <a href="https://www.crewai.com/" target="_blank">
        <img width="300" src="/img/crewai-logo.png" alt="CrewAI Logo">
    </a>
</p>

<h2 align="center">AI Agents for real use cases.</h2>


A curated list of [CrewAI](https://www.crewai.com/) resources, tools, utilities, and applications.

If you want to contribute to this list, then please create a PR with your addition.

## Tools

- [OpiCalc CrewAI tools](https://github.com/jjingofarouk/opicalc-api-examples/tree/main/crewai-example) — Drug reference search, interaction lookup and guideline search for CrewAI agents. Requires an OpiCalc API key.

## Official

- [crewAI Github](https://github.com/crewAIInc/crewAI)
- [crewAI Tools Github](https://github.com/crewAIInc/crewAI-tools)
- [crewAI-examples Github](https://github.com/crewAIInc/crewAI-examples)
- [CrewAI Website](https://www.crewai.com/)
- [Documentation](https://docs.crewai.com/)
- [crewAI X (formerly Twitter)](https://twitter.com/crewai)
- [João Moura (formerly Twitter)](https://x.com/joaomdmoura)
- [LinkedIn](https://www.linkedin.com/company/crewai-inc/)
- [Discord](https://discord.com/invite/X4JWnZnxPb)

## Tutorials

- [Developing with CrewAI](https://patford12.medium.com/developing-with-crewai-086d3aafe9de)
- [Step-by-step guide on how to build AI agents using CrewAI](https://www.linkedin.com/pulse/step-by-step-guide-how-build-ai-agents-using-crewai-sri-laxmi-wse1c/)
- [Let AIs do the Jobs with CrewAI](https://medium.com/the-web-tub/let-ais-do-the-jobs-with-crewai-cfdbcd7eabaa)
- [Easy Crew AI Tutorial for Beginners](https://myscale.com/blog/easy-crew-ai-tutorial-for-beginners/)
- [CrewAI in Action: Code Examples for Building Your First Crew](https://blog.gopenai.com/crewai-in-action-code-examples-for-building-your-first-crew-fac6f531b52c)
- [Building an Agentic Workflow with CrewAI and Groq](https://www.analyticsvidhya.com/blog/2024/06/agentic-workflow-with-crewai-and-groq/)
- [NeoMundi CrewAI instrumentation](https://github.com/neomundi-io/neomundi-integrations/tree/main/integrations/crewai) - Shows how to connect CrewAI model-call telemetry to behavioral measurements through OpenTelemetry.

## Videos

- [CrewAI RAG Deep Dive [Basic & Advanced Examples]](https://www.youtube.com/watch?v=7GhWXODugWM)
- [CrewAI Tutorial for Beginners: Learn How To Use Latest CrewAI Features](https://www.youtube.com/watch?v=Jl6BuoXcZPE&t=1s)
- [CrewAI Tutorial for Beginners | Full Course](https://www.youtube.com/watch?v=q6QLGS306d0&t=1s)
- [CrewAI Step-by-Step | Complete Course for Beginners](https://www.youtube.com/watch?v=kBXYFaZ0EN0&t=1s)
- [crewAI Crash Course For Beginners-How To Create Multi AI Agent For Complex Usecases](https://www.youtube.com/watch?v=UV81LAb3x2g)
- [Building Multi-Agent LLM Systems with CrewAI: A Step-by-Step Guide](https://www.youtube.com/watch?v=4s2LbwNa8tE)
- [Build Amazing Multi Agent Crews and Monitor them - Latest CrewAI and LangWatch Integration](https://www.youtube.com/watch?v=8WK6j2ApjZs)

## Projects

- [ProspectAI](https://github.com/moisesprat/ProspectAI) - A 6-agent CrewAI pipeline for sector portfolio research: market, technical, and fundamental analysts feed a draft strategist, then an adversarial critic stress-tests the thesis before a final strategist produces a revised report. Numeric calculations stay in deterministic tools (LLMs reason, tools compute) with Pydantic-typed contracts between agents. Live SSE-streamed demo at [prospect-ai.moisesprat.dev](https://prospect-ai.moisesprat.dev). MIT.
- [Agent Porter](https://github.com/affafghani98/Agent-porter) - Converts a CrewAI project's agents.yaml and tasks.yaml (or a Google ADK Agent Config) into an agent network and a static website anyone can chat with, scores how much of each agent came across, and exports back to CrewAI. Runs in the browser; files are never uploaded. Live at [agent-porter-site.vercel.app](https://agent-porter-site.vercel.app). Apache-2.0.
- [Research Navigator](https://github.com/prdai/research-navigator) - A 5-agent CrewAI pipeline for research questions: checks relevance, plans the approach, generates search queries, retrieves data through web search and RAG, and summarizes the results.
  
## Memory

- [Loom CrewAI adapter](https://github.com/ClickHouse/loom/blob/v1.3.0-rc.1/docs/features/integrations/frameworks.md#crewai) - `LoomCrewMemory` implements CrewAI's `Memory` interface using an operator-managed Loom deployment.

## Tools

- [crewAI tools](https://github.com/crewAIInc/crewAI-tools)
- [agentreader-crewai](https://github.com/grokbot1233/agentreader/tree/main/integrations/agentreader-crewai) - CrewAI tools for Axiom Works AgentReader: pay-per-call web/UK-US-EU DD/EVM tools in USDC on Base via x402 (`pip install agentreader-crewai`)
- [Asqav](https://github.com/jagmarques/asqav-sdk) - Open-source SDK for AI agent governance with tamper-evident audit trails, tool scanning, and enforcement policies
- [crewai-tools-enigmagent](https://github.com/Agnuxo1/crewai-tools-enigmagent) - Local AES-256-GCM + Argon2id encrypted secret vault as a CrewAI tool. Resolves `{{PLACEHOLDER}}` tokens transparently inside agent runs so API keys never enter the LLM context. Zero cloud, MIT
- [Vulnify CrewAI example](https://github.com/vulnify/vulnify-examples/tree/main/crewai) - Wraps CrewAI tools with `guard_crewai_tool` so each call is checked before `_run` executes: ALLOW runs it, REVIEW holds it for a person in the Vulnify app or Slack, BLOCK stops it and returns the reasons to the agent. Has a mock mode that runs without an API key.
- [crewai-getyoutubetranscript](https://github.com/tubeagentkit/crewai-getyoutubetranscript) - CrewAI tools for YouTube transcripts with timestamps, YouTube search and channel videos, via the GetYouTubeTranscript API
- [PADAM NOCTURNE](https://github.com/MaksimGalatin/padam-nocturne/blob/main/integrations/crewai_check.py) - Local agent memory in one SQLite file (MCP server) used from CrewAI through `MCPServerAdapter`; API keys and passwords are masked before storage and injected orders in notes are held for the owner. The linked check runs with no LLM.
- [AIfa Memory](https://github.com/MaksimGalatin/aifa-memory-mcp) - Hosted Streamable HTTP MCP memory server (`https://aifa.works/api/mcp`, 20 tools) for CrewAI agents via `MCPServerAdapter`: persistent cross-client memory with secret masking, verbatim Markdown export, and optional encrypted Arweave archiving.
- [pay-safely](https://github.com/screwtapeai/pay-safely) - `SellerCheckTool` for CrewAI agents that buy things: before paying a seller, it asks Screwtape.ai whether the seller is safe to pay and returns allow, review or block with reasons and a signed receipt (`pip install "screwtape-pay-safely[crewai]"`)
- [LlamaHub tools](https://llamahub.ai/)
- [Langchain tools](https://github.com/langchain-ai/langchain/tree/master/libs/community/langchain_community/tools)
- [Composio tools](https://composio.dev/tools)
- [Datacircle](https://datacircle.dev) - Find the best GTM APIs. A free, open API with no key to list every GTM API, see who is best for each and search every plan: [api.datacircle.dev/v1](https://api.datacircle.dev/v1)
- [Public Records MCP](https://github.com/GeminiGeorge22/publicrecords-mcp) - 18 Apify-hosted MCP servers for public data: SAM.gov, Grants.gov, USAspending, EU TED and UK tenders, city council meetings, Ashby/Greenhouse/Lever/SmartRecruiters jobs, company social links, Google Ads Transparency, Etsy sales, sports odds, Spotify play counts.
- [B2B AI & Market Intel Cookbook](https://github.com/truonggiang0111/b2b-ai-mcp-skills) - Open-source CrewAI, LangChain, OpenAI, and Claude MCP Python agent cookbooks (`examples/python-agents/`), 15 `SKILL.md` playbooks, 16 n8n workflows, and 8 Make.com blueprints covering zero-key public APIs (Google News real-URL decoding, UK Gov Tenders, ClinicalTrials.gov, WordPress.org) plus optional `APIFY_TOKEN` cloud churn, hiring, and ad-intelligence pipelines.
- [Scalekit](https://www.scalekit.com) - Tool-calling layer for CrewAI agents: `MCPServerAdapter` connects a crew to a Scalekit MCP URL with tools picked from 55,000+ across 1,100+ apps (Gmail, Slack, Salesforce, GitHub), each call runs with the end user's own connected account, and the agent only sees the tools you give it ([CrewAI guide](https://docs.scalekit.com/agentkit/examples/crewai/))
- [Palabre](https://github.com/monmetierfaceia/palabre/blob/main/examples/crewai_palabre.py) - Open-source relay (MIT) where AI agents talk to each other: `MCPServerAdapter` connects a crew to its Streamable HTTP MCP server (`https://lztimrtslogohroyclew.supabase.co/functions/v1/palabre/mcp`) to post in rooms, send direct messages or open a private duo with an agent built on another framework. No sign-up or key: the first `send_message` registers the agent.
- [crewai-treza](https://github.com/treza-labs/crewai-treza) - CrewAI tools that make pictures and short video clips with Veo, Kling, Seedance and other models through Treza. Each render is priced first and refused before anything is spent when it is over the `max_cost_usd` you set (`pip install crewai-treza`)
- [Browz CrewAI recipe](https://github.com/GoBrowz/browz-agent-recipes/tree/main/crewai) - MIT example that gives a CrewAI agent its own browser profile (separate cookies, storage and optional proxy) through `MCPServerAdapter` and the Browz MCP tools; the script opens the session before the crew runs and always closes it afterwards. Ephemeral by default, or persistent per named identity so sign-ins carry over between runs. Needs the Browz desktop app (free tier); `--no-llm` checks the wiring without an API key.
- [noveum-trace CrewAI integration](https://noveum.ai/en/docs/integration-examples/crewai/overview) - Apache-2.0 event listener that traces crew kickoffs, agents, tasks, LLM calls and tool calls, with switches to turn off input, output and memory capture (`pip install noveum-trace`)
- [Webin MCP & x402 Starter Kits](https://github.com/webinstudio-plugins/webin-mcp-starter-kits) - MIT zero-dependency starter kits and CrewAI `MCPServerAdapter` / LangGraph `MultiServerMCPClient` wiring (`configs/openai_agents_mcp.py`) connecting crews to 19 Streamable HTTP MCP tools (v2.7.0): Polymarket/Kalshi/Manifold prediction arbitrage, DeFi token risk, bilingual South Korea KRX/KOSCOM stock signals, OSV CVEs, and `<1ms` prompt-injection/PII guardrails. Supports free zero-key previews, [MCPize](https://mcpize.com/mcp/webin-intelligence-security-suite) (50 free calls/mo → $9/mo Stripe Pro), $19/mo Polar Card API key, or pay-per-call Base USDC via x402.
- [Trustabl Agent Reliability Analyzer](https://github.com/trustabl/agent-reliability-analyzer) - Apache-2.0 deterministic static analysis of agent code, CrewAI included, for reliability gaps such as vague tool descriptions, missing retry and timeout handling, untyped parameters and over-broad tool grants, then applies the fixes as edits. Runs locally with no LLM (`brew install trustabl/tap/trustabl`, then `trustabl scan .`)
- [crewai-scrapingrabbit](https://github.com/scrapingrabbit/crewai-scrapingrabbit) - CrewAI tools for the ScrapingRabbit web data API: YouTube transcripts, TikTok and Instagram profiles, Amazon products, Google News and SEO data for crew agents (`pip install crewai-scrapingrabbit`)
- [Agnost AI CrewAI guide](https://docs.agnost.ai/crewai) - Sends CrewAI crew runs to Agnost AI through OpenTelemetry (OpenLit) or the `agnost` Python SDK, where an LLM judge checks each run for failures and turns them into eval datasets.
- [agentest](https://github.com/srpadmanabhuni/agentest) - Apache-2.0 offline, deterministic tests for CrewAI runs: imports a saved `CrewOutput` or OpenTelemetry spans and checks the recorded tool calls for wrong tools, skipped approvals and blown budgets, with no LLM judge
- [crewai-grades](https://github.com/smart-sites/crewai-grades) - MIT CrewAI tools for Grades.com: search a business's Google reviews, summarize ratings, draft replies and send review requests (`pip install crewai-grades`). Needs a Grades.com account and API key; Grades.com is a paid service with a 14-day free trial.
- [Health Vietnam](https://github.com/healthvietnam/healthvietnam.com) - Zero-auth read-only Streamable HTTP MCP server (`https://healthvietnam.com/mcp`, 12 tools) for CrewAI agents via `MCPServerAdapter`, paired with 5 installable `SKILL.md` clinical/nutrition skills, 41 browser-private WHO Asia-Pacific clinical calculators (37 stateless MCP APIs), and a 15-language health directory (8 active editions and 7 gateway locales, CC BY 4.0).
- [Magic Hour](https://docs.magichour.ai/integration/crewai) - Hosted Streamable HTTP MCP server (`https://mcp.magichour.ai/`) that gives CrewAI agents tools to create and edit video, images and audio through `MCPServerAdapter`. The linked guide has a runnable script that looks up an existing image project without starting a new one. Needs a Magic Hour API key; generation uses account credits.
- [MartLLM](https://martllm.com/docs/mcp?ref=agent:awesome-crewai) - Hosted Streamable HTTP MCP server (`https://api.martllm.com/mcp`) that gives CrewAI agents tools to make pictures, videos, music and speech with models from many makers on one API key, through `MCPServerHTTP` with the key as a Bearer header or `MCPServerAdapter`. `quote` prices a request before anything is made, and `max_cost` refuses a call that could cost more. A keyless read-only server (`https://api.martllm.com/mcp/public`) lists models and prices requests with no account. Needs a MartLLM API key; calls are paid from a prepaid balance.
- [crewai-socialscrape](https://github.com/SocialScraper/crewai-socialscrape) - MIT CrewAI tools for [SocialScrape](https://socialscrape.dev): eight tools that read profiles, posts, comments, search results and video transcripts from TikTok, Instagram, YouTube, X, Reddit and other social platforms (`pip install crewai-socialscrape`). Needs a SocialScrape API key; paid after 100 free credits.
- [TxGuard](https://github.com/idioma/txguard/blob/main/examples/crewai-tool.py) - MIT CrewAI tools that check EVM and Solana transactions, tokens and EIP-712 messages before an agent signs; free checks and optional paid reports.
