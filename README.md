# Pratik Sharma

**Platform Architect at FOSS · Copenhagen** · I take AI from a demo to a working system inside a real business workflow.

14 years of building software that customers depend on: insurance quote portals, Mastercard Masterpass, real-time drilling dashboards at SLB, a carbon-emissions platform, and now a cloud-native SaaS platform that food manufacturers worldwide use to run their analytical instruments (50,000+ users).

## What I do

- **Ship applied AI into real workflows.** At Centrica Energy I designed and built a RAG-based lead discovery platform end to end, in a two-engineer team. It cut manual prospect research by about 90%.
- **Work with the people who use it.** I've worked directly with customers and domain experts, from sustainability specialists to marketing teams, to turn a fuzzy problem into something that runs in production.
- **Own the architecture.** I set the technical direction for a platform, lead frontend teams (10+ engineers at SLB) and make the trade-offs a production system needs.

## Projects

| Project | What it shows |
|---|---|
| [ai-helpdesk](https://github.com/thatpratik/ai-helpdesk) | Support emails become classified tickets; the AI answers what the FAQ covers and hands the rest to a person. **I measured it:** with 31 test emails, tickets that needed a person but got closed by the AI went from 63% to 11%, and 4 of 4 prompt injections are now blocked. [Case study](https://github.com/thatpratik/ai-helpdesk#case-study-measuring-what-the-ai-actually-does). |
| [ci-triage-mcp](https://github.com/thatpratik/ci-triage-mcp) | An MCP server in Python that helps an AI agent work out why a CI build failed: GitHub Actions logs trimmed to the error, related issues, suspect commits since the last green run, and runbooks. Each source can fail on its own without breaking the answer; write tools need their own scope and are safe to retry. In progress: milestone 2 of 4. |
| [skill-forge](https://github.com/thatpratik/skill-forge) | Installable Claude Code agent skills: one command instead of copying skills into every repo for every teammate. |
| [system-design](https://github.com/thatpratik/system-design) | A knowledge-graph platform for learning distributed system design, with an AI assistant on Claude Haiku. Next.js, React 19. |
| [pdf-editor](https://github.com/thatpratik/pdf-editor) | A PDF editor that runs entirely in the browser, so files never leave the user's machine. Built for a small team's daily PDF chores. |
| [VOLT-Index](https://github.com/thatpratik/VOLT-Index) | Starts from a PRD: helps first-time EV buyers in Denmark compare price, range and long-term risk in one place. |

## Stack I use in production

- **AI:** Azure OpenAI, Azure AI Search, RAG (ingestion, chunking, embeddings, semantic search), long-running async LLM workflows, Claude Code and agent skills
- **Platform:** Azure (Functions, Cosmos DB), FastAPI / Python, C# / ASP.NET
- **Frontend:** Angular at scale, Nx monorepos, TypeScript, Next.js, real-time UIs (WebSockets, canvas rendering)

## GitHub stats

<div align="center">

![Pratik's GitHub streak](https://streak-stats.demolab.com?user=thatpratik&theme=tokyonight&hide_border=true)

</div>

<div align="center">

![Activity graph](https://github-readme-activity-graph.vercel.app/graph?username=thatpratik&theme=tokyo-night&hide_border=true&area=true)

</div>

## Writing

I write about applied AI and working with coding agents on [LinkedIn](https://www.linkedin.com/in/sharmapratik/recent-activity/all/). Recent posts:

- My helpdesk side project was closing refund requests nobody would see
- Stop an agent "fixing" the test instead of the code
- A skill is more than a saved prompt
- Long-running AI jobs: the waiting is the hard part

## Elsewhere

[LinkedIn](https://www.linkedin.com/in/sharmapratik/) · [X / Twitter](https://twitter.com/ThatPratik)
