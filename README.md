<h1 align="center">Nathan de Oliveira dos Santos</h1>

<p align="center">
  <strong>Software developer</strong> &nbsp;·&nbsp; Computer Science student at <a href="https://uenf.br/portal/" title="Universidade Estadual do Norte Fluminense Darcy Ribeiro">UENF</a> &nbsp;·&nbsp; Brazil &nbsp;·&nbsp; <a href="https://www.linkedin.com/in/nathan-oliveira-santos"><strong>LinkedIn</strong></a>
</p>

<p align="center">
  I build developer tools in <strong>Rust</strong>, subscription APIs in <strong>C#</strong> and AI assistants in <strong>Python</strong>.
</p>

## Favorite projects

[![Ikore — an open-source Rust desktop app for AI coding agents](assets/ikore.svg)](https://github.com/Nathan-dOS/Ikore)

<p align="center">
  <a href="https://github.com/Nathan-dOS/Ikore"><img src="assets/source.svg" alt="Source code" title="Ikore source code"></a>
  <a href="https://github.com/Nathan-dOS/Ikore/blob/main/docs/architecture.md"><img src="assets/architecture.svg" alt="Architecture" title="Architecture and design decisions"></a>
  <a href="https://github.com/Nathan-dOS/Ikore/blob/main/docs/images/ikore-tour.gif"><img src="assets/tour.svg" alt="Product tour" title="Watch the Ikore tour"></a>
</p>

I created **[Ikore](https://github.com/Nathan-dOS/Ikore)** to give developers control over what AI coding agents can change. I built the native Windows app with Rust, GPUI, Tokio and SQLite.

- **Agent orchestration** — A six-stage pipeline pauses for human review at four checkpoints. The Rust host manages tool access, restricts file writes and records which checks ran.
- **Hybrid retrieval** — [Sky](https://github.com/Nathan-dOS/Ikore/tree/main/crates/ikore-sky/src/search) finds project notes linked to code. It combines BM25 keyword search, local embeddings and graph traversal using [reciprocal rank fusion](https://github.com/Nathan-dOS/Ikore/blob/main/crates/ikore-sky/src/search/fusion.rs).

> With shorter metadata, Sky’s search results used an estimated **25% fewer tokens** in a synthetic benchmark.

### University projects

| Project | Technical focus |
| --- | --- |
| [P2P File Sharing](https://github.com/Nathan-dOS/MGN-P2P) | A Python client that watches a folder and finds shared files using a Kademlia DHT. |
| [Zombies vs Humans](https://github.com/Nathan-dOS/TrabalhoConcorrente) | Concurrent Java simulation with one thread per character on a shared board. |
| [Online Chat](https://github.com/Nathan-dOS/MGN-Chat) | Direct and group messaging with Python and ZeroMQ. |
| [Room Reservations](https://github.com/Nathan-dOS/ReservationSystem) | Role-based booking and availability checks with ASP.NET Core and SQLite. |

## Languages and tools

<p align="center">
  <img src="https://skillicons.dev/icons?i=rust,py,cs,ts,js,java,html,css" alt="Rust, Python, C#, TypeScript, JavaScript, Java, HTML and CSS"><br>
  <img src="https://skillicons.dev/icons?i=dotnet,react,nodejs,postgres,sqlite,git,docker,githubactions" alt=".NET, React, Node.js, PostgreSQL, SQLite, Git, Docker and GitHub Actions">
</p>

**AI systems** &nbsp; Hybrid RAG · Context engineering · Tool calling · [MCP](https://github.com/Nathan-dOS/Ikore/tree/main/crates/ikore-core/src/mcp) · Ollama · CrewAI<br>
**Systems and data** &nbsp; Tokio · Tree-sitter · SQL · PostgreSQL · SQLite<br>
**Web development** &nbsp; ASP.NET Core · React · Node.js
