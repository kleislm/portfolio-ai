# Innovation & AI Philosophy

## My Thesis

I build AI products in regulated sectors — healthcare, legal, fintech — where the product is simultaneously the management of outcomes *and* the management of risk.

## Core Principles

### 1. Evals Before Hype
Without an evaluation suite (LLM-as-judge, automated test cases, grounding metrics), an "AI feature" is a bet, not a product. Every AI system I build starts with the evaluation framework, not the model.

### 2. Compute is a Commodity, Architecture is the Moat
The industry overpays for compute wrapped in proprietary APIs. I build systems that minimize dependency on expensive third-party services by leveraging local models (Ollama, vLLM), browser-native inference (WASM/WebGPU), and optimized edge functions. The real moat is in the architecture, not the API key.

### 3. Risk is a Feature
In regulated domains, reducing perceived risk through deterministic guardrails and human-in-the-loop workflows converts and retains better than adding raw generative power. My products are designed to be *assistive*, not autonomous — a safer legal posture and an easier sell.

### 4. Human-in-the-Loop is Non-Negotiable
For high-stakes decisions (clinical, legal, financial), the AI assists but a qualified human remains accountable. This isn't a limitation — it's a deliberate architectural choice that enables deployment in sectors where fully autonomous AI would be blocked by regulation.

### 5. Modular Architecture for AI Systems
AI systems are inherently complex. I architect them with strict modularity (one file per function, clear interfaces) so that model upgrades, pipeline changes, or new integrations can be performed in isolation without risking system stability.

## Where I Create Value

The intersection of three capabilities that rarely coexist in a single professional:

- **AI Engineering depth** — I write the code, build the pipelines, and evaluate the models.
- **Regulatory fluency** — I understand the compliance landscape (LGPD, CFM, Anvisa) and design systems that satisfy it by default.
- **Business strategy** — I think in unit economics, CAC, and retention from day one. Technology serves the business case, not the other way around.

## Current Focus Areas

- Multi-agent orchestration for complex workflows (LangGraph)
- Local-first AI infrastructure (zero vendor lock-in)
- AI compliance automation in regulated sectors
- RAG systems with production-grade retrieval quality
- Cost-efficient AI deployment (edge, WASM, local inference)
