## Abdullah Fawad

**AI and automation engineer.** I build LLM-powered tools, agent backends and automated pipelines that run without someone watching them.

Most of my work sits where language models meet real systems: giving agents tools over MCP, wiring model output into databases and APIs, and scheduling jobs that collect data, decide something and publish the result.

### Selected work

**[ai-visibility-engine](https://github.com/MZYXPLX/ai-visibility-engine)** · TypeScript, Postgres, MCP
Measures how visible a brand is inside AI answer engines (ChatGPT, Gemini, Perplexity). It asks the engines real buyer questions, stores every answer and reports mention rate, share of voice, cited domains and sentiment. Exposed as a REST API with an OpenAPI spec and as an MCP server, so other agents can run scans themselves.

**[claude-paper-trader](https://github.com/MZYXPLX/claude-paper-trader)** · Python, Claude API, GitHub Actions
A forward-tested experiment: does Claude make better portfolio decisions than simple baselines on live prices? Scheduled GitHub Actions runs fetch prices, ask each strategy for target weights, apply the same code-enforced risk rules to all of them and rebuild a public dashboard. Paper money only, by design.

**[comic-reader](https://github.com/MZYXPLX/comic-reader)** · TypeScript, computer vision
Detects panels and speech bubbles on comic pages, erases the lettering and replays the page one panel and one bubble at a time. Runs entirely in the browser.

**personal-hub** (private) · React, Fastify, Tailscale
A personal dashboard whose data lives as Markdown files on my own PC, so both I and an AI assistant can read and edit it directly.

### What I work with

- **AI:** Claude and OpenAI APIs, Gemini, Perplexity, MCP servers, tool calling, structured output, LLM evaluation
- **Automation:** GitHub Actions, scheduled jobs, n8n, browser automation, REST integrations, Stripe and Twilio
- **Backend:** TypeScript, Node.js, Python, Fastify, Express, Postgres, SQLite, Docker
- **Frontend:** React, Next.js, Tailwind
- **No-code:** Bubble.io for production SaaS and B2B apps

### Get in touch

Open to freelance and full-time work in AI engineering and automation.
Portfolio: [mzyxplx.netlify.app](https://mzyxplx.netlify.app/)
