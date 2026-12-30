I’m an applied AI engineer at Capgemini, where I test enterprise agents before release. In my own labs I benchmark vLLM on NVIDIA T4 and L4 GPUs.

[![MiniCPM Active Community Contributor 2026](minicpm-badge.svg)](minicpm-certificate.png)

### Merged

- **[llama.cpp](https://github.com/ggml-org/llama.cpp/pull/35261)**: `llama-gguf-hash` crashed when a model file was missing or malformed. It now prints an error and exits with a failure code.
- **[Google ADK](https://github.com/google/adk-python/commit/c4b62febbf6b11fb3b460a463e59761e950f983d)**: the logging plugin cut long prompts and tool results short. Both limits are now configurable, released in v2.17.0.
- **[GLM-OCR](https://github.com/zai-org/GLM-OCR/pull/104)**: layout mode crashed when its label mapping was missing. It now starts without that mapping. I added regression tests.

### Measured

One run per setting. Notebooks, raw output and limits are in [inference-engineering](https://github.com/Manitchahar/inference-engineering).

- **Prompt order.** Moving the timestamp and ticket ID below 50 shared rules raised vLLM's prefix cache hit rate from 0 to 96.3%. With concurrency capped at 8, throughput went from 1.18 to 3.02 requests per second (Qwen2.5-7B in FP8, L4). [Lab 07](https://github.com/Manitchahar/inference-engineering/tree/main/07-prompt-order)
- **Load.** The same model and GPU wrote 29 tokens per second for one request at a time, and 668 with about 38 in flight. Mean inter-token latency grew from 34 to 56 ms. [Lab 08](https://github.com/Manitchahar/inference-engineering/tree/main/08-l4-load-sweep)
- **KV cache.** For Qwen3-4B-AWQ on 60% of a T4, I predicted 45,000 tokens of cache and got 34,656. I had left out CUDA graphs and what the process itself needs. [Lab 06](https://github.com/Manitchahar/inference-engineering/tree/main/06-kv-cache-behavior)

### Built

- **[AutoEval](https://github.com/Manitchahar/autoeval)** turns agent traces into regression tests, so a change that fixes two cases and breaks one gets blocked.
- **[Relay](https://github.com/Manitchahar/relay)** is one terminal chat shared by Codex, Claude and Copilot.

[Site](https://manitchahar.github.io/) · [Résumé](https://manitchahar.github.io/resume/) · [LinkedIn](https://www.linkedin.com/in/manit-kumar-ai/) · [Email](mailto:chaharmanit@gmail.com)
