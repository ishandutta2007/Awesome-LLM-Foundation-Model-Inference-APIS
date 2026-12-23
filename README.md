![Awesome LLM & Foundation Model Inference APIs Banner](assets/banner.svg)

<p align="left">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-LLM-Foundation-Model-Inference-APIS/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-LLM-Foundation-Model-Inference-APIS?style=social" alt="GitHub_Stars" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🚀 Awesome-LLM-Foundation-Model-Inference-APIS

## 🧠 Top LLM & Foundation Model Inference APIs Ecosystem



**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on OpenAI-Compatible Inference Servers, High-Throughput GPU Engines, Local LLM Runtimes & Self-Hosted Foundation Model Endpoints*  

**Last updated: December 2026**



This repository tracks notable **SaaS platforms** and **open-source projects** for **LLM & Foundation Model Inference APIs**. These platforms and engines expose standardized REST, gRPC, and OpenAI-compatible (`/v1/chat/completions`, `/v1/embeddings`, `/v1/responses`) endpoints for running large language, vision-language, audio, and diffusion models with continuous batching, speculative decoding, quantization, and tool calling.



**Examples** include Databricks Foundation Model APIs, OpenAI API, Anthropic API, Together AI, Fireworks AI, Groq, Replicate, Anyscale Endpoints, AWS Bedrock, and Google Vertex AI (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosted OpenAI-compatible inference servers (vLLM, SGLang, llama.cpp, Ollama, LocalAI, LMDeploy, Aphrodite Engine), enterprise multi-GPU inference planes (NVIDIA Triton Inference Server, TensorRT-LLM, Hugging Face TGI, KServe, Ray Serve), and CPU/Apple Silicon/AMD runtimes (MLX LM, KoboldCpp, TabbyAPI) — ideal for AI engineers, MLOps architects, and developers building private foundation model endpoints.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## 📋 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [⭐ Star History](#-star-history)
- [💖 Support](#-support)
- [🤝 How to Contribute](#-how-to-contribute)
- [⚠️ Disclaimer](#️-disclaimer)

## 📊 Sector Overview & Market Dynamics

The global LLM and Foundation Model Inference APIs market is estimated at **$40B–$60B+ in annualized run-rate** (spanning hyperscaler AI endpoints, frontier model APIs, and specialized serverless inference clouds) and is projected to exceed **$150B+ by 2030**. The sector is **concentrated at the frontier and hyperscaler layer** (dominated by OpenAI, Anthropic, Google Cloud, and AWS), while remaining **moderately fragmented at the open-weight and specialized inference layer** where players like Fireworks AI, Together AI, Groq, and self-hosted engines compete on latency, cost-per-token, and custom hardware.

## ☁️ SaaS/Hosted Platforms

| Platform | Description | Pricing (Starting Tier) | Free Tier / Trial Limit | Company Size (Valuation / Revenue) |
| :--- | :--- | :--- | :--- | :--- |
| **[Google Cloud Vertex AI](https://google.com)** | Enterprise AI platform exposing Gemini and 200+ Model Garden open foundation models via unified REST/gRPC APIs backed by TPU v5p/Trillium and NVIDIA GPU infrastructure. | Starts at **$0.10 / 1M input tokens** & **$0.40 / 1M output tokens** (Gemini Flash-Lite). | **90-day free trial** with **$300 in free Google Cloud credits** (plus rate-limited free tier in Google AI Studio). | **~$3.5T Market Cap** (Alphabet; ~$402.8B annual revenue) |
| **[Amazon Bedrock](https://amazon.com)** | Fully managed AWS foundation model API providing unified access to Claude, Llama, Nova, Mistral, and Titan models with Guardrails, Knowledge Bases, and private VPC connectivity. | Starts at **$0.03 / 1M input tokens** & **$0.14 / 1M output tokens** (Amazon Nova Micro). | **6-month new AWS account credits** (**$100–$200** promotional credits); no permanent free token tier. | **~$2.3T+ Market Cap** (Amazon / AWS; multi-billion AI run-rate) |
| **[Anthropic API](https://anthropic.com)** | Enterprise foundation model API serving Claude models with extended thinking, prompt caching, computer use, tool calling, and high-context window processing. | Starts at **$0.10 / 1M input tokens** & **$0.50 / 1M output tokens** (Claude Haiku). | **No permanent free API tier** ($5 minimum prepaid credit purchase required; bundled monthly credits on select paid plans). | **~$1.5T–$2T Valuation** (~$65B–$80B ARR) |
| **[OpenAI API](https://openai.com)** | Industry-standard foundation model API offering GPT and o-series reasoning models, real-time WebRTC audio, structured outputs, embeddings, and Responses API tooling. | Starts at **$0.10 / 1M input tokens** & **$0.50 / 1M output tokens** (lightweight/economy models). | **No permanent free API tier** (occasional limited promotional trial credits expiring in 3–12 months; $5 minimum prepaid credit to start). | **$852B Valuation** (~$40B–$50B+ ARR) |
| **[Databricks Foundation Model APIs](https://databricks.com)** | Serverless and provisioned-throughput inference endpoints hosting frontier open and proprietary models natively inside the Databricks Data Intelligence Platform with Unity Catalog governance. | Starts at **$0.070 / DBU** (pay-per-token & provisioned throughput). | **28-day free trial** with structured trial credits for workspace & Foundation Model APIs. | **$236B Valuation** ($8B+ ARR) |
| **[Fireworks AI](https://fireworks.ai)** | Low-latency generative AI inference platform optimizing text, vision, and audio foundation models with proprietary FireAttention kernels and guaranteed JSON schemas. | Starts at **$0.05 / 1M input tokens** & **$0.20 / 1M output tokens** (serverless open models). | **$1 in free trial credits** for new accounts (strictly rate-limited at ~10 RPM until a payment method is added). | **$17.5B Valuation** ($1B+ ARR) |
| **[Together AI](https://together.ai)** | Dedicated AI inference cloud delivering ultra-fast OpenAI-compatible serverless and dedicated endpoints for open-weight models (Llama, Qwen, DeepSeek) with custom Speculative Decoding. | Starts at **$0.05 / 1M input tokens** & **$0.20 / 1M output tokens** (ultra-light/flash models). | **No unconditional free tier** ($15 minimum starter top-up; Startup Accelerator offers $15K–$50K in credits). | **$8.3B Valuation** ($1B+ ARR) |
| **[Groq (GroqCloud)](https://groq.com)** | Hardware-accelerated inference API powered by custom Language Processing Units (LPUs) delivering deterministic, ultra-high token-per-second throughput for open models. | Starts at **$0.075 / 1M input tokens** & **$0.30 / 1M output tokens** (GPT-OSS 20B). | **Free forever developer tier** (no card required; capped at ~10–30 RPM, ~100 RPD, ~8K TPM, and 200K TPD). | **$3.5B Valuation** (~$500M+ projected revenue) |
| **[Anyscale Endpoints](https://anyscale.com)** | Managed Ray Serve inference platform built by the creators of Ray offering OpenAI-compatible endpoints, LoRA multi-adapter serving, and multi-node GPU scaling. | Starts at **$0.15 / 1M tokens** (input & output for 7B/8B models). | **$100 in free trial credits** for new accounts (usage-based drawdown). | **~$1B Valuation** |
| **[Replicate](https://replicate.com)** | Cloud API platform for running thousands of open-source language, image, video, and audio foundation models via Cog containers with pay-per-second billing. | Starts at **$0.000025 / sec** (CPU) or **$0.000225 / sec** (Nvidia T4 GPU). | **Limited free trial runs/credits** on signup (no recurring monthly free allowance). | **$350M Valuation** (acquired by Cloudflare; ~$5M–$10M+ ARR) |



## 🛠️ Open-Source GitHub Projects

- **[Ollama (`ollama/ollama`)](https://github.com/ollama/ollama)** [![GitHub Repo stars](https://img.shields.io/github/stars/ollama/ollama?style=social&color=white)](https://github.com/ollama/ollama/stargazers)  
  MIT-licensed local and server foundation model runtime wrapping `llama.cpp` with automatic VRAM management, tool calling, vision support, and `/v1` OpenAI-compatible REST endpoints.

- **[llama.cpp (`ggml-org/llama.cpp`)](https://github.com/ggml-org/llama.cpp)** [![GitHub Repo stars](https://img.shields.io/github/stars/ggml-org/llama.cpp?style=social&color=white)](https://github.com/ggml-org/llama.cpp/stargazers)  
  MIT-licensed C/C++ inference engine and `llama-server` providing fast GGUF quantized LLM/VLM serving across CUDA, Apple Metal, Vulkan, ROCm, SYCL, and CPUs with an OpenAI-compatible API.

- **[vLLM (`vllm-project/vllm`)](https://github.com/vllm-project/vllm)** [![GitHub Repo stars](https://img.shields.io/github/stars/vllm-project/vllm?style=social&color=white)](https://github.com/vllm-project/vllm/stargazers)  
  Apache-2.0 high-throughput LLM and VLM inference server powered by PagedAttention, continuous batching, FP8/AWQ/GPTQ quantization, and a drop-in OpenAI-compatible API server.

- **[LocalAI (`mudler/LocalAI`)](https://github.com/mudler/LocalAI)** [![GitHub Repo stars](https://img.shields.io/github/stars/mudler/LocalAI?style=social&color=white)](https://github.com/mudler/LocalAI/stargazers)  
  MIT-licensed self-hosted drop-in OpenAI API replacement supporting LLMs, Stable Diffusion/Flux image generation, Whisper audio transcription, TTS, and embeddings on consumer hardware.

- **[exo (`exo-explore/exo`)](https://github.com/exo-explore/exo)** [![GitHub Repo stars](https://img.shields.io/github/stars/exo-explore/exo?style=social&color=white)](https://github.com/exo-explore/exo/stargazers)  
  Apache-2.0 distributed inference framework that pools everyday devices (Macs, GPUs, Raspberry Pis) into a unified cluster with automatic model partitioning and a ChatGPT-compatible API.

- **[Ray / Ray Serve (`ray-project/ray`)](https://github.com/ray-project/ray)** [![GitHub Repo stars](https://img.shields.io/github/stars/ray-project/ray?style=social&color=white)](https://github.com/ray-project/ray/stargazers)  
  Apache-2.0 scalable compute framework and Ray Serve inference engine for building multi-node, multi-model LLM serving pipelines with fractional GPU sharing and autoscaling.

- **[SGLang (`sgl-project/sglang`)](https://github.com/sgl-project/sglang)** [![GitHub Repo stars](https://img.shields.io/github/stars/sgl-project/sglang?style=social&color=white)](https://github.com/sgl-project/sglang/stargazers)  
  Apache-2.0 fast inference engine for LLMs and multimodal models featuring RadixAttention automatic prefix KV-cache reuse, zero-overhead CPU scheduling, and compressed FSM structured outputs.

- **[NVIDIA TensorRT-LLM (`NVIDIA/TensorRT-LLM`)](https://github.com/NVIDIA/TensorRT-LLM)** [![GitHub Repo stars](https://img.shields.io/github/stars/NVIDIA/TensorRT-LLM?style=social&color=white)](https://github.com/NVIDIA/TensorRT-LLM/stargazers)  
  Apache-2.0 library compiling foundation models into optimized TensorRT engines with FP8/FP4 kernels, in-flight batching, and speculative decoding for maximum NVIDIA GPU throughput.

- **[KoboldCpp (`LostRuins/koboldcpp`)](https://github.com/LostRuins/koboldcpp)** [![GitHub Repo stars](https://img.shields.io/github/stars/LostRuins/koboldcpp?style=social&color=white)](https://github.com/LostRuins/koboldcpp/stargazers)  
  AGPL-3.0 easy-to-use, single-file `llama.cpp` distribution with a built-in web UI and OpenAI-compatible API supporting GGUF models, image generation, and voice.

- **[NVIDIA Triton Inference Server (`triton-inference-server/server`)](https://github.com/triton-inference-server/server)** [![GitHub Repo stars](https://img.shields.io/github/stars/triton-inference-server/server?style=social&color=white)](https://github.com/triton-inference-server/server/stargazers)  
  BSD-3-Clause multi-framework inference server exposing HTTP/REST and gRPC APIs across TensorRT-LLM, vLLM, PyTorch, ONNX Runtime, and custom Python pipelines.

- **[Hugging Face Text Generation Inference (`huggingface/text-generation-inference`)](https://github.com/huggingface/text-generation-inference)** [![GitHub Repo stars](https://img.shields.io/github/stars/huggingface/text-generation-inference?style=social&color=white)](https://github.com/huggingface/text-generation-inference/stargazers)  
  Apache-2.0 Rust and Python inference server engineered for production LLM APIs with tensor parallelism, FlashAttention, watermarked generation, and OpenAI Messages API support.

- **[LMDeploy (`InternLM/lmdeploy`)](https://github.com/InternLM/lmdeploy)** [![GitHub Repo stars](https://img.shields.io/github/stars/InternLM/lmdeploy?style=social&color=white)](https://github.com/InternLM/lmdeploy/stargazers)  
  Apache-2.0 toolkit for compressing, deploying, and serving LLMs and VLMs powered by the TurboMind C++ engine, W4A16/KV8 quantization, and an OpenAI-compatible API server.

- **[MLX LM (`ml-explore/mlx-lm`)](https://github.com/ml-explore/mlx-lm)** [![GitHub Repo stars](https://img.shields.io/github/stars/ml-explore/mlx-lm?style=social&color=white)](https://github.com/ml-explore/mlx-lm/stargazers)  
  MIT-licensed Apple Silicon native framework and HTTP API server (`mlx_lm.server`) running quantized foundation models at maximum unified-memory bandwidth on macOS.

- **[KServe (`kserve/kserve`)](https://github.com/kserve/kserve)** [![GitHub Repo stars](https://img.shields.io/github/stars/kserve/kserve?style=social&color=white)](https://github.com/kserve/kserve/stargazers)  
  Apache-2.0 Kubernetes-native model inference platform providing standardized serverless and vLLM/Triton-backed serving with autoscaling, canary rollouts, and OpenAI-compatible endpoints.

- **[Aphrodite Engine (`PygmalionAI/aphrodite-engine`)](https://github.com/PygmalionAI/aphrodite-engine)** [![GitHub Repo stars](https://img.shields.io/github/stars/PygmalionAI/aphrodite-engine?style=social&color=white)](https://github.com/PygmalionAI/aphrodite-engine/stargazers)  
  AGPL-3.0 high-throughput large-scale inference engine built on vLLM supporting GGUF, EXL2, AWQ, and FP8 quantization with OpenAI and KoboldAI API compatibility.

- **[TabbyAPI (`theroyallab/tabbyAPI`)](https://github.com/theroyallab/tabbyAPI)** [![GitHub Repo stars](https://img.shields.io/github/stars/theroyallab/tabbyAPI?style=social&color=white)](https://github.com/theroyallab/tabbyAPI/stargazers)  
  MIT-licensed FastAPI server powered by ExLlamaV2/ExLlamaV3 delivering ultra-fast single-user and multi-batch quantized inference on consumer GPUs with OpenAI endpoints.

## ⭐ Star History

[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-LLM-Foundation-Model-Inference-APIS&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-LLM-Foundation-Model-Inference-APIS&type=date&legend=top-left)
[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-LLM-Foundation-Model-Inference-APIS&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-LLM-Foundation-Model-Inference-APIS&type=date&legend=top-left)

## 💖 Support

Thank you for checking out **Awesome-LLM-Foundation-Model-Inference-APIS**! 🙏  
If you find this curated list helpful, please consider:
- ⭐ **Starring** the repository
- 🍴 **Forking** and contributing new inference engines or benchmarks
- 📢 **Sharing** it with your team and the AI engineering community
- ☕ **Buying me a coffee** via [GitHub Sponsors](https://github.com/sponsors/ishandutta2007)

## 🤝 How to Contribute



- **[KServe (`kserve/kserve`)](https://github.com)**  

  CNCF standard Kubernetes inference platform orchestrating autoscaling OpenAI-compatible vLLM and Triton endpoints with canary rollouts and disaggregated serving.



- **[Ray Serve (`ray-project/ray`)](https://github.com)**  

  Apache-2.0 distributed Python serving framework powering multi-node tensor-parallel LLM APIs, dynamic LoRA adapter multiplexing, and fractional GPU scheduling.



- **[BentoML & OpenLLM (`bentoml/OpenLLM`)](https://github.com)**  

  Apache-2.0 platform for running any open-weight LLM (Llama, Qwen, Mistral, DeepSeek) as an OpenAI-compatible API endpoint with single-command CLI and OCI container packaging.



- **[LiteLLM Proxy (`BerriAI/litellm`)](https://github.com)**  

  MIT-licensed unified API gateway translating 100+ cloud and self-hosted inference endpoints into a single OpenAI-compatible API with spend tracking and rate limits.

- **[ai-panel (`ai-dashboad/ai-panel`)](https://github.com/ai-dashboad/ai-panel)** [![GitHub Repo stars](https://img.shields.io/github/stars/ai-dashboad/ai-panel?style=social&color=white)](https://github.com/ai-dashboad/ai-panel/stargazers)  

  MIT-licensed self-hosted AI API gateway in Go (Kratos) and React, with OpenAI and Anthropic compatibility and cross-protocol conversion, multi-upstream key pools with automatic failover, RPM/TPM rate limits, and prepaid usage billing.




- **[KoboldCpp (`LostRuins/koboldcpp`)](https://github.com)**  

  AGPL-3.0 single-file self-contained LLM, image, and speech inference server built on `llama.cpp` exposing OpenAI, Ollama, and Kobold REST APIs with zero installation friction.



### Additional Strong Open-Source Options



- **[LoRAX (`predibase/lorax`)](https://github.com)** for serving thousands of fine-tuned LoRA adapters concurrently on a single GPU behind a unified inference API.

- **[llamafile (`Mozilla-Ocho/llamafile`)](https://github.com)** for packaging open foundation model weights and an OpenAI-compatible HTTP server into a single cross-OS executable.

- **[Open WebUI (`open-webui/open-webui`)](https://github.com)** for a feature-rich self-hosted frontend and API proxy connecting Ollama, vLLM, and OpenAI-compatible inference servers.

- **[vLLM-Omni / ComfyUI (`comfyanonymous/ComfyUI`)](https://github.com)** for programmatic API-driven node workflows serving image, video, and audio diffusion foundation models.

- **[Whisper.cpp (`ggml-org/whisper.cpp`)](https://github.com)** and **[Kokoro / Piper TTS](https://github.com)** for self-hosted, low-latency speech-to-text and text-to-speech inference APIs.
