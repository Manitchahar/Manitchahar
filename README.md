# Manit Kumar

**LLM engineer** working on inference performance, agent safety, and agentic tooling.

I benchmark LLM serving on real (free-tier) GPUs and report measured numbers, fine-tune small guard models for agent safety, and build agents and operators that run in production-like setups. I also work on ServiceNow/ITSM automation and incident intelligence.

## Featured

| Project | What it shows |
| --- | --- |
| [inference-engineering](https://github.com/Manitchahar/inference-engineering) | vLLM labs on a free T4 with measured results: **7.5× prefill speedup** from prefix caching, **31× shorter ITL freeze** with chunked prefill, throughput knee/cliff analysis, AWQ vs fp16, KV-cache capacity and preemption. |
| [RocketGuard-1B](https://github.com/Manitchahar/RocketGuard-1b) | MiniCPM5-1B fine-tuned (Unsloth, ~48.7k examples) to make guardrail decisions for agents: allow / block / rewrite / ask. Weights on [Hugging Face](https://huggingface.co/Manitchahar/RocketGuard-1b). |
| [gemini-claw](https://github.com/Manitchahar/gemini-claw) | Telegram-native Gemini CLI operator: private allowlisted chats, background task workers, session continuity, stream-JSON parsing, and safety controls. Tested with Vitest + CI. |
| [ADK-Agents](https://github.com/Manitchahar/ADK-Agents) | Google ADK multi-agent prototype with background workers, MCP tools, memory hooks, and eval scaffolding. |
| [GLM-OCR contribution](https://github.com/zai-org/GLM-OCR/pull/104) | Merged fix to a 6k+ star OCR project: layout config `id2label` support, safer missing-mapping behavior, and unit tests. |
| [bloom](https://github.com/Manitchahar/bloom) | AI content-marketing SaaS: multi-format text generation, image generation, and content improvement. Built in 48 hours. [Live demo](https://bloom-three-teal.vercel.app). |
| [poco-5g-toggle](https://github.com/Manitchahar/poco-5g-toggle) | Android Quick Settings tile + widget (Kotlin, Shizuku) that toggles 5G for the active SIM on Poco/HyperOS. |

**Archive:** [llm-experiments](https://github.com/Manitchahar/llm-experiments) collects my early RAG, agent, and chatbot prototypes (11 projects, history preserved). [portfolio](https://github.com/Manitchahar/portfolio) has three iterations of my portfolio site.

## Stack

- **Inference & models:** vLLM, AWQ quantization, prefix caching, chunked prefill, Unsloth fine-tuning, Hugging Face
- **Agents & LLM apps:** Google ADK, MCP, LangChain/LangGraph, CrewAI, RAG, embeddings, ChromaDB, FAISS, pgvector
- **Languages:** Python, TypeScript, Kotlin, SQL
- **Backend & infra:** FastAPI, Node.js, Docker, PostgreSQL, Vitest, GitHub Actions
- **Cloud & platforms:** Azure OpenAI / AI Foundry, Google Vertex AI, AWS, ServiceNow

## Now

- Adding more labs to inference-engineering
- Publishing held-out eval results for RocketGuard-1B
- Small, useful fixes to open-source AI tooling

## Contact

[LinkedIn](https://www.linkedin.com/in/manit-kumar-ai/) · [Email](mailto:chaharmanit@gmail.com) · [Hugging Face](https://huggingface.co/Manitchahar)
