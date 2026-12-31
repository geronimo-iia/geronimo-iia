# Jérome Guibert · geronimo-iia

![](diving.jpeg)

I got my first machine at 6—an Oric Atmos 48K. Forty-five years later, I am still that same curious kid taking things apart to see how they tick. Computing isn't just my job; it's my lifelong passion.

My friends and peers call me a **Systems Architect**. While my career spans data platforms, cloud infrastructure, and distributed engines, my real joy lies in tackling hard problems from first principles—especially when someone tells me, *"That's impossible."*

To me, good architecture isn't about collecting shiny tools or building clever abstractions that only one person understands. It's about taming complexity so the engineers who come after you can actually reason about the system.

**Systems Architect · Builder · Normandy, France**  
*Rust · Python · AWS · Terraform · Databricks · Snowflake*

## How I Think & Build

Whether I am designing a production data platform or exploring a weekend rabbit hole, I believe AI and software should be **engineered**, not improvised:

* **Clarity over magic:** If an abstraction fights the language or hides what the machine is actually doing, it's time to rethink the design.
* **Control before autonomy:** Knowledge, context, and execution pipelines should be deterministic, observable, and predictable.
* **Learn by building:** To truly understand a system—from data architectures to AI runtimes—I like stripping away the magic and engineering the core mechanics myself.

## What I'm building

### Rust — Zero-Cost & From-Scratch Experiments

Rust is my playground when performance, memory layout, and strict guarantees matter:

* **[xform](https://github.com/geronimo-iia/xform)** — My latest obsession: loop-fused monadic transducers and behavior trees compiled into flat, zero-allocation state machines in pure safe Rust (`#![no_std]`, zero proc-macros). Born after years of trying—and failing—to make transducers fly in higher-level languages.
* **[petgraph-live](https://github.com/geronimo-iia/petgraph-live)** — Generation-keyed graph cache with persistence and algorithms
* **[qjl-sketch](https://github.com/geronimo-iia/qjl-sketch)** — CPU-efficient sign-based vector compression and scoring with append-only persistence.
* **[spsc-ring](https://github.com/geronimo-iia/spsc-ring)** — A lock-free, cache-line padded single-producer single-consumer ring buffer with zero dependencies.
* **[sokm-core](https://github.com/geronimo-iia/sokm-core)** — Self-Organizing Kernel Memory — incremental associative learning without backprop or batch training, implementing Hoya (2005)
* **[spma](https://github.com/geronimo-iia/spma)** — Unsupervised anomaly detection via grammar compression (SP Multiple Alignment) — reaching F1=0.893 on HDFS logs with zero labels: 
  * **[spma-experiments](https://github.com/geronimo-iia/spma-experiments)** — Validation benchmarks and hypothesis testing

### Knowledge, Agents & Python

* **[llm-wiki](https://github.com/geronimo-iia/llm-wiki)** — A Git-backed wiki engine with an MCP server built so knowledge compounds over time:
  * **[llm-wiki-skills](https://github.com/geronimo-iia/llm-wiki-skills)** — Claude Code workflows for ingestion, research, linting, and graph traversal
  * **[llm-wiki-hugo-cms](https://github.com/geronimo-iia/llm-wiki-hugo-cms)** — Render your wiki directly as a static Hugo site with zero copy step
  * **[asdf-llm-wiki](https://github.com/geronimo-iia/asdf-llm-wiki)** — Version manager plugin for easy installation
* **[async-btree](https://github.com/geronimo-iia/async-btree)** — An exploratory Python library treating behavior trees as plain functional coroutine compositions rather than heavy class hierarchies.
* **[async-rx](https://github.com/geronimo-iia/async-rx)** — Reactive programming and observable pipelines for async Python.
* **[networkx-query](https://github.com/geronimo-iia/networkx-query)** — A query layer for exploring and filtering NetworkX graphs.
* **[agent-skills](https://github.com/geronimo-iia/agent-skills)** — skills and context for AI-assisted development

### Cloud & Infrastructure

* **[terraform-aws-tf-registry](https://github.com/geronimo-iia/terraform-aws-tf-registry)** — A lightweight, private serverless Terraform registry on AWS paired with its Python client **[terraform-aws-tf-registry-cli](https://github.com/geronimo-iia/terraform-aws-tf-registry-cli)**.
* **[@airdock-io](https://github.com/airdock-io)** — An old collection of 25 minimal Docker base images and local cloud emulators (`alpine-node`, `docker-oracle-jdk`, `docker-fake-sqs`) built during the early days of containers.

## Away From the Keyboard

When I'm not wrestling with the Rust borrow checker or diving underwater, I'm learning the craft of **beekeeping**. Watching a hive operate is a great reminder that nature figured out resilient, decentralized distributed systems long before we did — and when you take good care of them, they reward you with great honey !

*All projects, experiments, and opinions here are strictly my own.*

