## Abdullah Fawad

**I'm a software engineer who builds AI into real business systems.**

A model on its own is a demo. I do the engineering that makes it part of a product: connecting it to the database, the billing flow and the APIs a business already runs on, putting rules around what it is allowed to do, and testing it so it keeps working after launch.

### Selected work

**[ai-visibility-engine](https://github.com/MZYXPLX/ai-visibility-engine)** · TypeScript, Postgres, MCP
A backend that tells a business how it shows up in AI answer engines (ChatGPT, Gemini, Perplexity). It asks the engines real buyer questions, stores every answer and reports mention rate, share of voice against competitors, cited domains and sentiment. Multi-brand, with a REST API, an OpenAPI spec and an MCP server so other systems and agents can run scans themselves. 145 tests in CI.

**[claude-paper-trader](https://github.com/MZYXPLX/claude-paper-trader)** · Python, Claude API, GitHub Actions
An experiment in trusting a model with decisions: Claude manages a paper portfolio on live prices, next to simple rule-based baselines. Every strategy passes through the same code-enforced risk rules and the same fee model, so the model can propose but never break the limits. Built to run on a schedule in GitHub Actions, with every decision recorded.

**[comic-reader](https://github.com/MZYXPLX/comic-reader)** · TypeScript, computer vision
Detects panels and speech bubbles on comic pages with an in-browser vision model, then replays the page one panel and one bubble at a time. Nothing is uploaded.

**personal-hub** (private) · React, Fastify, Tailscale
A personal dashboard whose data lives as Markdown files on my own PC, so both I and an AI assistant can read and edit it directly.

### How I work

- **AI that fits the system around it:** tool calling, MCP servers, structured output and evaluation, using the Claude, OpenAI, Gemini and Perplexity APIs
- **Integration with what the business already uses:** REST APIs, Stripe billing, Twilio, Postgres, scheduled jobs, n8n and GitHub Actions
- **Production habits:** tests, CI, typed code, documented decisions and guardrails written in code, not in prompts
- **Stack:** TypeScript, Node.js, Python, React, Next.js, Fastify, Postgres, Docker, plus Bubble.io for SaaS and B2B apps

### Get in touch

Open to freelance and full-time work.
Portfolio: [mzyxplx.netlify.app](https://mzyxplx.netlify.app/)
