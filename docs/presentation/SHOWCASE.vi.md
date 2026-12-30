<p align="center"><img src="images/banner-vi.png" alt="AI HomeLab trên NVIDIA Spark"></p>

# Showcase: AI HomeLab trên NVIDIA Spark

[English](SHOWCASE.md) · **Tiếng Việt** · [Về README](../../README.vi.md)

Chạy LLM cục bộ và coding agent trên một máy NVIDIA DGX Spark.

Tải về: [PowerPoint](nvidia-spark-vi.pptx) · [PDF](nvidia-spark-vi.pdf)

## Bộ công cụ này giúp gì

| Trước đây | Với dự án này |
| --- | --- |
| llama.cpp và vLLM cần bản build riêng cho GPU này | Ảnh CUDA 13 arm64 được build ở CI và kéo từ GHCR |
| Mỗi mô hình lớn cần thông số ngữ cảnh và bộ nhớ riêng | llama.cpp.models.ini giữ preset cho từng mô hình |
| Agent gửi mọi yêu cầu tới API trả phí | Router giữ lại những yêu cầu bạn chọn cho mô hình cục bộ |

## Bạn có những gì

<img src="images/features-vi.png" alt="Ba cách phục vụ mô hình; Preset mô hình; Script tải mô hình; Claude Code Router; Vibe Kanban; Chỉ mở cổng cục bộ">

## Một việc lập trình chạy trên mô hình của bạn

<img src="images/flow-vi.png" alt="Giao việc → Agent → Router → Mô hình">

## Tìm gì ở đâu

| Thành phần | Nhiệm vụ |
| --- | --- |
| docker-compose.yaml | Dịch vụ max-inference, llama.cpp và vibe-kanban |
| Dockerfile.* | Ảnh llama.cpp, vLLM và Vibe Kanban |
| llama.cpp.models.ini | Preset cho máy chủ llama.cpp |
| run-*.sh, install-*.sh | Chạy dịch vụ và chuẩn bị máy |
| docs/ | Quy trình phát hành và ghi chú tích hợp |

## Bắt đầu từ máy trống

1. Chép .env.example thành .env rồi điền khoá
2. Cài NVIDIA Docker runtime, sau đó tải mô hình
3. Chạy llama.cpp bằng Compose, rồi tới router và bảng Kanban

```bash
cp .env.example .env          # fill in your keys
./nvidia-docker-runtime.sh    # once per machine

./install-hf.sh
./download-hf-models.sh       # hundreds of GB

docker compose up -d llama.cpp
./run-claude-code-router.sh
./run-vibe-kanban.sh          # http://127.0.0.1:8888
```

## Cần biết trước khi bắt đầu

- **Ổ đĩa và bộ nhớ.** Danh sách mô hình chiếm hàng trăm GB; mô hình MoE lớn cần khoảng 128 GB RAM
- **Ảnh vLLM có thể chậm hơn.** Bước build này được phép lỗi khi phát hành nên có thể thiếu tag mới nhất
- **Ngữ cảnh MiniMax bị giảm.** Preset dùng 167.936 token vì 192k không vừa 128 GB

## Xem trước bài giới thiệu

[<img src="images/deck-vi.png" alt="Xem trước bài giới thiệu">](nvidia-spark-vi.pdf)
