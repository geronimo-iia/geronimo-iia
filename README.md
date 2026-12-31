# Jérome Guibert · geronimo-iia

![](diving.jpeg)

Got my first computer at 6 — an Oric Atmos 48K. Never really stopped.

> Architecture is about reducing complexity for the teams that come after — not just picking the right tools. 
> Systems should remain understandable over time — by humans, not just machines.


Data Architect · Systems Engineer  
Rust · Python · AWS · Terraform · Databricks· Snowflake   
Normandy, France

## What I'm building

I design and build systems where AI is **engineered**, not improvised. Three principles guide most of my work:

- Knowledge is a first-class system
- Agents are structured operators, not autonomous chaos
- AI must be engineered — not just prompted

Most of my projects map to this flow:

```
Knowledge → Context → Execution → Agents → Observability
```

The first objective is not autonomy. It is control.

## Projects

The Rust work is where I take an idea seriously enough to implement it from scratch.

### Rust

- **[xform](https://github.com/geronimo-iia/xform)** — Loop-fused monadic transducers and behavior trees compiled into flat, zero-allocation state machines for sync/async push & pull pipelines — pure safe Rust, `#![no_std]`, zero proc-macros
- **[sokm-core](https://github.com/geronimo-iia/sokm-core)** — Self-Organizing Kernel Memory — incremental associative learning without backprop or batch training, implementing Hoya (2005)
- **[spsc-ring](https://github.com/geronimo-iia/spsc-ring)** — Lock-free SPSC ring buffer — sequence-number protocol, cache-line padded, zero dependencies
- **[spma](https://github.com/geronimo-iia/spma)** — Unsupervised anomaly detection for discrete event sequences via MDL-based grammar induction (SP Multiple Alignment) — F1=0.893 on HDFS, no labels
  - [spma-experiments](https://github.com/geronimo-iia/spma-experiments) — validation experiments and benchmark results
- **[petgraph-live](https://github.com/geronimo-iia/petgraph-live)** — Generation-keyed graph cache with persistence and algorithms
- **[qjl-sketch](https://github.com/geronimo-iia/qjl-sketch)** — CPU-efficient vector compression with strong accuracy trade-offs

### Knowledge & AI Systems

- **[llm-wiki](https://github.com/geronimo-iia/llm-wiki)** — Git-backed wiki engine with MCP server — documentation that compounds over time
  - [llm-wiki-skills](https://github.com/geronimo-iia/llm-wiki-skills) — ingestion, research, and knowledge graph workflows
  - [llm-wiki-hugo-cms](https://github.com/geronimo-iia/llm-wiki-hugo-cms) — render your wiki as a static site
  - [asdf-llm-wiki](https://github.com/geronimo-iia/asdf-llm-wiki) — asdf plugin

- **Agent Systems** — skills and context for AI-assisted development: [agent-skills](https://github.com/geronimo-iia/agent-skills)

### Software Engineering

- **[async-btree](https://github.com/geronimo-iia/async-btree)** — Async behavior tree — composable, awaitable control flow
- **[networkx-query](https://github.com/geronimo-iia/networkx-query)** — Query layer for NetworkX graphs
- **[async-rx](https://github.com/geronimo-iia/async-rx)** — Reactive programming for async Python

### Infrastructure

- **[terraform-aws-tf-registry](https://github.com/geronimo-iia/terraform-aws-tf-registry)** — Private serverless Terraform registry on AWS
- **[terraform-aws-tf-registry-cli](https://github.com/geronimo-iia/terraform-aws-tf-registry-cli)** — Python client for terraform-aws-tf-registry


## Outside of code

Becoming a beekeeper. First swarms incoming.

Turns out distributed systems also exist in nature.


*All projects and opinions here are my own — nothing here represents or engages my employer.*
