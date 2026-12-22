# Nathan de Oliveira dos Santos

**Software developer** &nbsp;·&nbsp; Computer Science student at [UENF](https://uenf.br/portal/ "Universidade Estadual do Norte Fluminense Darcy Ribeiro") &nbsp;·&nbsp; Brazil &nbsp;·&nbsp; [LinkedIn](https://www.linkedin.com/in/nathan-oliveira-santos)

I build developer tools in Rust. My other work includes subscription APIs in C# and Python agents that schedule appointments over WhatsApp.

## Favorite projects

[![Ikore — an open-source Rust desktop app for AI coding agents](assets/ikore.svg)](https://github.com/Nathan-dOS/Ikore)

I created **[Ikore](https://github.com/Nathan-dOS/Ikore)** so developers can decide what coding agents may change and verify what they actually did. It’s a native Windows app built with Rust, GPUI, Tokio and SQLite.

- **Agent orchestration** — A six-stage pipeline pauses for human review at four checkpoints. The Rust host controls tool access for each agent, restricts file writes and records which checks ran.
- **Hybrid retrieval** — [Sky](https://github.com/Nathan-dOS/Ikore/tree/main/crates/ikore-sky/src/search) finds project notes linked to source code. It combines BM25 keyword search, local embeddings and graph traversal with [reciprocal rank fusion](https://github.com/Nathan-dOS/Ikore/blob/main/crates/ikore-sky/src/search/fusion.rs). When code changes, Sky flags outdated notes without calling a model.

> **Can a code graph fill gaps in search results?**
>
> I tested adding one fact when an import and a documentation link pointed to the same file. On a synthetic benchmark, the search retrieved all required evidence for **118 of 120 questions**, up from **115**. Shorter metadata reduced the estimated token count of the retrieved text by **25%**.

<details>
<summary><strong>Inside the experiment</strong> · Tracing an invoice across two Rust modules</summary>

One question asked how a batch avoids accepting the same invoice twice and how it calculates the total due. Sky found the duplicate check in `remittance.rs` but missed the calculation in `billing.rs`.

The note about the duplicate check linked to the billing module. The code also imported `Invoice` from that module. Together, those clues led to the missing calculation. The import alone couldn’t establish which method ran.

I measured retrieval on 120 answerable questions. Across all 144 queries, including 24 without an answer, the estimated size of the search results fell from 106,518 to 79,858 tokens. All 24 unanswerable queries still returned results. Knowing when to abstain is a separate problem.

</details>

[Source code](https://github.com/Nathan-dOS/Ikore) &nbsp;·&nbsp; [Architecture](https://github.com/Nathan-dOS/Ikore/blob/main/docs/architecture.md) &nbsp;·&nbsp; [Product tour](https://github.com/Nathan-dOS/Ikore/blob/main/docs/images/ikore-tour.gif)

### University projects

| Project | Technical focus |
| --- | --- |
| [P2P File Sharing](https://github.com/Nathan-dOS/MGN-P2P) | Automatic folder monitoring and file discovery with a Kademlia DHT in Python. |
| [Zombies vs Humans](https://github.com/Nathan-dOS/TrabalhoConcorrente) | Concurrent Java simulation with one thread per character on a shared board. |
| [Online Chat](https://github.com/Nathan-dOS/MGN-Chat) | Direct and group messaging with Python and ZeroMQ. |
| [Room Reservations](https://github.com/Nathan-dOS/ReservationSystem) | Role-based booking and availability checks with ASP.NET Core and SQLite. |

## Languages and tools

**Languages** &nbsp; `Rust` `Python` `C#` `TypeScript` `JavaScript` `Java` `SQL`

**AI systems** &nbsp; Hybrid RAG · Context engineering · Tool calling · [MCP](https://github.com/Nathan-dOS/Ikore/tree/main/crates/ikore-core/src/mcp) · Ollama · CrewAI<br>
**Web and data** &nbsp; ASP.NET Core · React · Node.js · PostgreSQL · SQLite<br>
**Development** &nbsp; Git · Docker · GitHub Actions · Tree-sitter
