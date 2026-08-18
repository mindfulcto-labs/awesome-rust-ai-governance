# Awesome Rust AI Governance [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> Rust crates and projects that hold up under regulatory pressure. Inference at the edge, gateways at the door, audit trails out the back.

Sister list to [awesome-ai-governance](https://github.com/mindfulcto-labs/awesome-ai-governance). That list is framework-and-document heavy. This one is Rust crate and binary heavy. Both live under [mindfulcto-labs](https://github.com/mindfulcto-labs); both are curated by [@venkat-uk](https://github.com/venkat-uk).

The bar for inclusion is straightforward: would I run this in production at a UK or EU firm subject to the EU AI Act, DORA, NIS2, or ISO/IEC 42001? If yes, it is in. Vendor-shaped marketing pages, abandoned forks, and "look how fast Rust is" benchmarks without a governance angle stay out.

Cross-posted with commentary at [themindfulcto.com](https://themindfulcto.com).

## Contents

- [Inference Runtimes](#inference-runtimes)
- [Tokenisation](#tokenisation)
- [Vector Search and Embedding Stores](#vector-search-and-embedding-stores)
- [LLM Gateways and Routers](#llm-gateways-and-routers)
- [Guardrails, Redaction, and Runtime Safety](#guardrails-redaction-and-runtime-safety)
- [Observability and Audit](#observability-and-audit)
- [Supply Chain, SBOM, and Attestation](#supply-chain-sbom-and-attestation)
- [Evaluation and Benchmarking](#evaluation-and-benchmarking)
- [Edge and WebAssembly](#edge-and-webassembly)
- [Glue Between Rust and Python](#glue-between-rust-and-python)
- [Maintenance](#maintenance)

## Inference Runtimes

Where Rust unambiguously won the local-and-edge-inference category by mid-2025.

- [candle](https://github.com/huggingface/candle) - Pure-Rust ML framework from Hugging Face. Picks up where the tch-rs PyTorch bindings left off. Use this if you want HF's backing and a roadmap.
- [mistral.rs](https://github.com/EricLBuehler/mistral.rs) - Local inference with an OpenAI-compatible server and a clean Rust API. Faster than llama.cpp on several benchmarks. Use this when you want OpenAI-shaped clients to talk to a local model without rewriting the client.
- [ort](https://github.com/pykeio/ort) - Rust bindings for ONNX Runtime. The pragmatic path when your model is already in ONNX and you want stable production inference behind a small Rust service. Used by Bloop, Magika, and SurrealDB.
- [tract](https://github.com/sonos/tract) - Self-contained Rust inference for ONNX, NNEF, and TensorFlow, in production at Sonos. CPU-only, smaller binary, WebAssembly-friendly. Pair with ort for GPU work or use alone at the edge.
- [burn](https://github.com/tracel-ai/burn) - Pure-Rust ML framework that pushes the envelope on backends (CUDA, Metal, WGPU, NDArray). Earlier-stage than candle for production, ahead on portability.

## Tokenisation

Closed category since 2020. Listed here because skipping it would leave a hole.

- [tokenizers](https://github.com/huggingface/tokenizers) - The reference, from Hugging Face. Far faster than the Python alternatives, and the textbook for the Rust-core-plus-PyO3-bindings pattern. Every other entry on this list that touches tokenisation depends on it.

## Vector Search and Embedding Stores

The category Rust took outright. By late 2025 the choice was between several mature Rust offerings; nobody started a new vector DB in Python.

- [Qdrant](https://github.com/qdrant/qdrant) - The category leader. HNSW with filtering done well, gRPC and REST, sharding, multi-tenant, self-hostable. Use this for the median production case.
- [LanceDB](https://github.com/lancedb/lancedb) - Embedded-first, with storage on object stores. Strong choice when you want vector search without operating a database. Good Python and TypeScript bindings.
- [pgvectorscale](https://github.com/timescale/pgvectorscale) - PostgreSQL vector extension in Rust from Timescale. Use it when the rest of your data already lives in PostgreSQL and you want vector search without standing up new infrastructure.
- [VectorChord](https://github.com/supervc-stack/VectorChord) - The actively maintained successor to pgvecto.rs. The other Rust path to vector search inside PostgreSQL.
- [Meilisearch](https://github.com/meilisearch/meilisearch) - Search engine first, vector-aware second. Pick this when full-text search dominates and vectors are the bolt-on.
- [Tantivy](https://github.com/quickwit-oss/tantivy) - Lucene-shaped full-text search in Rust from Quickwit. Library, not service. Build on top when you need to embed search.
- [swiftide](https://github.com/bosun-ai/swiftide) - Rust framework for indexing and querying. Not a database, the orchestrator that sits in front of one.

## LLM Gateways and Routers

The category is rewriting itself off Python and Go right now. Track the Rust entrants.

- [vLLM Router](https://github.com/vllm-project/router) - vLLM's high-performance router, rewritten from Python to Rust in December 2025 ([release notes](https://blog.vllm.ai/2025/12/13/vllm-router-release.html)). The canary the wider category followed.
- [Text Generation Inference](https://github.com/huggingface/text-generation-inference) - Hugging Face TGI, whose router has been Rust since launch. Battle-tested.
- [TensorZero](https://github.com/tensorzero/tensorzero) - Rust LLM gateway with evals and observability built in. Strong governance angle, explicit OTel support.
- [Helicone AI Gateway](https://github.com/Helicone/ai-gateway) - Rust gateway with routing, caching, and rate limiting. Commit cadence has slowed since late 2025; the architecture is still worth reading.

## Guardrails, Redaction, and Runtime Safety

The gap the rest of the portfolio walks into. Rust gateway projects handle routing and observability, but a Rust component that does PII redaction, prompt-injection scanning, and EU AI Act Article 12-aligned audit emission in one sidecar binary, sitting either as a WebAssembly filter or as a process next to the gateway, is the missing piece. The portfolio for that gap is forming; nothing dominant yet. The two reference designs below are Python, listed so you can see what any Rust entrant has to match.

- [Presidio](https://github.com/microsoft/presidio) - Microsoft's PII detection and anonymisation toolkit. No official Rust port exists; community ports vary in maturity. The reference design.
- [llm-guard](https://github.com/protectai/llm-guard) - ProtectAI's prompt-injection and content-safety scanner. The reference for the detection patterns a Rust port has to match.

## Observability and Audit

The audit-emission layer is where Rust's portability earns its keep.

- [opentelemetry-rust](https://github.com/open-telemetry/opentelemetry-rust) - The official OTel SDK for Rust. Stable. Every Rust governance project on this list depends on it.
- [tracing](https://github.com/tokio-rs/tracing) - Application-level tracing from the Tokio team. Pairs with tracing-opentelemetry to bridge into the OTel ecosystem.
- [OpenObserve](https://github.com/openobserve/openobserve) - Rust observability platform, a Loki, Tempo, and Mimir alternative in a single binary. Proof that the single-binary Rust-plus-OTel thesis works at scale.
- [opentelemetry-otlp](https://docs.rs/opentelemetry-otlp/) - The OTLP exporter. The cheapest way to ship audit spans into any OTel collector your firm already runs.

## Supply Chain, SBOM, and Attestation

The category EU AI Act Article 12 and DORA both push on. Tooling here matters more every quarter.

- [cargo-audit](https://github.com/RustSec/rustsec) - Dependency-vulnerability scanning from the Rust Secure Code Working Group. Part of any Rust AI CI pipeline you can defend.
- [cargo-deny](https://github.com/EmbarkStudios/cargo-deny) - Dependency policy enforcement from Embark Studios. Use this to refuse anything not on an allowlist.
- [cosign](https://github.com/sigstore/cosign) - Go, not Rust, but every Rust release should sign artefacts with it. The supply-chain attestation story is incomplete without it.
- [in-toto-rs](https://github.com/in-toto/in-toto-rs) - Rust implementation of in-toto attestation. SLSA-compatible. Use for build-provenance evidence.
- [syft](https://github.com/anchore/syft) - Go, not Rust. SBOM generation is part of the audit trail and this is still the easiest path. Pair with [grype](https://github.com/anchore/grype) for scanning the SBOM it produces.

## Evaluation and Benchmarking

Mostly Python-dominant; the Rust angle is systems benchmarks, not quality evals. Python has ragas and DeepEval for end-to-end RAG evaluation; the Rust side has no equivalent suite that measures retrieval quality alongside latency, memory, and throughput. The benchmark needs to exist; nothing dominant yet.

- [criterion.rs](https://github.com/bheisler/criterion.rs) - The canonical Rust microbench framework. Use it for harness overhead measurements; every Rust governance project needs a defendable latency story.

## Edge and WebAssembly

Where Rust's portability story stops being a slogan.

- [proxy-wasm-rust-sdk](https://github.com/proxy-wasm/proxy-wasm-rust-sdk) - The SDK for writing Envoy and Istio WebAssembly filters. The deployment path for Rust governance code that needs to live at the edge.
- [wasi-nn](https://github.com/WebAssembly/wasi-nn) - WebAssembly API for neural network inference. Earlier-stage, the long bet for edge AI.
- [wasmtime](https://github.com/bytecodealliance/wasmtime) - The Bytecode Alliance's Rust WebAssembly runtime. Production-grade.
- [Fastly Compute Rust documentation](https://developer.fastly.com/learning/compute/rust/) - Fastly's edge platform supports Rust as a first-class language. The pragmatic edge target if you do not want to operate Envoy.

## Glue Between Rust and Python

The pattern. Read these once and the rest of the list makes sense.

- [PyO3](https://github.com/PyO3/pyo3) - Rust bindings for Python. Every successful Rust-core, Python-UX project on this list passes through it.
- [maturin](https://github.com/PyO3/maturin) - The build tool for PyO3 projects. Boring, essential.
- [mlua](https://github.com/mlua-rs/mlua) - Rust-Lua bridge, an alternative deployment lane if you ship Kong plugins.
- [ruff](https://github.com/astral-sh/ruff) - Astral's Python linter. Not AI, but the canonical proof that rewriting a Python tool's hot path in Rust is the right pattern for the decade. Read the architecture; it informs every choice on this list.

## Maintenance

One curator (Venkat). Entries are reviewed against the freshness bar below; entries that lose relevance get removed. Hard ceiling at 80 entries; adding a new one over the ceiling requires removing one.

The bar for adding an entry: the project is on GitHub or an equivalent public source, the last commit is within twelve months, there is a defensible governance angle (audit, attestation, PII, prompt-injection, OTel emission, supply chain, or one of the categories above), and the annotation explains why this slot, not just what it does.

Anti-targets, which do not get added even if asked: Rust ports of LangChain or its peers (tried four times, stayed under 200 stars each; the agent-authoring layer is not where Rust earns its keep), yet another Rust LiteLLM port, "Rust is fast" benchmarks without a governance angle, vendor blog posts, and anything where the README leads with the founder's photograph.

## Contributing

Contributions are welcome. Read the [contribution guidelines](contributing.md) first. One-sentence annotation per entry; if the annotation is hard to write, the entry probably does not belong.
