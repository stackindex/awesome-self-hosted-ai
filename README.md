# Awesome Self-Hosted AI

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![Contributions welcome](https://img.shields.io/badge/contributions-welcome-brightgreen.svg)](CONTRIBUTING.md)

Run AI software on hardware you control. Check each project’s installation guide for hardware needs, model downloads and any external API dependencies.

⭐ **Found this list useful?** Star the repository to support its continued maintenance and easily find it again.

> **Sponsor this directory** · [Ask about the top placement](https://github.com/stackindex/awesome-self-hosted-ai/issues/new?template=sponsorship.yml) (public inquiry). Paid placements carry an **Ad** label. [Sponsorship policy](CONTRIBUTING.md#sponsorship)

## Find a tool

| I want to… | Browse |
| --- | --- |
| Run a language model on my own machine | [Local Model Runners](#local-model-runners) |
| Chat with models through a private interface | [Chat Interfaces](#chat-interfaces) |
| Create or process visual media locally | [Image & Video](#image--video) |
| Transcribe recordings or synthesize speech | [Speech & Audio](#speech--audio) |
| Answer questions using my own documents | [Document Search & RAG](#document-search--rag) |
| Store embeddings and search by similarity | [Vector Databases](#vector-databases) |
| Host agents and automate tasks | [Agents & Workflows](#agents--workflows) |
| Serve models to other applications | [Model Serving & Deployment](#model-serving--deployment) |

Entries appear once, alphabetically within their main workflow. [How we select tools](CONTRIBUTING.md#selection-criteria) · [Suggest a tool](https://github.com/stackindex/awesome-self-hosted-ai/issues/new?template=suggest-a-tool.md)

## Local Model Runners

- [KoboldCpp](https://github.com/LostRuins/koboldcpp) - Runs local models from a single executable with a built-in browser interface.
- [llama.cpp](https://github.com/ggml-org/llama.cpp) - Runs GGUF language models on CPUs and GPUs through a command line or a local server.
- [LocalAI](https://github.com/mudler/LocalAI) - Serves local chat, image, speech and video models through APIs compatible with existing AI clients.
- [MLX LM](https://github.com/ml-explore/mlx-lm) - Runs and fine-tunes language models on Apple silicon using the MLX framework.
- [Ollama](https://github.com/ollama/ollama) - Downloads and runs language models from a terminal and exposes them through a local API.
- [textgen](https://github.com/oobabooga/textgen) - Runs text and vision models in a desktop app with tool calling and a local API.

## Chat Interfaces

- [AnythingLLM](https://github.com/Mintplex-Labs/anything-llm) - Organizes documents and conversations into workspaces that can use local models.
- [Hugging Face Chat UI](https://github.com/huggingface/chat-ui) - Provides the SvelteKit chat interface behind HuggingChat for use with a configured model endpoint.
- [Jan](https://github.com/janhq/jan) - Runs offline chats with downloaded language models in a desktop application.
- [LibreChat](https://github.com/LibreChat-AI/LibreChat) - Connects local models and hosted providers to a shared, self-hosted chat interface.
- [LobeHub](https://github.com/lobehub/lobehub) - Offers a self-hosted workspace for conversations, agents and shared knowledge.
- [Open WebUI](https://github.com/open-webui/open-webui) - Provides a browser interface for Ollama and OpenAI-compatible servers with document search.

## Image & Video

- [chaiNNer](https://github.com/chaiNNer-org/chaiNNer) - Chains local image processing and neural upscaling steps in a visual editor.
- [ComfyUI](https://github.com/Comfy-Org/ComfyUI) - Connects models, samplers and image processing steps in reusable image and video workflows.
- [Diffusers](https://github.com/huggingface/diffusers) - Runs diffusion pipelines for image, video and audio generation from Python.
- [Invoke](https://github.com/invoke-ai/InvokeAI) - Combines image and video generation with a layered canvas and node-based workflows.
- [LTX-2](https://github.com/Lightricks/LTX-2) - Provides Python tools for local audio and video generation and LoRA training.
- [Stable Diffusion Web UI](https://github.com/AUTOMATIC1111/stable-diffusion-webui) - Runs Stable Diffusion in a browser interface for text prompts, image editing and inpainting.
- [Upscayl](https://github.com/upscayl/upscayl) - Enlarges images with local AI upscaling models in a desktop app.
- [Wan2.2](https://github.com/Wan-Video/Wan2.2) - Generates video from a text prompt or a starting image using downloadable model weights.

## Speech & Audio

- [CosyVoice](https://github.com/QwenAudio/CosyVoice) - Synthesizes speech in multiple languages using locally deployed voice models.
- [faster-whisper](https://github.com/SYSTRAN/faster-whisper) - Transcribes audio with Whisper models through the CTranslate2 inference engine.
- [Piper](https://github.com/OHF-Voice/piper1-gpl) - Converts text to speech on the device using downloadable neural voices.
- [pyannote.audio](https://github.com/pyannote/pyannote-audio) - Identifies when each speaker talks in a recording and detects overlapping speech.
- [sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx) - Runs speech recognition, synthesis and speaker identification on devices using ONNX Runtime.
- [Whisper](https://github.com/openai/whisper) - Transcribes multilingual recordings and translates speech into English text.
- [whisper.cpp](https://github.com/ggml-org/whisper.cpp) - Runs Whisper speech recognition in C and C++ on desktop and mobile hardware.
- [WhisperX](https://github.com/m-bain/whisperX) - Adds word-level timestamps and speaker labels to Whisper transcripts.

## Document Search & RAG

- [Docling](https://github.com/docling-project/docling) - Converts PDFs and office files into structured text while preserving tables and document layout.
- [LightRAG](https://github.com/HKUDS/LightRAG) - Combines graph and vector retrieval to find related passages and entities for a question.
- [Onyx](https://github.com/onyx-dot-app/onyx) - Connects workplace data sources to a self-hosted search and chat application.
- [PickPDF](https://pickpdf.app/pdf-tools/local-ai-pdf) - Answers questions about PDF text using a built-in browser model or a local Ollama or LM Studio server.
- [Quivr](https://github.com/The-Vibe-Company/quivr) - Indexes incoming content for hybrid search and sends alerts when new items match a query.
- [RAGFlow](https://github.com/infiniflow/ragflow) - Parses documents and retrieves supporting passages for answers with citations.
- [Unstructured](https://github.com/Unstructured-IO/unstructured) - Splits documents into elements such as headings, tables and paragraphs for indexing.

## Vector Databases

- [Chroma](https://github.com/chroma-core/chroma) - Stores documents, metadata and embeddings in searchable collections on disk or behind a server.
- [Milvus](https://github.com/milvus-io/milvus) - Indexes large collections of vectors and distributes similarity searches across a cluster.
- [pgvector](https://github.com/pgvector/pgvector) - Adds vector columns and similarity queries to an existing PostgreSQL database.
- [Qdrant](https://github.com/qdrant/qdrant) - Combines nearest-neighbor search with filters on metadata stored alongside vectors.
- [Weaviate](https://github.com/weaviate/weaviate) - Stores objects and their vectors together for semantic search with structured filters.

## Agents & Workflows

- [Dify](https://github.com/langgenius/dify) - Runs visual agent workflows and document retrieval pipelines on a self-hosted server.
- [goose](https://github.com/aaif-goose/goose) - Runs a desktop or terminal agent that can load local models and connect to MCP tools.
- [Langflow](https://github.com/langflow-ai/langflow) - Lets you host visual workflows and make them available to other applications as tools.
- [n8n](https://github.com/n8n-io/n8n) - Connects local model calls to application events and scheduled jobs on your own server.
- [OpenClaw](https://github.com/openclaw/openclaw) - Hosts a personal assistant that handles requests from connected messaging apps.
- [OpenHands](https://github.com/OpenHands/OpenHands) - Runs coding agents and scheduled development tasks in a self-hosted workspace.

## Model Serving & Deployment

- [ai-panel](https://github.com/ai-dashboad/ai-panel) - Runs a self-hosted AI API gateway that forwards OpenAI- and Anthropic-compatible requests through upstream key pools and records prepaid usage.
- [BentoML](https://github.com/BentoML/BentoML) - Packages Python inference code and model dependencies into deployable API services.
- [GPUStack](https://github.com/gpustack/gpustack) - Manages GPU resources across machines and schedules model servers on available hardware.
- [KServe](https://github.com/kserve/kserve) - Deploys model inference services on Kubernetes with support for multiple serving frameworks.
- [MLflow](https://github.com/mlflow/mlflow) - Tracks model experiments and maintains a versioned model registry on a self-hosted server.
- [SGLang](https://github.com/sgl-project/sglang) - Serves language and vision models with shared prefix caching for repeated prompts.
- [TensorRT LLM](https://github.com/NVIDIA/TensorRT-LLM) - Optimizes and serves language models on NVIDIA GPUs.
- [Triton Inference Server](https://github.com/triton-inference-server/server) - Serves models from multiple frameworks through a common HTTP or gRPC endpoint.
- [vLLM](https://github.com/vllm-project/vllm) - Batches concurrent generation requests and exposes language models through an OpenAI-compatible server.
- [Xinference](https://github.com/xorbitsai/inference) - Launches chat, embedding, reranking and media models with a choice of inference engines.

## Contributing

[StackIndex](https://github.com/stackindex) welcomes corrections and new tools. Check the [contribution guidelines](CONTRIBUTING.md) before opening a pull request. We review official sources and check links weekly. Inclusion does not imply hands-on testing or endorsement.

## License

[CC0 1.0](LICENSE)
