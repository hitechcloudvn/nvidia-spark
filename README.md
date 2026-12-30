<p align="center"><img src="docs/presentation/images/banner-en.png" alt="NVIDIA Spark AI HomeLab: Local LLM serving and coding agents on a single NVIDIA DGX Spark"></p>

# NVIDIA Spark AI HomeLab

**English** · [Tiếng Việt](README.vi.md)

Scripts, Docker images and presets for running your own models on an NVIDIA DGX Spark. llama.cpp, vLLM or MAX serve the models, Claude Code Router sends requests to local or remote providers, and Vibe Kanban runs coding agents. It is a home lab toolkit for one machine, not a cluster product.

**Showcase**: [features, flow, components](docs/presentation/SHOWCASE.md) · **Overview deck**: [PowerPoint](docs/presentation/nvidia-spark-en.pptx), [PDF](docs/presentation/nvidia-spark-en.pdf)

<p align="center"><img src="docs/presentation/images/features-en.png" alt="What you get: Three serving options; Model presets; Model download script; Claude Code Router; Vibe Kanban; Local ports only"></p>

## How it works

<p align="center"><img src="docs/presentation/images/flow-en.png" alt="Task → Agent → Router → Model"></p>

## Repository layout

| Path | Purpose |
| --- | --- |
| `docker-compose.yaml` | `max-inference`, `llama.cpp`, `vibe-kanban` services |
| `Dockerfile.llama.cpp.spark` | llama.cpp CUDA 13 image (targets: base/full/light/server) |
| `Dockerfile.vllm.spark` | vLLM CUDA 13 image (target: vllm-base) |
| `Dockerfile.vibe-kanban` | Vibe Kanban + Claude Code Router image |
| `build-*-docker.sh` | Local image builds (optional - CI builds the same images) |
| `run-*.sh` | Run inference servers / agent stack |
| `download-hf-models.sh` | Download the model catalog |
| `install-*.sh`, `nvidia-docker-runtime.sh`, `docker-bash-completion.sh` | Host setup |
| `llama.cpp.models.ini` | Model presets for llama.cpp server |
| `docs/` | Release process, integration notes |

## Quick start

```bash
# 1. Environment
cp .env.example .env          # fill in your keys

# 2. NVIDIA Docker runtime (once)
./nvidia-docker-runtime.sh

# 3. Models (hundreds of GB)
./install-hf.sh
./download-hf-models.sh

# 4a. Inference server via Docker Compose
docker compose up -d llama.cpp

# 4b. Full agent stack
./run-claude-code-router.sh   # router + MCP
./run-vibe-kanban.sh          # Vibe Kanban UI on :8888
```

Prebuilt images are pulled from GHCR automatically; to build locally use `./build-llama.cpp-cuda13-docker.sh` / `./build-vllm-cuda13-docker.sh` (arm64 host required).

## Images (GHCR)

| Image | Tags |
| --- | --- |
| `ghcr.io/hitechcloudvn/nvidia-spark/llama.cpp` | `spark-full`, `latest`, `vX.Y.Z` |
| `ghcr.io/hitechcloudvn/nvidia-spark/vllm` | `spark`, `latest`, `vX.Y.Z` |
| `ghcr.io/hitechcloudvn/nvidia-spark/vibe-kanban` | `spark`, `latest`, `vX.Y.Z` |

## Models supported

Configured in `llama.cpp.models.ini`:

- `noctrex/MiniMax-M2-139B` (MiniMax-M2-REAP-139B-A10B-MXFP4)
- `noctrex/Qwen3-Next-80B` (1M context, YaRN rope-scaling)
- `noctrex/Nemotron-3-Nano-30B`
- `unsloth/Devstral-2-123B-Instruct-2512-GGUF`
- `bartowski/zai-org_GLM-4.7`
- `endyjasmi/Qwen3-Embedding-8B`

`download-hf-models.sh` additionally fetches coding, VLM, embedding, image/video (ComfyUI), voice and OCR models.

## Environment variables

See `.env.example`: `HF_TOKEN`, `OPENROUTER_API_KEY`, `DEEPSEEK_API_KEY`, `GITHUB_USER`, `GITHUB_EMAIL`, `AGENT_INFERENCE_SERVER`, `AGENT_MAIN_MODEL`, `AGENT_BACKGROUND_MODEL`, `VIBE_KANBAN_PORT`.

## CI/CD & releases

- `ci.yml`: lint (shellcheck + YAML validation) on every push/PR.
- `release.yml`: on `v*` tags: builds all three images on arm64 runners, pushes them to GHCR, and publishes the GitHub Release from `CHANGELOG.md`. Fragile upstream GPU builds are non-blocking (`continue-on-error`), so releases always publish.
- `.gitlab-ci.yml`: lint + GitLab Release on `v*` tags.

Releases follow semver; the process is documented in [`docs/RELEASE.md`](docs/RELEASE.md).

## Requirements

- NVIDIA GPU with CUDA (DGX Spark, sm_121 / GB10 recommended)
- Docker + Docker Compose, NVIDIA Container Toolkit
- Bun runtime (installed by `install-bun.sh`)
- ~128 GB RAM recommended for the large MoE models; hundreds of GB of disk for the model catalog

## License

MIT, see [LICENSE](LICENSE). Dual copyright: original portions by [Slach/nvidia-spark](https://github.com/Slach/nvidia-spark), modifications and maintenance by Nguyễn Thanh An (thanhan92f1) - HiTechCloud (`hitechcloudvn`).

## Acknowledgements

Based on [Slach/nvidia-spark](https://github.com/Slach/nvidia-spark). Thanks to the upstream projects: [llama.cpp](https://github.com/ggml-org/llama.cpp), [vLLM](https://github.com/vllm-project/vllm), [Claude Code Router](https://github.com/musistudio/claude-code-router), [Vibe Kanban](https://vibekanban.com).

## Repositories

[![CI](https://github.com/hitechcloudvn/nvidia-spark/actions/workflows/ci.yml/badge.svg)](https://github.com/hitechcloudvn/nvidia-spark/actions/workflows/ci.yml)
[![Release](https://github.com/hitechcloudvn/nvidia-spark/actions/workflows/release.yml/badge.svg)](https://github.com/hitechcloudvn/nvidia-spark/actions/workflows/release.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

- GitHub: <https://github.com/hitechcloudvn/nvidia-spark>
- GitLab: <https://gitlab.com/hitechcloudvn/nvidia-spark>

## Project documents

[License](LICENSE) · [Security policy](SECURITY.md) · [Contributing](CONTRIBUTING.md) · [Code of conduct](CODE_OF_CONDUCT.md) · [Support](SUPPORT.md) · [Changelog](CHANGELOG.md)
