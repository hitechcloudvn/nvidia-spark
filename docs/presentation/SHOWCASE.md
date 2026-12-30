<p align="center"><img src="images/banner-en.png" alt="NVIDIA Spark AI HomeLab"></p>

# NVIDIA Spark AI HomeLab: showcase

**English** · [Tiếng Việt](SHOWCASE.vi.md) · [Back to README](../../README.md)

Local LLM serving and coding agents on a single NVIDIA DGX Spark.

Download: [PowerPoint](nvidia-spark-en.pptx) · [PDF](nvidia-spark-en.pdf)

## What it saves you

| Before | With this project |
| --- | --- |
| llama.cpp and vLLM need special builds for this GPU | CUDA 13 arm64 images are built in CI and pulled from GHCR |
| Each large model needs its own context and memory settings | llama.cpp.models.ini holds a preset per model |
| Agents send every request to a paid API | The router keeps chosen requests on your local model |

## What you get

<img src="images/features-en.png" alt="Three serving options; Model presets; Model download script; Claude Code Router; Vibe Kanban; Local ports only">

## A coding task on your own model

<img src="images/flow-en.png" alt="Task → Agent → Router → Model">

## Where things are

| Part | What it does |
| --- | --- |
| docker-compose.yaml | Services max-inference, llama.cpp and vibe-kanban |
| Dockerfile.* | llama.cpp, vLLM and Vibe Kanban images |
| llama.cpp.models.ini | Presets for the llama.cpp server |
| run-*.sh, install-*.sh | Start services and prepare the host |
| docs/ | Release process and integration notes |

## From a clean machine

1. Copy .env.example to .env and fill in the keys
2. Install the NVIDIA Docker runtime, then download models
3. Start llama.cpp with Compose, then the router and the board

```bash
cp .env.example .env          # fill in your keys
./nvidia-docker-runtime.sh    # once per machine

./install-hf.sh
./download-hf-models.sh       # hundreds of GB

docker compose up -d llama.cpp
./run-claude-code-router.sh
./run-vibe-kanban.sh          # http://127.0.0.1:8888
```

## Know before you start

- **Disk and memory.** The model list takes hundreds of GB; large MoE models want about 128 GB of RAM
- **vLLM image can lag.** Its build is allowed to fail in a release, so the newest tag may be missing
- **MiniMax context is reduced.** The preset uses 167,936 tokens because 192k does not fit in 128 GB

## Deck preview

[<img src="images/deck-en.png" alt="Deck preview">](nvidia-spark-en.pdf)
