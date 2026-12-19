# My AI Engineering Path
<!-- Managed by the ai-engineering-from-scratch learning skills.
     Repo: https://github.com/rohitg00/ai-engineering-from-scratch -->

## Mission
Learning AI engineering to ship an AI product, change career, understand the AI I already use daily, and do research ("all of the above"). Build goal: an agent, a trained model, and a RAG product.

## Placement
- Date: 2026-12-14
- Score: 4/10 (Math & Statistics 1/2, Classical ML 2/2, Deep Learning 0/2, NLP & Transformers 0/2, Applied AI 1/2)
- Entry point: Phase 0 — Setup & Tooling (self-selected; learner chose to start from the beginning)
- Pace: ~10 h/week

## Study Preferences
- Create the class-style notes file (`P<phase>L<lesson>-<slug>.md`) as soon as a lesson starts and update it continuously after each section silently (no need to announce each update), so nothing is lost if the chat is cleared.
- Never include example answer letters like `(e.g., D, B)` in warm-up or quiz prompts.
- Keep explanations simple, beginner-level, step-by-step, with runnable code and print lines.
- After every lesson, offer to commit and push updated files to GitHub, but always ask for confirmation before pushing.

## Path
| Phase | Name | Status | Est. hours |
|-------|------|--------|------------|
| 0 | Setup & Tooling | Do | 14 |
| 1 | Math Foundations | Do | 23 |
| 2 | ML Fundamentals | Do | 21 |
| 3 | Deep Learning Core | Do | 15 |
| 4 | Computer Vision | Do | 27 |
| 5 | NLP — Foundations to Advanced | Do | 30 |
| 6 | Speech & Audio | Do | 18 |
| 7 | Transformers Deep Dive | Do | 14 |
| 8 | Generative AI | Do | 14 |
| 9 | Reinforcement Learning | Do | 13 |
| 10 | LLMs from Scratch | Do | 26 |
| 11 | LLM Engineering | Do | 17 |
| 12 | Multimodal AI | Do | 65 |
| 13 | Tools & Protocols | Do | 24.5 |
| 14 | Agent Engineering | Do | 42 |
| 15 | Autonomous Systems | Do | 20 |
| 16 | Multi-Agent & Swarms | Do | 28 |
| 17 | Infrastructure & Production | Do | 32 |
| 18 | Ethics, Safety & Alignment | Do | 31 |
| 19 | Capstone Projects | Do | 620 |

Total (Do): ~1094.5 hours

## Progress log
| Date | Lesson | Quiz | Note |
|------|--------|------|------|
| 2026-12-14 | 00-setup-and-tooling/01-dev-environment | 3/3 | Slipped on a dot-product sum (11 vs 14) but caught it; got compiled vs interpreted (Rust recompile) right. Wants simple, beginner-level explanations and class-style notes. |
| 2026-12-14 | 00-setup-and-tooling/02-git-and-collaboration | 3/3 | Did git init, commit, branch, merge, .gitignore and pushed ai-studies to GitHub (Nife-hub/ai-studies). Weak on predicting what branch switching does to files (said "I don't know"); fine once shown. Prefers doing steps hands-on. |
| 2026-12-15 | 00-setup-and-tooling/03-gpu-setup-and-cloud | 3/3 | Ran the benchmark on Colab (CPU 1.992s, GPU 0.088s, 23x). Asked good questions on how time.time() subtraction works and why synchronize() is called twice; thought synchronize was about data loading (it's about waiting for async GPU work). Needs runnable code with print lines, step-by-step beginner explanations. |
| 2026-12-18 | 00-setup-and-tooling/04-apis-and-keys | 3/3 | Identified that the SDK automates the endpoint URL and JSON serialization (also covered automatic env-var key lookup, headers, and response parsing). Scored 3/3 on post-quiz (.env/.gitignore, x-api-key header, HTTP 429 rate limits). |
| 2026-12-18 | 00-setup-and-tooling/05-jupyter-notebooks | 3/3 | Nailed kernel state persistence when a cell is edited without re-running; initially unsure on `%timeit` vs `%%time` for slow training runs and framed notebook vs script as simple vs large before refining to exploratory vs automated/production. Scored 3/3 on post-quiz. |
| 2026-12-18 | 00-setup-and-tooling/06-python-environments | 2/3 | Understood unactivated `.venv` fallback to system Python; needed walkthrough on why `pyproject.toml`/`uv.lock` go in Git (not `.gitignore`), why `pip` breaks `conda`'s solver, and plain-English definitions of PyTorch/CUDA. Missed Q3 on `'CUDA not available'` (picked GPU too old instead of CUDA build/driver mismatch). |
| 2026-12-19 | 00-setup-and-tooling/07-docker-for-ai | 2/3 | Resumed from Dockerfile Part 2; nailed layer caching, volume persistence, and Docker Compose benefits. Missed Q2 on NVIDIA Container Toolkit (picked installing CUDA drivers inside the container instead of exposing host GPUs via `--gpus` while sharing the host driver). |

## Review queue
- `00-setup-and-tooling/06-python-environments` — Diagnosing `'CUDA not available'` (PyTorch CUDA build vs. GPU driver version mismatch)
- `00-setup-and-tooling/07-docker-for-ai` — NVIDIA Container Toolkit (exposes host GPUs via `--gpus` and shares the host GPU driver; does not install drivers inside the container)
