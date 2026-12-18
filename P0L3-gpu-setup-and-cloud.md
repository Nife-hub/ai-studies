# Notes: P0L3 (Phase 0, Lesson 3): GPU Setup & Cloud

Date: 2026-12-15

**Goal:** know how to get a GPU for training, and measure how much faster it is than a CPU.

### Why a GPU?
- CPU = a few smart workers. GPU = thousands of simple workers doing maths at the same time.
- Neural networks are mostly matrix multiplication, so GPUs train much faster.
- Phases 1-3 run fine on CPU. From Phase 4 onward a GPU is needed.

### Three options
| Option | Cost | Best for |
|---|---|---|
| Local NVIDIA GPU | $0 if owned | Regular use |
| Google Colab (T4) | Free | Quick experiments (my choice, no local GPU) |
| Cloud GPU (Lambda, RunPod, Vast.ai) | $0.20-2/hr | Serious training |

### Key terms
- **CUDA**: NVIDIA's platform for running code on the GPU.
- **VRAM**: the GPU's own memory. It limits model size.
- **fp16**: 2 bytes per number. Rule of thumb: parameters ≈ VRAM bytes / 2 (24 GB -> 12 billion, minus a margin).
- `nvidia-smi`: shows the GPU and its status.

### Timing code
- `start = time.time()` saves the clock before. `time.time() - start` reads the clock again after. The difference is the seconds taken.
-  start is a saved copy of the clock from before. It never changes.                                                                                           
- time.time() on the last line is a fresh reading of the clock from after.
- `.to("cuda")` copies data into GPU memory.
- GPU work runs in the background (asynchronous). `torch.cuda.synchronize()` waits for it to finish.
  - Before `start`: so copying isn't included in the timing.
  - After the maths: so the clock stops only when the GPU is truly done.
- CPU code needs no synchronize because Python waits for each CPU line to finish.

### My result (Colab T4)
CPU 1.992s, GPU 0.088s, speedup 23x.

### Quiz: 3/3
