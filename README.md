# Supul Pushpakumara

**ML systems research and AI platforms.** Senior Data Scientist at IFS R&D International, Colombo. First Class BScEng (Hons) in Computer Science and Engineering, University of Moratuwa.

I study how LLM inference should be routed, scheduled and served when GPU capacity is limited, and I build the systems that answer it in production: AI gateways, self-hosted GPU serving, sovereign deployment and LLM observability.

[Website](https://supulkalhara.github.io) · [Research](https://supulkalhara.github.io/#research) · [LinkedIn](https://www.linkedin.com/in/supul-pushpakumara) · [Medium](https://medium.com/@supul9229kalhara) · [Email](mailto:supul9229kalhara@gmail.com)

## Research interests

- **LLM inference routing and scheduling.** How should requests be routed across commercial APIs and self-hosted GPUs when capacity is fixed and demand is not?
- **Efficient and sovereign AI.** Running open-weight models in-tenant, on limited local GPUs, for data that cannot leave its jurisdiction.
- **Security and observability of agent systems.** Which attacks matter when agents call tools and other agents, and what has to be on the trace to explain a decision.
- **Document AI for low-resource languages.** Sinhala OCR and form understanding with multilingual language models.

## Publication

**SinFUND and SinOCR: Benchmarks for Sinhala Handwritten OCR and Template-Free Form Understanding**<br>
K. Gunathilaka, D. Hewagama, **S. Pushpakumara**, T. D. Ambegoda. Preprint, under review, 2025.<br>
[Research Square](https://www.researchsquare.com/article/rs-6976719/v1) · DOI [10.21203/rs.3.rs-6976719/v1](https://doi.org/10.21203/rs.3.rs-6976719/v1)

Two benchmarks: 100 annotated Sinhala forms (SinFUND), and 100,000 printed-text images in 200 fonts plus 1,135 handwritten images (SinOCR). A TrOCR-style model reached a handwritten character error rate of 0.53, against 0.75 for Google Cloud Vision.

## Studies and open-source work

Each entry starts as a question and ends as something measured or built.

| Question | What I built or measured | Status |
|---|---|---|
| Which attacks matter when agents call tools and other agents? | [**AgentOps**](https://github.com/supulkalhara/agent-ops), a governance gateway: policy gate, LLM Guard verification, a LangGraph review council, human approval and a Qdrant audit trail, with 124 tests in CI. [Threat-model essay](https://medium.com/@supul9229kalhara/i-built-an-agent-security-gateway-here-are-the-three-threat-models-its-actually-for-39fb6d6c52a6) | Open source |
| Can a cloud LLM read bank statements without seeing personal data? | [**LidLens.ai**](https://github.com/supulkalhara/lidlens.ai), a Prefect pipeline that anonymises every prompt and response with LLM Guard before Groq, with a local Ollama fallback. [Write-up](https://medium.com/@supul9229kalhara/i-built-a-privacy-first-ai-finance-dashboard-that-reads-my-bank-statements-so-i-dont-have-to-2441eb987833) | Open source |
| When should repeated LLM workloads move from APIs to self-hosted GPUs? | A throughput-aware routing signal, benchmarked against embedding-based semantic routing and latency-aware routing | Prototype at IFS |
| Which AI gateway holds up in production? | Four gateways benchmarked on performance, cost, observability and operability. LiteLLM now routes 8+ providers. Upstream patch: [ECS logging for LiteLLM](https://github.com/BerriAI/litellm/pull/29689) | In production |
| How do newer serving engines compare on fixed GPUs? | A vLLM pilot (continuous batching, PagedAttention) against the current serving setup | In progress |
| How cheap can always-on speech capture be on a laptop? | Profiling a Go and whisper.cpp pipeline cut steady-state CPU from 24.8% to 2.5% | Personal |

## Currently exploring

vLLM and semantic routing · OpenTelemetry GenAI semantic conventions · MCP and agent-to-agent security · open-weight models (Qwen3, gpt-oss) on local GPUs

## Earlier work

[C++ order-matching engine](https://github.com/supulkalhara/exchange-system-matching-engine-cpp) · [Pintos OS labs](https://github.com/supulkalhara/Pintos) · [pthreads linked list](https://github.com/supulkalhara/pthread_linked_list) · [Customer churn prediction](https://github.com/supulkalhara/Churn-Predictor)
