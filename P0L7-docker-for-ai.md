# Notes: P0L7 (Phase 0, Lesson 7): Docker for AI

Date: 2026-12-19

**Goal:** Understand what Docker, images, containers, Dockerfiles, volumes, GPU passthrough, and Docker Compose are — explained from scratch in plain English — and learn how they power AI projects.

### 1. The Problem: "Works on My Machine"
In Lesson 6, virtual environments isolated your **Python packages**. But an AI project depends on much more than Python:
- The **operating system** (e.g., Ubuntu Linux) and system-level C libraries
- The **CUDA toolkit** and **cuDNN** (NVIDIA's software for running math on a GPU)
- Exact **compiler versions** needed to build specialized AI libraries (like `flash-attn`)
- Other programs your app talks to (like a **vector database** for a RAG app)

If your laptop has Python 3.12, PyTorch 2.3, and CUDA 12.4, and a teammate's computer or cloud server has Python 3.10, PyTorch 2.1, and CUDA 11.8, your code crashes.

### 2. Core Concept: What Is Docker?

#### Plain-English Glossary
- **Host (Host machine):** Your actual physical computer (your laptop or a cloud server) where Docker is installed.
- **OS Kernel:** The core brain of an operating system (Linux, Windows, macOS) that talks directly to your hardware (CPU, RAM, disk, GPU).
- **Virtual Machine (VM):** Software that pretends to be a whole separate computer, booting its own full operating system and its own kernel. Heavy, uses lots of RAM, takes minutes to start.
- **Container:** A sealed, self-contained box running on your host computer. Inside are your code, Python, and every library it needs. Unlike a VM, it **shares your host's OS kernel**, so it is lightweight and starts in **seconds**.
- **Image:** A read-only blueprint (like a recipe or cookie cutter) used to create containers. You can launch 1 or 10 containers from the exact same image.
- **Dockerfile:** A plain-text instruction file that tells Docker how to build an image, step by step.
- **Volume:** A real folder on your host computer plugged into a container, so files (like big AI models or datasets) don't disappear when the container is deleted.
- **Docker Compose:** A tool that starts and connects multiple containers at once (e.g., your AI app + a vector database) using one config file (`docker-compose.yml`).

#### Why AI Projects Need Docker
1. **Fragile GPU toolkits:** CUDA versions must match. Docker packs the exact CUDA toolkit inside the container while sharing the host's GPU driver.
2. **Huge model weights:** A 7B-parameter AI model is ~14 GB. Using a **volume**, you store the model on your host drive so you don't re-download 14 GB every time you rebuild the container.
3. **Multi-service apps:** Real AI apps (like a RAG product or an agent) aren't just one script — they combine an AI server, a vector database, and maybe a web UI. Docker Compose runs them together with one command.

### 3. Common Container Patterns & Base Images

#### 3 Common Container Patterns in AI
- **Dev Container:** Full toolkit (Jupyter, editor tools, debugging tools) for experimenting.
- **Training Container:** Minimal (just your training script + dependencies) for running on GPU servers.
- **Inference Container:** Small and fast to start, built just to serve predictions to users in production.

#### Base Image (`FROM`) & Image Layers
- **Base Image:** The starting point of every Dockerfile (the `FROM` line). Instead of installing Linux from scratch, you start from a ready-made image.
- **Layer (and Caching):** Every instruction in a Dockerfile creates a saved snapshot called a **layer**. If you edit line 10 and rebuild, Docker reuses cached layers 1–9 instead of re-downloading everything.

| Base Image | What's inside | When to use it | Approx. Size |
|------------|---------------|----------------|--------------|
| `nvidia/cuda:12.4.1-devel-ubuntu22.04` | Ubuntu + full CUDA toolkit + **compilers (`nvcc`)** | Building GPU packages from source (e.g., `flash-attn`, `bitsandbytes`) | ~4 GB |
| `nvidia/cuda:12.4.1-runtime-ubuntu22.04` | Ubuntu + CUDA runtime only (**no compilers**) | Running pre-built GPU code (smaller image) | ~1.5 GB |
| `pytorch/pytorch:2.6.0-cuda12.4-cudnn9-runtime` | CUDA + **PyTorch pre-installed** | Skipping the slow PyTorch install step | ~6 GB |
| `python:3.12-slim` | Minimal Linux + Python 3.12 (**CPU only, no CUDA**) | CPU-only tools, lightweight apps | ~150 MB |

### 4. Reading an AI Dockerfile — Part 1 (Setup & System Tools)
```dockerfile
FROM --platform=linux/amd64 nvidia/cuda:12.4.1-devel-ubuntu22.04

ENV DEBIAN_FRONTEND=noninteractive
ENV PYTHONUNBUFFERED=1

RUN apt-get update && apt-get install -y --no-install-recommends \
    software-properties-common git curl build-essential \
    && add-apt-repository -y ppa:deadsnakes/ppa \
    && apt-get update && apt-get install -y --no-install-recommends \
    python3.12 python3.12-venv python3.12-dev \
    && rm -rf /var/lib/apt/lists/*
```
- **`FROM`**: Picks the base image (`--platform=linux/amd64` ensures standard 64-bit Intel/AMD compatibility for PyTorch CUDA wheels).
- **`ENV`**: Sets environment variables inside the image:
  - `DEBIAN_FRONTEND=noninteractive`: Prevents Ubuntu's installer from pausing to ask interactive prompts during a build.
  - `PYTHONUNBUFFERED=1`: Forces Python `print()` output to appear immediately in container logs instead of waiting in a buffer.
- **`RUN`**: Executes a shell command *while building the image* and saves the result as a cached **layer**. `rm -rf /var/lib/apt/lists/*` cleans up temporary installer files to save space.
- **`devel` vs. `runtime`:** Use `runtime` (~1.5 GB) instead of `devel` (~4 GB) when you only run pre-built GPU code and don't need CUDA compilers (`nvcc`).

### 5. Reading an AI Dockerfile — Part 2 (PyTorch, Libraries & Metadata)
```dockerfile
RUN python -m pip install --no-cache-dir \
    torch==2.6.0+cu124 \
    torchvision==0.21.0+cu124 \
    torchaudio==2.6.0+cu124 \
    --index-url https://download.pytorch.org/whl/cu124

RUN python -m pip install --no-cache-dir \
    numpy pandas scikit-learn matplotlib jupyter \
    transformers datasets accelerate safetensors

WORKDIR /workspace
VOLUME ["/workspace", "/models"]
EXPOSE 8888
CMD ["python"]
```
- **Why two separate `RUN pip install` layers?** Putting the huge PyTorch install in its own layer *before* smaller, frequently changing packages means you can add a library like `flask` later and rebuild without re-downloading PyTorch — Docker reuses every cached layer above the first changed line.
- **`--no-cache-dir`:** Prevents `pip` from storing leftover installer files inside the image, keeping image size smaller.
- **`WORKDIR /workspace`:** Sets the default working folder inside the container (like `cd /workspace`).
- **`VOLUME ["/workspace", "/models"]`:** Marks folders meant to be mounted from the host machine so code and large models survive container restarts.
- **`EXPOSE 8888`:** Documents the port an app inside the container (like Jupyter) listens on.
- **`CMD ["python"]`:** The default command executed when the container starts if no custom command is provided.

### 6. Building & Running Containers (GPUs, Volumes & Ports)
1. **Build the image:**
   ```bash
   docker build -t ai-dev -f Dockerfile .
   ```
   - `-t ai-dev` names ("tags") the image `ai-dev`.
   - `-f Dockerfile` points to the Dockerfile; `.` is the build folder.
2. **Run a container:**
   ```bash
   docker run --rm -it --gpus all \
       -v $(pwd):/workspace \
       -v ~/models:/models \
       -p 8888:8888 \
       ai-dev python -c "import torch; print(f'PyTorch {torch.__version__}, CUDA: {torch.cuda.is_available()}')"
   ```
   - **`--rm`**: Auto-deletes the container when it finishes.
   - **`-it`**: Interactive terminal (connects keyboard and screen).
   - **`--gpus all`**: Passes host NVIDIA GPUs into the container (via the **NVIDIA Container Toolkit** on Linux). Drop this flag on CPU-only machines or Macs — PyTorch automatically falls back to CPU.
   - **`-v <host_path>:<container_path>` (Volume mount)**: Links a host folder into the container so files (like 14 GB models) survive after the container stops/is deleted. Without `-v`, anything downloaded inside the container disappears when it is removed.
   - **`-p 8888:8888` (Port mapping, `host:container`)**: Lets your host browser reach a server running inside the container (e.g., Jupyter Notebook).

### 7. Docker Compose & Everyday Commands
**Docker Compose** (`docker-compose.yml`) lets you define, connect, start, and stop multiple containers together (for example, your `ai-dev` Python/Jupyter container + a `qdrant` vector database for a RAG app).

- **What Docker Compose handles automatically:**
  - Starts all services together with `docker compose up -d` (`-d` = background) and stops them together with `docker compose down` (add `-v` only to also delete named volumes like `qdrant_data`).
  - Creates a shared private network so containers can talk to each other by **service name** (e.g., `QdrantClient(host="qdrant", port=6333)`).
  - Keeps all GPU settings, volume mounts, and port mappings documented in one shareable file.

#### Handy Everyday Docker Commands
| Command | What it does |
|---------|--------------|
| `docker ps` | List running containers |
| `docker images` | List images and their disk sizes |
| `docker logs -f <id>` | Follow live logs / `print()` output from a container |
| `docker exec -it <id> nvidia-smi` | Run a command (like checking GPU usage) inside a running container |
| `docker system prune -a` | Remove unused images to free up disk space |
| `docker cp <id>:/workspace/file ./file` | Copy a file out of a container to your host |
