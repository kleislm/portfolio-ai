# NoKey — Open Source AI Infrastructure

**Role:** AI Engineer & Creator
**Stack:** Python, TypeScript, WASM, WebGPU, RAG, Local LLMs, Playwright

## Overview
Half of what companies pay for in AI APIs is just *compute* — and compute now runs efficiently in the browser (WASM/WebGPU) or in free self-hosted edge functions. NoKey is an open-source toolkit of drop-in replacements for expensive, non-trivial paid APIs and MCP servers.

## Technical Architecture & Modules

This project demonstrates deep AI engineering capabilities across 6 distinct modules, each rigorously tested with automated suites:

1. **`@nokey/rag` (S1)**
   - **What it is:** Production-ready local semantic search and RAG pipeline.
   - **Tech:** Multilingual embeddings via transformers.js, cosine vector store persisted as JSON.
   - **Innovation:** Implements hybrid search (BM25 + dense vectors via Reciprocal Rank Fusion) and Maximal Marginal Relevance (MMR) for diversity. Zero API keys required. Beats naive OpenAI Embeddings + Pinecone setups on quality.

2. **`@nokey/llm-local` (S6)**
   - **What it is:** OpenAI-compatible client for local runtimes.
   - **Tech:** Integrates with Ollama, LM Studio, vLLM, and features live WebLLM browser chat execution.

3. **`@nokey/transcribe` (S5)**
   - **What it is:** Self-hosted Whisper API for Speech-to-Text.
   - **Tech:** Uses faster-whisper locally, outputs SRT/VTT/Markdown, and implements a complex **diarization overlay** ("who spoke when").

4. **`@nokey/docai` (S3)**
   - **What it is:** Self-hosted alternative to LlamaParse/Textract.
   - **Tech:** Python-based pipeline for PDF → Markdown conversion, including table parsing, structured field extraction, and optional OCR.

5. **`@nokey/browser-agent` (S4)**
   - **What it is:** Self-hosted Browserbase alternative.
   - **Tech:** Local Playwright automation with a flow DSL (goto/click/type/extract/screenshot) and an optional LLM agent integration.

6. **`@nokey/web-markdown` (S2)**
   - **What it is:** Self-hosted Firecrawl alternative.
   - **Tech:** Python edge function for multi-format scraping, crawling, mapping, batch processing, and CSS selector extraction with optional JS rendering.

## Engineering Philosophy
Every module follows a strict engineering gate: build → validate → test → polish → fix → re-validate → publish. For instance, during the RAG module development, an automated test caught a quality gap with Portuguese queries using an English model, prompting an architectural shift to `multilingual-e5`.

This project proves my ability to ship **real, tested AI infrastructure**, make honest engineering trade-offs, and solve the vendor lock-in and cost scaling problems that enterprise AI faces today faces.
