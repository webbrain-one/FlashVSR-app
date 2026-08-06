

# FlashVSR App

FlashVSR is built on a FastAPI/Celery backend and a Vite/React frontend, offering an end-to-end experience for uploading, parameter customization, task monitoring, and result downloading around the FlashVSR v1.1 inference pipeline. Model weights, uploaded/downloaded files, and GPU jobs are centrally orchestrated by Celery + Redis, while the React UI reflects task statuses in real-time via the `/api` endpoints.

![FlashVSR Web UI](assets/FlashVSR-app.webp)

## Documentation

- `docs/architecture.md`: System overview from an architectural and project structure perspective.
- `docs/api.md`: External OpenAPI routes, request, and response specifications for the system.
- `docs/deployment.md`: Step-by-step guides for local development, Docker Compose, and operational commands.

## Key Features

- **Task Progress and Status Panel**: The system provides `/api/tasks` endpoints to create, query, paginate, and remove tasks, and reports GPU and FlashVSR asset health via `/api/system/status`.
- **FlashVSR Inference Wrapper (Tiny Long Only)**: The backend encapsulates the FlashVSR v1.1 inference code within `backend/app/flashvsr_core`, exposing only the Tiny Long variant to prevent third-party code from participating directly in runtime loading, while automatically selecting default weights via `settings.DEFAULT_MODEL_VARIANT`.
- **Uploads and Storage**: Uploaded files are saved in `backend/storage/uploads`, while outputs and previews are placed in `backend/storage/results`; the Celery controller deletes disk data and database records during task cleanup.
- **FFmpeg Preprocessing**: The frontend allows selecting a preprocessing width (e.g., 640/768/896/960/...). Before GPU inference, FFmpeg will unconditionally re-sample the media to that width (with height automatically adapted to maintain the original aspect ratio). The backend then upscales it according to the super-resolution multiplier and aligns the final height and width downward to the nearest multiple of 128 to satisfy FlashVSR's window constraints. The task details will display the estimated super-resolution output resolution for easy verification of target pixels.

For more details on preprocessing width, scaling, and 128-multiple alignment, please refer to the "Resolution and Scaling Behavior" section in `docs/deployment.md`.

## Quick Reference

- Backend virtual environment and dependencies: `cd backend && uv venv --python 3.12 && source .venv/bin/activate && uv sync`.
- Frontend startup: `cd frontend && pnpm install && pnpm dev`.
- Start Celery Worker: `cd backend && source .venv/bin/activate && celery -A app.core.celery_app worker --loglevel=info --concurrency=1`.
- Build Block-Sparse-Attention CUDA extension: `bash scripts/install_block_sparse_attn.sh` (requires local CUDA 11.6+ and NVCC).
- Full-stack deployment: `docker compose up --build` (requires NVIDIA Container Toolkit and GPU drivers prepared).

For additional steps, please refer to `docs/deployment.md`.
