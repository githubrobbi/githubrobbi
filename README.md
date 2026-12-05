<h1 align="center">Robert Nio</h1>
<h3 align="center">Senior Rust Engineer</h3>

<p align="center">
  Systems, data pipelines and developer tooling · Backend at scale (e.g. Kafka) · AI-agent tooling
</p>

<p align="center">
  <a href="https://docenta.ai"><img alt="docenta.ai" src="https://img.shields.io/badge/docenta.ai-visit-blue?style=flat"></a>
  <a href="https://github.com/skyllc-ai/UltraFastFileSearch"><img alt="UFFS (Rust)" src="https://img.shields.io/badge/UFFS-Rust-blue?style=flat"></a>
  <a href="https://uffs.io"><img alt="uffs.io" src="https://img.shields.io/badge/uffs.io-visit-blue?style=flat"></a>
  <a href="https://github.com/githubrobbi/md2html"><img alt="md2html (Rust)" src="https://img.shields.io/badge/md2html-Rust-blue?style=flat"></a>
  <a href="mailto:robert.nio@nios.net"><img alt="Email" src="https://img.shields.io/badge/Email-contact-lightgrey?style=flat"></a>
  <a href="https://www.linkedin.com/in/robert-nio-46029a/"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-connect-lightgrey?style=flat"></a>
</p>

---

I build systems software in Rust where correctness and measured performance matter: search and indexing engines, data pipelines and developer tooling. I currently write Rust for in-vehicle software as a contract engineer. Before that I spent more than two and a half years shipping Kotlin and Java backend services for financial products at Intuit, behind feature flags and staged rollouts.

I work agent-first. I set the design, the API boundaries and the quality bar, and AI coding agents do most of the typing. Every change passes the same gates: Clippy pedantic, nursery and cargo lints at deny, no unwrap in production code, property tests, fuzzing, and supply-chain checks with cargo-deny and cargo-vet. The gates live in a reusable template, so every new project starts with them on day one.

Numbers without a method are just marketing, so for my open-source work every performance claim links to how it was measured.

### Projects

- **docenta** (Rust, private code)  
  An agent-first retrieval engine, 76 crates. It indexes local files, mail, chats and git history and serves them to AI agents over MCP, with lexical, semantic and entity-graph retrieval.  
  Site → https://docenta.ai

- **UFFS, Ultra Fast File Search** (Rust, open source, MPL-2.0)  
  NTFS search engine for Windows. It reads the Master File Table directly and answers from a resident daemon. Across all 30 measured head-to-head cells it is faster than Everything at the median, about 2.8 times on the median query; the methodology, the raw logs and the workloads where it regressed against its own earlier version are all published.  
  Repo → https://github.com/skyllc-ai/UltraFastFileSearch · Site → https://uffs.io · Benchmark write-up → https://uffs.io/blog/benchmarking-against-everything/

- **TTAPI** (Rust, private code, public overview)  
  A multi-crate Rust workspace for options analytics and market data, built for my own trading firm. Its multithreaded analytics engine began in 2022 as my rewrite of a two-hour Python and pandas run over more than a million option prices: with a better algorithm and Polars it fell to about five minutes, then to under a second.  
  Overview → https://githubrobbi.github.io/rust-systems-portfolio/ttapi-one-pager.html

- **md2html** (Rust, open source, MIT or Apache-2.0)  
  Markdown-to-HTML renderer with no dependencies beyond the Rust standard library and unsafe code forbidden. It passes all 652 CommonMark specification examples and ships through Homebrew.  
  Repo → https://github.com/githubrobbi/md2html

- **rust-forge-template** (open source)  
  The quality gates above as a reusable project template: deny-level Clippy, cargo-deny and cargo-vet, CodeQL, commit linting, automated releases and a nightly canary.  
  Repo → https://github.com/skyllc-ai/rust-forge-template

### Experience

- **Ford Motor Company**, Senior Rust Developer (contract), Oct 2026 to present. Rust services for in-vehicle software.
- **Intuit**, Software Engineer II, Backend, Nov 2023 to Jul 2026. Kotlin and Java services across GraphQL, REST and Kafka.
- **SKY, LLC**, Co-owner and Lead Software Engineer, 2017 to present. My own company, and the home of the projects above.
- **NFB, Inc.**, Co-owner and Lead Software Engineer, 2001 to 2016. My own company: a trading platform in C++, and the software that ran its bakery business.

### How I work

- Design first: the API boundaries and the data types are settled before any code is written.
- Measure first: benchmark before and after a change, and publish the method.
- Ship in small, separately reviewed steps, each with its tests.

### Write-ups

- Panic-Free Rust APIs → https://githubrobbi.github.io/rust-systems-portfolio/posts/panic-free-rust-apis.html
- Bench-First Rust Development → https://githubrobbi.github.io/rust-systems-portfolio/posts/bench-first-rust-development.html

### Tech

`Rust` `Tokio` `Polars` `tracing` `Criterion` `proptest` `cargo-fuzz` `TLA+` `Kotlin` `Java` `Kafka` `GraphQL` `Python`
