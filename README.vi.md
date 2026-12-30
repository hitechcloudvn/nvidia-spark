<p align="center"><img src="docs/presentation/images/banner-vi.png" alt="AI HomeLab trên NVIDIA Spark: Chạy LLM cục bộ và coding agent trên một máy NVIDIA DGX Spark"></p>

# AI HomeLab trên NVIDIA Spark

[English](README.md) · **Tiếng Việt**

Bộ script, ảnh Docker và preset để tự chạy mô hình trên NVIDIA DGX Spark. llama.cpp, vLLM hoặc MAX phục vụ mô hình, Claude Code Router chuyển yêu cầu tới mô hình cục bộ hoặc nhà cung cấp bên ngoài, Vibe Kanban điều phối coding agent. Đây là bộ công cụ home lab cho một máy, không phải sản phẩm cho cụm máy.

**Showcase**: [tính năng, luồng xử lý, thành phần](docs/presentation/SHOWCASE.vi.md) · **Bài giới thiệu**: [PowerPoint](docs/presentation/nvidia-spark-vi.pptx), [PDF](docs/presentation/nvidia-spark-vi.pdf)

<p align="center"><img src="docs/presentation/images/features-vi.png" alt="Bạn có những gì: Ba cách phục vụ mô hình; Preset mô hình; Script tải mô hình; Claude Code Router; Vibe Kanban; Chỉ mở cổng cục bộ"></p>

## Cách hoạt động

<p align="center"><img src="docs/presentation/images/flow-vi.png" alt="Giao việc → Agent → Router → Mô hình"></p>

## Bố cục repository

| Đường dẫn | Mục đích |
| --- | --- |
| `docker-compose.yaml` | Dịch vụ `max-inference`, `llama.cpp`, `vibe-kanban` |
| `Dockerfile.llama.cpp.spark` | Ảnh llama.cpp CUDA 13 (target: base/full/light/server) |
| `Dockerfile.vllm.spark` | Ảnh vLLM CUDA 13 (target: vllm-base) |
| `Dockerfile.vibe-kanban` | Ảnh Vibe Kanban + Claude Code Router |
| `build-*-docker.sh` | Build ảnh cục bộ (tuỳ chọn - CI build cùng ảnh) |
| `run-*.sh` | Chạy inference server / agent stack |
| `download-hf-models.sh` | Tải danh mục model |
| `install-*.sh`, `nvidia-docker-runtime.sh`, `docker-bash-completion.sh` | Thiết lập host |
| `llama.cpp.models.ini` | Preset model cho llama.cpp server |
| `docs/` | Quy trình phát hành, ghi chú tích hợp |

## Bắt đầu nhanh

```bash
# 1. Biến môi trường
cp .env.example .env          # điền khoá

# 2. NVIDIA Docker runtime (một lần)
./nvidia-docker-runtime.sh

# 3. Model (hàng trăm GB)
./install-hf.sh
./download-hf-models.sh

# 4a. Inference server qua Compose
docker compose up -d llama.cpp

# 4b. Toàn bộ agent stack
./run-claude-code-router.sh   # router + MCP
./run-vibe-kanban.sh          # giao diện Vibe Kanban ở cổng 8888
```

Ảnh dựng sẵn tự động kéo từ GHCR; nếu muốn build cục bộ dùng `./build-llama.cpp-cuda13-docker.sh` / `./build-vllm-cuda13-docker.sh` (cần máy arm64).

## Ảnh (GHCR)

| Ảnh | Tag |
| --- | --- |
| `ghcr.io/hitechcloudvn/nvidia-spark/llama.cpp` | `spark-full`, `latest`, `vX.Y.Z` |
| `ghcr.io/hitechcloudvn/nvidia-spark/vllm` | `spark`, `latest`, `vX.Y.Z` |
| `ghcr.io/hitechcloudvn/nvidia-spark/vibe-kanban` | `spark`, `latest`, `vX.Y.Z` |

## Model hỗ trợ

Cấu hình trong `llama.cpp.models.ini`:

- `noctrex/MiniMax-M2-139B` (MiniMax-M2-REAP-139B-A10B-MXFP4)
- `noctrex/Qwen3-Next-80B` (ngữ cảnh 1M, YaRN rope-scaling)
- `noctrex/Nemotron-3-Nano-30B`
- `unsloth/Devstral-2-123B-Instruct-2512-GGUF`
- `bartowski/zai-org_GLM-4.7`
- `endyjasmi/Qwen3-Embedding-8B`

`download-hf-models.sh` tải thêm model lập trình, VLM, embedding, ảnh/video (ComfyUI), giọng nói và OCR.

## Biến môi trường

Xem `.env.example`: `HF_TOKEN`, `OPENROUTER_API_KEY`, `DEEPSEEK_API_KEY`, `GITHUB_USER`, `GITHUB_EMAIL`, `AGENT_INFERENCE_SERVER`, `AGENT_MAIN_MODEL`, `AGENT_BACKGROUND_MODEL`, `VIBE_KANBAN_PORT`.

## CI/CD & phát hành

- `ci.yml`: lint (shellcheck + kiểm tra YAML) trên mọi push/PR.
- `release.yml`: khi có tag `v*`: build cả ba ảnh trên runner arm64, đẩy lên GHCR, tạo GitHub Release từ `CHANGELOG.md`. Các bước build GPU upstream dễ hỏng được đặt không chặn (`continue-on-error`) để release luôn được phát hành.
- `.gitlab-ci.yml`: lint + GitLab Release theo tag `v*`.

Release theo semver; quy trình tại [`docs/RELEASE.md`](docs/RELEASE.md).

## Yêu cầu

- GPU NVIDIA có CUDA (khuyến nghị DGX Spark, sm_121 / GB10)
- Docker + Docker Compose, NVIDIA Container Toolkit
- Bun runtime (cài qua `install-bun.sh`)
- Khuyến nghị ~128 GB RAM cho các model MoE lớn; hàng trăm GB ổ đĩa cho danh mục model

## Giấy phép

MIT, xem [LICENSE](LICENSE). Bản quyền kép: phần gốc bởi [Slach/nvidia-spark](https://github.com/Slach/nvidia-spark), sửa đổi và bảo trì bởi Nguyễn Thanh An (thanhan92f1) - HiTechCloud (`hitechcloudvn`).

## Ghi nhận

Dựa trên [Slach/nvidia-spark](https://github.com/Slach/nvidia-spark). Cảm ơn các dự án upstream: [llama.cpp](https://github.com/ggml-org/llama.cpp), [vLLM](https://github.com/vllm-project/vllm), [Claude Code Router](https://github.com/musistudio/claude-code-router), [Vibe Kanban](https://vibekanban.com).

## Kho mã nguồn

[![CI](https://github.com/hitechcloudvn/nvidia-spark/actions/workflows/ci.yml/badge.svg)](https://github.com/hitechcloudvn/nvidia-spark/actions/workflows/ci.yml)
[![Release](https://github.com/hitechcloudvn/nvidia-spark/actions/workflows/release.yml/badge.svg)](https://github.com/hitechcloudvn/nvidia-spark/actions/workflows/release.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

- GitHub: <https://github.com/hitechcloudvn/nvidia-spark>
- GitLab: <https://gitlab.com/hitechcloudvn/nvidia-spark>

## Tài liệu dự án

[Giấy phép](LICENSE) · [Chính sách bảo mật](SECURITY.md) · [Đóng góp](CONTRIBUTING.md) · [Quy tắc ứng xử](CODE_OF_CONDUCT.md) · [Hỗ trợ](SUPPORT.md) · [Nhật ký thay đổi](CHANGELOG.md)
