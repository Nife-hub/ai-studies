# Notes: P0L6 (Phase 0, Lesson 6): Python Environments

Date: 2026-12-18

**Goal:** create isolated virtual environments (`uv`, `venv`, `conda`), manage dependencies with `pyproject.toml` and lockfiles, avoid common environment pitfalls, and use a per-project/per-phase environment strategy.

### 1. The Problem: Dependency Hell
Imagine you are building two projects on the same machine:
- **Project A** (a trained model) needs `torch 2.4` (built for CUDA 12.4).
- **Project B** (an older model or RAG pipeline) needs `torch 2.1` (built for CUDA 11.8).

If you install packages **globally** (into your computer's single system Python), only **one** version of `torch` can exist at a time:
- Upgrading to `torch 2.4` overwrites `2.1` and breaks Project B.
- Downgrading to `torch 2.1` overwrites `2.4` and breaks Project A.

This is **dependency hell**, and it happens constantly in AI because frameworks (`torch`, `tensorflow`, `jax`) ship specific CUDA bindings and libraries pin specific versions.

### 2. The Core Concept: Virtual Environments
A **virtual environment** (often called a **venv**, stored in a folder like `.venv/`) is a **private, isolated folder** inside your project that contains:
1. Its own copy/link to a Python interpreter
2. Its own `site-packages` folder of installed libraries

When you **activate** a virtual environment, your terminal temporarily points `python` and `pip` to that project's `.venv/` instead of your system Python.
- Project A's `.venv/` has `torch 2.4` and `transformers 4.44`.
- Project B's `.venv/` has `torch 2.1` and `diffusers 0.28`.
- Neither project can see or break the other's packages.

### 3. Three Ways to Create Virtual Environments

#### Option 1: `uv` (Recommended — fastest, all-in-one)
`uv` is 10–100x faster than `pip` and manages virtual environments, Python versions, and packages in one tool.
```bash
# Install uv (if not already installed)
curl -LsSf https://astral.sh/uv/install.sh | sh

# Create & activate a virtual environment
uv venv
source .venv/bin/activate     # Linux/macOS
# .venv\Scripts\activate      # Windows

# Install packages into the active venv
uv pip install torch numpy

# Or start a full project with pyproject.toml + lockfile in one go
uv init my-ai-project
cd my-ai-project
uv add torch numpy matplotlib
```

#### Option 2: `venv` (Built-in to Python)
Works everywhere Python is installed — no extra tools needed, just slower than `uv`.
```bash
python3 -m venv .venv
source .venv/bin/activate     # Linux/macOS
pip install torch numpy
```

#### Option 3: `conda` (For non-Python / CUDA / C libraries)
Use `conda` (prefer lightweight **Miniconda**, not full Anaconda) when you need:
- A specific CUDA toolkit or cuDNN version without installing it system-wide
- A shared compute cluster where you don't have system install permissions
- A library whose docs specifically say "use conda"

```bash
conda create -n myproject python=3.12
conda activate myproject
conda install pytorch torchvision torchaudio pytorch-cuda=12.4 -c pytorch -c nvidia
```
> **Rule:** Never mix `pip` and `conda` in the same environment if you can avoid it. `pip` bypasses `conda`'s dependency solver, so `conda` loses track of what is installed. If a package is pip-only, install **all `conda` packages first**, then `pip` packages last.

### 4. How to Verify You're Inside Your Virtual Environment
- Your terminal prompt usually shows `(.venv)` at the start.
- Run `which python` (or `where python` on Windows) — it should point to `.venv/bin/python`, **not** `/usr/bin/python`.
- In Python, `import sys; print(sys.executable)` prints the exact Python binary running your code.

### 5. `pyproject.toml` and Lockfiles (Reproducibility)

#### `pyproject.toml`
The modern standard configuration file for a Python project (replaces `setup.py`, `setup.cfg`, and `requirements.txt`).
```toml
[project]
name = "ai-engineering-from-scratch"
version = "0.1.0"
requires-python = ">=3.11"
dependencies = [
    "numpy>=1.26",
    "matplotlib>=3.8",
    "jupyter>=1.0",
    "scikit-learn>=1.4",
]

[project.optional-dependencies]
torch = ["torch>=2.3", "torchvision>=0.18"]
llm = ["anthropic>=0.39", "openai>=1.50"]
```
Optional groups let you install only what you need:
```bash
uv pip install -e ".[torch]"      # base + PyTorch
uv pip install -e ".[llm]"        # base + LLM SDKs
uv pip install -e ".[torch,llm]"  # everything
```

#### Lockfiles & Transitive Dependencies
- A **transitive dependency** is a dependency of a dependency (e.g., you install `A`, `A` needs `B`, `B` needs `C` → `C` is a transitive dependency).
- `pyproject.toml` usually says loose ranges like `numpy>=1.26`. Six months later, `numpy 2.5` might release and break your code.
- A **lockfile** (`uv.lock` or `requirements.lock`) pins **every** package — including transitive dependencies — to its **exact** version (e.g., `numpy==2.1.3`), so anyone cloning your repo gets the exact same setup.
```bash
# uv generates uv.lock automatically when using uv add
uv add numpy

# Or compile a lockfile explicitly
uv pip compile pyproject.toml -o requirements.lock
uv pip install -r requirements.lock
```

#### What goes in Git?
- **DO commit:** `pyproject.toml` and your lockfile (`uv.lock` / `requirements.lock`).
- **NEVER commit:** `.venv/` (200 MB–2 GB, tied to your OS/machine). Add `.venv/` to `.gitignore`.

### 6. Per-Phase / Per-Project Strategy
Don't put every AI project into one giant `.venv/`. Keep environments separate and lightweight:
- **Lightweight base `.venv/`**: math & classical ML (`numpy`, `matplotlib`, `scikit-learn`, `jupyter`)
- **PyTorch `.venv/`**: deep learning, CNNs, transformers (`torch`, `torchvision`)
- **LLM / Agent `.venv/`**: API SDKs (`anthropic`, `openai`) — no heavy 2 GB PyTorch needed!

### 7. The 5 Common Environment Mistakes (and Fixes)
1. **Installing globally:** running `pip install` without activating `.venv` installs into system Python.
   - *Fix:* Activate first (`source .venv/bin/activate`) and verify with `which python` (should show `.venv/bin/python`).
2. **Mixing `pip` and `conda`:** `pip` bypasses `conda`'s solver, causing dependency conflicts.
   - *Fix:* Stick to `conda` in a `conda` env (or install all `conda` packages first, `pip` last).
3. **Forgetting to activate:** running `python train.py` in a fresh terminal uses system Python and fails with `ModuleNotFoundError`.
   - *Fix:* Look for `(.venv)` in your shell prompt, or run `source .venv/bin/activate`.
4. **Committing `.venv/` to Git:** `.venv/` is 200 MB–2 GB and not portable across machines.
   - *Fix:* Put `.venv/` in `.gitignore`, and commit `pyproject.toml` + your lockfile (`uv.lock`) instead.
5. **CUDA version mismatch:** PyTorch reports `CUDA not available` even when you have an NVIDIA GPU.
   - *Fix:* Compare your GPU driver's CUDA version (`nvidia-smi`) against PyTorch's CUDA build (`python -c "import torch; print(torch.version.cuda)"`). **PyTorch's CUDA version must be `<=` your driver's CUDA version.**

### 8. Plain-English Glossary (Tools & Libraries Mentioned)
- **PyTorch (`torch`)**: A popular Python library for building and training neural networks / AI models. Heavy (~2 GB) because it bundles GPU math code. (`torchvision` is its add-on for images.)
- **NumPy (`numpy`)**: Fast Python math for arrays and matrices (tables of numbers).
- **Matplotlib (`matplotlib`)**: Python library for plotting charts and graphs.
- **Scikit-learn (`scikit-learn`)**: Python library for classical machine learning (regression, decision trees, etc.).
- **Anthropic / OpenAI SDKs (`anthropic`, `openai`)**: Lightweight libraries for calling Claude / ChatGPT APIs over the internet (no local GPU needed).
- **CUDA**: NVIDIA's software layer that lets Python libraries like PyTorch run fast math on an NVIDIA GPU.
- **GPU Driver**: System software controlling your NVIDIA GPU. Checked with `nvidia-smi`. Think of it like your phone's OS — PyTorch (the app) cannot require a newer CUDA version than your driver (the OS) supports.

### Status: Completed (2026-12-18) — Quiz: 2/3
