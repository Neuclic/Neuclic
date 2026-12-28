# 花梦燃 (Neuclic)

**AI Agent Engineer** — building reliable AI coding and agent systems, tool integrations, and browser-based workspaces.

- **Education:** B.S. Computer Science, South China University of Technology (2022–2026)
- **Languages:** English & Chinese (working languages)
- **Open to:** Vancouver, Toronto, London (no work visa required) · US (TN visa) · Shenzhen, Beijing, Hangzhou

![CD jewel-case spine shelf — ChatGPT, Claude, Grok, Gemini, Magpie, T3 Code, Go, TypeScript, Python, Rust, Docker, Kubernetes, Claude-Cage](./assets/cd-spines.svg)

<a href="https://neuclic.github.io/#ai-usage">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/token-usage-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="./assets/token-usage-light.png">
    <img alt="129.3B token usage in 2026 (interactive version on neuclic.github.io)" src="./assets/token-usage-light.png" width="679">
  </picture>
</a>

<sub>Token usage, May 6 – Dec 27, 2026: <b>129.3B tokens</b> (3.87B uncached) across 199 active days, 11 clients and 79 models — combined from Mac Magpie historical snapshots, the Windows workstation, and the Linux workspace, and rendered with open-source tokscale. Click the chart to open the interactive version on <a href="https://neuclic.github.io/#ai-usage">neuclic.github.io</a>.</sub>

## Focus

- **AI coding & agent systems** — Long-running agents with durable session state, streaming responses, and predictable failure handling.
- **Connecting models to tools** — Integrating language models with external tools (MCP), document retrieval (RAG), and isolated sandboxes.
- **Browser-based workspaces** — Web interfaces where developers can configure, run, and inspect agent tasks safely.
- **Practical engineering workflows** — Everyday developer tooling, clear error diagnostics, and reproducible environments.

## Open Source

- **[`Lee-xeo/Claude-Cage`](https://github.com/Lee-xeo/Claude-Cage)** — Collaborator (write access), **17 merged PRs**. Representative contributions:
  - [`#1645`](https://github.com/Lee-xeo/Claude-Cage/pull/1645) — Prevented opening a browser tab from dropping external network access on a control timeout.
  - [`#1641`](https://github.com/Lee-xeo/Claude-Cage/pull/1641) — Logged guest memory pressure during browser checks and retried once memory freed up.
  - [`#1639`](https://github.com/Lee-xeo/Claude-Cage/pull/1639) — Made proxy routing fail clearly on an invalid outbound network interface instead of silently switching interfaces.
  - [`#1638`](https://github.com/Lee-xeo/Claude-Cage/pull/1638) — Kept session monitoring and automatic account handoff working after `/clear`.
  - [`#1625`](https://github.com/Lee-xeo/Claude-Cage/pull/1625) — Kept structured error codes (`node.<stage>.<reason>`) intact when proxy connections fail.

## Writing

- **[Personal LLM Wiki](https://neuclic.github.io/personal-llm-wiki/)** — Live personal knowledge base maintained with LLMs.
- **[Research Blog & Portfolio](https://neuclic.github.io/)** — In progress.

---

**Stack:** Go · TypeScript · Python · Docker · MCP · RAG
