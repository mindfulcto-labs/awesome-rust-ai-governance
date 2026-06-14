# Awesome Rust AI Governance [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> Rust crates and projects that hold up under regulatory pressure. Inference at the edge, gateways at the door, audit trails out the back. Each entry tagged with the control or article it helps you satisfy.

Sister list to [awesome-ai-governance](https://github.com/mindfulcto-labs/awesome-ai-governance). That list is framework-and-document heavy. This one is Rust crate and binary heavy. Both live under [mindfulcto-labs](https://github.com/mindfulcto-labs); both are curated by [@venkat-uk](https://github.com/venkat-uk).

The bar for inclusion is straightforward: would I run this in production at a UK or EU firm subject to the EU AI Act, DORA, NIS2, or ISO/IEC 42001? If yes, it is in. Vendor-shaped marketing pages, abandoned forks, and "look how fast Rust is" benchmarks without a governance angle stay out.

Cross-posted with commentary at [themindfulcto.com](https://themindfulcto.com).

---

## Contents

- [Inference Runtimes](#inference-runtimes)
- [Tokenisation](#tokenisation)
- [Vector Search and Embedding Stores](#vector-search-and-embedding-stores)
- [LLM Gateways and Routers](#llm-gateways-and-routers)
- [Guardrails, Redaction, and Runtime Safety](#guardrails-redaction-and-runtime-safety)
- [Observability and Audit](#observability-and-audit)
- [Supply Chain, SBOM, and Attestation](#supply-chain-sbom-and-attestation)
- [Evaluation and Benchmarking](#evaluation-and-benchmarking)
- [Edge and WASM](#edge-and-wasm)
- [Glue: PyO3, maturin, Rust-from-Python](#glue-pyo3-maturin-rust-from-python)

---

## Inference Runtimes

Where Rust unambiguously won the local-and-edge-inference category by mid-2025.

- **[candle](https://github.com/huggingface/candle)** by Hugging Face. 17k+ stars. Pure-Rust ML framework. Picks up where `tch-rs` (PyTorch bindings) left off. Production candidates ship on it. Use this if you want HF's backing and a roadmap.
- **[mistral.rs](https://github.com/EricLBuehler/mistral.rs)** by Eric Buehler. 7k+ stars. Anthropic-API-compatible local inference. Faster than llama.cpp on several benchmarks; cleaner Rust API. Use this when you want OpenAI-shaped clients to talk to a local model without rewriting the client.
- **[ort](https://github.com/pykeio/ort)** by pykeio. 4k+ stars. Rust bindings for ONNX Runtime. The pragmatic path when your model is already in ONNX and you want stable production inference behind a small Rust service. Used by Bloop, Magika, SurrealDB.
- **[tract](https://github.com/sonos/tract)** by Sonos. 2.5k+ stars. Self-contained Rust inference for ONNX, NNEF, and TensorFlow. Production at Sonos. CPU-only, smaller binary, WASM-friendly target. Pair with `ort` (GPU) or use alone (edge).
- **[burn](https://github.com/tracel-ai/burn)** by Tracel AI. 9k+ stars. Pure-Rust ML framework that pushes the envelope on backends (CUDA, Metal, WGPU, NDArray). Earlier-stage than candle for production; ahead on portability.

## Tokenisation

Closed category since 2020. Listed here because skipping it would leave a hole.

- **[tokenizers](https://github.com/huggingface/tokenizers)** by Hugging Face. 10k+ stars. The reference. 10-100x faster than the Python alternatives. The repo is the textbook for "Rust core + PyO3 bindings + Python UX". Every other entry on this list that touches tokenisation depends on it.

## Vector Search and Embedding Stores

The category Rust took outright. By late 2025 the choice was between several mature Rust offerings; nobody started a new vector DB in Python.

- **[Qdrant](https://github.com/qdrant/qdrant)** by Qdrant. 25k+ stars. The category leader. HNSW + filtering done well, gRPC + REST, sharding, multi-tenant. Self-hostable. Use this for the median production case.
- **[LanceDB](https://github.com/lancedb/lancedb)** by LanceDB. 10k+ stars. Embedded-first. Storage is on object stores. Strong choice when you want vector search without operating a database. Good Python and TS bindings.
- **[pgvecto.rs](https://github.com/tensorchord/pgvecto.rs)** and **[pgvectorscale](https://github.com/timescale/pgvectorscale)**. Postgres extensions in Rust. Use these when the rest of your data already lives in Postgres and you want vector search without standing up new infrastructure.
- **[Meilisearch](https://github.com/meilisearch/meilisearch)** by Meili. 55k+ stars. Search engine first, vector-aware second. Pick this when full-text search dominates and vectors are the bolt-on.
- **[Tantivy](https://github.com/quickwit-oss/tantivy)** by Quickwit. 14k+ stars. Lucene-shaped full-text search in Rust. Library, not service. Build on top when you need to embed search.
- **[swiftide](https://github.com/bosun-ai/swiftide)** by Bosun. 500+ stars. Rust framework for indexing and querying. Not a database; the orchestrator that sits in front of one.

## LLM Gateways and Routers

The category is rewriting itself off Python and Go right now. Track the Rust entrants.

- **[vLLM Router](https://github.com/vllm-project/vllm/tree/main/vllm/router)**. vLLM's router rewrite from Python to Rust shipped December 2025 ([release notes](https://blog.vllm.ai/2025/12/13/vllm-router-release.html)). The canary the wider category followed.
- **[TGI Router](https://github.com/huggingface/text-generation-inference)**. Hugging Face TGI's router has been Rust since launch. Battle-tested.
- **[TensorZero](https://github.com/tensorzero/tensorzero)**. 5k+ stars. Rust LLM gateway with eval and observability built in. Strong governance angle; explicit OTel support.
- **[Helicone AI Gateway](https://github.com/Helicone/ai-gateway)**. Rust gateway, acquired by Mintlify in March 2026. Maintenance status is the open question; the architecture is still worth reading.
- **[AISIX](https://github.com/apache/apisix-ai)** by API7.ai. Early. Apache APISIX's Rust AI extension; the lineage matters because APISIX's gateway is operationally mature.

## Guardrails, Redaction, and Runtime Safety

The gap the rest of the portfolio walks into. Listed here so you can see the absence.

- **The gap a single-binary runtime guardrail + audit-emission sidecar would fill.** Rust gateway projects (TensorZero, Helicone, TGI Router) handle routing and observability. A Rust component that does PII redaction, prompt-injection scanning, and EU AI Act Article 12-aligned audit emission in one sidecar binary, sitting either as a Wasm filter or as a process next to the gateway, is the missing piece. The portfolio for that gap is forming; nothing dominant yet.
- **[`redact-core`](https://github.com/sumeetsingh02/redact-core)** and **[`pii-vault`](https://github.com/pii-vault/pii-vault)**. Earlier Rust PII redaction libraries. Useful for reading the design space. Neither dominant.
- **[`presidio-rs`](https://github.com/microsoft/presidio)**. No official Rust port from Microsoft. The Python original (Presidio) remains the reference; community ports exist at varying maturity.
- **[`llm-guard`](https://github.com/protectai/llm-guard)** by ProtectAI. Python, not Rust. Listed because it is the reference for prompt-injection detection patterns that any Rust port has to match.

## Observability and Audit

The audit-emission layer is where Rust's portability earns its keep.

- **[opentelemetry-rust](https://github.com/open-telemetry/opentelemetry-rust)**. The official OTel SDK for Rust. Stable. Every Rust governance project on this list depends on it.
- **[tracing](https://github.com/tokio-rs/tracing)** by the Tokio team. Application-level tracing. Pairs with `tracing-opentelemetry` to bridge into the OTel ecosystem.
- **[OpenObserve](https://github.com/openobserve/openobserve)**. 14k+ stars. Rust observability platform; Loki/Tempo/Mimir alternative in a single binary. Proof that the single-binary Rust + OTel thesis works at scale.
- **[`opentelemetry-otlp`](https://docs.rs/opentelemetry-otlp/)**. The OTLP exporter. The cheapest way to ship audit spans into any OTel collector your firm already runs.

## Supply Chain, SBOM, and Attestation

The category EU AI Act Article 12 and DORA both push on. Tooling here matters more every quarter.

- **[cargo-audit](https://github.com/RustSec/rustsec)** by the Rust Secure Code WG. The reference for dependency-vulnerability scanning. Part of any Rust-AI CI pipeline you can defend.
- **[cargo-deny](https://github.com/EmbarkStudios/cargo-deny)** by Embark Studios. Dependency policy enforcement. Use this to refuse anything not on an allowlist.
- **[cosign](https://github.com/sigstore/cosign)**. Go, not Rust, but listed because every Rust release should sign artefacts with it. The supply-chain attestation story is incomplete without it.
- **[in-toto-rs](https://github.com/in-toto/in-toto-rs)**. Rust implementation of in-toto attestation. SLSA-compatible. Use for build-provenance evidence.
- **[`syft`](https://github.com/anchore/syft)** + **[`grype`](https://github.com/anchore/grype)**. Go, not Rust. Listed because SBOM generation is part of the audit trail; every Rust AI release needs an SBOM and these two are still the easiest path.

## Evaluation and Benchmarking

Mostly Python-dominant; the Rust angle is systems benchmarks, not quality evals.

- **[criterion.rs](https://github.com/bheisler/criterion.rs)** by Brook Heisler. The canonical Rust microbench framework. Use for harness overhead measurements. Listed because every Rust governance project needs a defendable latency story.
- **The Rust end-to-end RAG benchmark gap.** Python has `ragas` and `DeepEval`; the Rust side has microbench frameworks like `criterion.rs` but no equivalent end-to-end suite that measures retrieval quality alongside latency, memory, and throughput. The benchmark needs to exist; nothing dominant yet.

## Edge and WASM

Where Rust's portability story stops being a slogan.

- **[proxy-wasm-rust-sdk](https://github.com/proxy-wasm/proxy-wasm-rust-sdk)**. The SDK for writing Envoy/Istio Wasm filters. The deployment path for any Rust governance code that needs to live at the edge.
- **[`wasi-nn`](https://github.com/WebAssembly/wasi-nn)**. WASM API for neural network inference. Earlier; the long bet for edge AI.
- **[wasmtime](https://github.com/bytecodealliance/wasmtime)**. The Rust WASM runtime. Production-grade. Bytecode Alliance.
- **[fastly/compute-rust](https://developer.fastly.com/learning/compute/rust/)** docs. Fastly's edge compute platform supports Rust as a first-class language. The pragmatic edge target if you don't want to operate Envoy.

## Glue: PyO3, maturin, Rust-from-Python

The pattern. Read these once and the rest of the list makes sense.

- **[PyO3](https://github.com/PyO3/pyo3)**. Rust bindings for Python. Downloads up 300% 2023-2025. Every successful "Rust core + Python UX" project on this list passes through it.
- **[maturin](https://github.com/PyO3/maturin)**. The build tool for PyO3 projects. Boring, essential.
- **[mlua](https://github.com/mlua-rs/mlua)** if you ship Kong plugins. Rust-Lua bridge; an alternative deployment lane for some governance work.
- **[ruff](https://github.com/astral-sh/ruff)** by Astral. 35k+ stars. Not AI, but the canonical proof that "rewrite the Python tool's hot path in Rust" is the right pattern for the decade. Read the architecture; it informs every choice on this list.

---

## How this list is maintained

One curator (Venkat). Weekly star-count refresh via a small CI job. Quarterly review for entry relevance; entries that lose relevance get moved to `archive.md` with a one-line eulogy. Hard ceiling at 80 entries; adding a new one over the ceiling requires removing one.

The bar for adding an entry:

- The project is on GitHub or an equivalent public source.
- Last commit within twelve months (the "abandoned" filter).
- A defensible governance angle: helps with audit, attestation, PII, prompt-injection, OTel emission, supply chain, or one of the categories above.
- One-sentence annotation explaining *why this slot*, not just *what it does*.

## Anti-targets

The following do not get added, even if asked:

- Rust ports of LangChain or its peers. The category is intentionally Python-dominant; rewriting it in Rust has been tried four times and stayed under 200 stars each. The agent-authoring layer is not where Rust earns its keep.
- Yet another Rust LiteLLM port. Crowded category, no governance angle.
- "Rust is fast" benchmarks without a governance angle.
- Vendor blog posts. The list is crates and binaries.
- Anything where the README leads with the founder's photograph.

## Contributing

PRs welcome. The standard for inclusion is the bar above. One-sentence annotation per entry; if the annotation is hard to write, the entry probably does not belong. Open an issue first if in doubt.

## License

[![CC BY-SA 4.0](https://licensebuttons.net/l/by-sa/4.0/88x31.png)](https://creativecommons.org/licenses/by-sa/4.0/)

This work is licensed under a [Creative Commons Attribution-ShareAlike 4.0 International License](https://creativecommons.org/licenses/by-sa/4.0/).
