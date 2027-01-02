I build and test AI agents for a living. In my own labs I benchmark vLLM on NVIDIA T4 and L4 GPUs and optimize CPU inference.

[X (@manitchahar)](https://x.com/manitchahar) · [Site](https://manitchahar.github.io/) · [LinkedIn](https://www.linkedin.com/in/manit-kumar-ai/) · [Email](mailto:chaharmanit@gmail.com)

[![MiniCPM Active Community Contributor 2026](minicpm-badge.svg)](minicpm-certificate.png)

### Merged

- **[FlashInfer](https://github.com/flashinfer-ai/flashinfer/pull/11236)**: deprecated the v1 autotune cache file and retired v2 legacy aliases on multi-GPU group rejection so rejected tactics do not reload after a restart.
- **[llama.cpp](https://github.com/ggml-org/llama.cpp/pull/35261)**: `llama-gguf-hash` crashed when a model file was missing or malformed. It now prints an error and exits with a failure code.
- **[Google ADK](https://github.com/google/adk-python/commit/c4b62febbf6b11fb3b460a463e59761e950f983d)**: the logging plugin cut long prompts and tool results short. Both limits are now configurable, released in v2.17.0.
- **[GLM-OCR](https://github.com/zai-org/GLM-OCR/pull/104)**: layout mode crashed when its label mapping was missing. It now starts without that mapping. I added regression tests.

### Measured

Labs 01–08 report one run per setting; Lab 09 reports the median of three runs. Notebooks, raw output and limits are in [inference-engineering](https://github.com/Manitchahar/inference-engineering).

- **KV-cache preemptions.** With a 1.5 GiB KV cache cap on an L4 (Qwen2.5-7B), BF16 hit 15 preemptions and stalled 14 of 48 requests to 52–78 s (77.3 s P99 E2EL) while P99 ITL stayed flat at 42.8 ms. FP8 KV cache dropped preemptions to 0 and P99 E2EL to 46.7 s. [Lab 05](https://github.com/Manitchahar/inference-engineering/tree/main/05-kv-preemption-fp8)
- **Prompt order.** Moving the timestamp and ticket ID below 50 shared rules raised vLLM's prefix cache hit rate from 0 to 96.3%. With concurrency capped at 8, throughput went from 1.18 to 3.02 requests per second (Qwen2.5-7B in FP8, L4). [Lab 07](https://github.com/Manitchahar/inference-engineering/tree/main/07-prompt-order)
- **Load.** The same model and GPU wrote 29 tokens per second for one request at a time, and 668 with about 38 in flight. Mean inter-token latency grew from 34 to 56 ms. [Lab 08](https://github.com/Manitchahar/inference-engineering/tree/main/08-l4-load-sweep)
- **CPU speech speed.** 73 short LibriSpeech clips on a 2019 Ryzen 5 3550H laptop went from 9× to 55× real time by running one thread per file and skipping redundant pause checks (161 → 73 encoder runs; word errors 7.9% → 7.7%). [Lab 09](https://github.com/Manitchahar/inference-engineering/tree/main/09-tinyasr-cpu)

### Built

- **[AutoEval](https://github.com/Manitchahar/autoeval)** turns agent traces into regression tests, so a change that fixes two cases and breaks one gets blocked.
- **[Relay](https://github.com/Manitchahar/relay)** is one terminal chat shared by Codex, Claude and Copilot.

[X (@manitchahar)](https://x.com/manitchahar) · [Site](https://manitchahar.github.io/) · [Résumé](https://manitchahar.github.io/resume/) · [LinkedIn](https://www.linkedin.com/in/manit-kumar-ai/) · [Email](mailto:chaharmanit@gmail.com)