---
layout: base.njk
title: Recommended Open Models
description: Simple recommendations for open models and how to run them yourself.
---

# Recommended Open Models

Running open models on your own hardware keeps your data private and protects you if a provider raises prices or shuts down.

In late 2026 this needs a recent MacBook or a GPU server. It should get easier in 2027-28 with new hardware. Until then, use open models through a hosted service, and move to your own hardware when you can.

---

## What We Use (December 2026)

| Task | Model |
| --- | --- |
| Coding | DeepSeek V4.1 Flash 1017 |
| Code review and technical docs | Z.ai GLM 5.3 Flash |

**Qwen** is also a good choice: [Qwen3.8-27B][qwen38-27b] on 24 GB, or [Qwen3.5-9B][qwen35-9b] on a laptop with 8-16 GB.

---

## Using Open Models Today: OpenRouter

[OpenRouter][openrouter] gives you one API key for many open models and providers.

- **Easy to switch.** If a model gets worse, prices rise, or a provider shuts down, then underlying settings can be updated.
- **Works with most tools**, including open-source coding agents like [OpenCode][opencode].
- **Note: it's not fully private.** Prompts go to OpenRouter and the model provider. Turn off providers that store or train on prompts in your privacy settings, and never send personal or sensitive data.

---

## Running Models Yourself

Use this when your data must stay on your machine.

- **Desktop:** [LM Studio][lm-studio] is a free app (but *not* open source). Download a model and start chatting, no coding needed.
- **Servers:** [llama.cpp][llama-cpp] (open source) serves a model over the same API as OpenRouter, so tools work with both.

| Memory | Model | Notes |
| --- | --- | --- |
| 8 GB | [OLMo 3 7B][olmo3] | Fully open. Everyday use |
| 8-16 GB | [Qwen3.5-9B][qwen35-9b] | Open-weight. Coding on a laptop |
| 24 GB | [OLMo 3.1 32B][olmo31-32b] | Fully open. Most capable **fully** open model |
| 24 GB | [Qwen3.8-27B][qwen38-27b] | Open-weight. Coding |

On a new Mac, the total memory on the machine is the important number.
But on most other computers (as of 2026), it is the memory on the *graphics card* that is important.

For more info on using these tools safely, see [SAFE AI][safe-ai-tools].

### Phones

[PocketPal AI][pocketpal] (open source) runs models offline on Android and iOS. [SmolLM3-3B][smollm3] (fully open) works well with 4 GB of memory.

---

## Open-Weight or Fully Open?

Most "open" models are **open-weight**: you can run them, but their training data is private, so you cannot check where it came from. Calling these open source is called [open-washing][open-washing].

**Fully open** models also publish their training data and code. [OLMo][olmo3-blog] from Ai2 is the best example.

---

_We will update these picks as we test more models and tools._

[openrouter]: https://openrouter.ai
[opencode]: https://github.com/sst/opencode
[lm-studio]: https://lmstudio.ai
[llama-cpp]: https://github.com/ggml-org/llama.cpp
[olmo3]: https://huggingface.co/collections/allenai/olmo-3
[olmo31-32b]: https://huggingface.co/allenai/Olmo-3.1-32B-Instruct
[olmo3-blog]: https://allenai.org/blog/olmo3
[qwen35-9b]: https://huggingface.co/Qwen/Qwen3.5-9B
[qwen38-27b]: https://huggingface.co/Qwen/Qwen3.8-27B
[safe-ai-tools]: https://doi.org/10.5281/zenodo.22079930
[pocketpal]: https://pocketpal.dev/
[smollm3]: https://huggingface.co/HuggingFaceTB/SmolLM3-3B
[open-washing]: https://doi.org/10.1145/3630106.3659005
