# Notes: P0L1 (Phase 0, Lesson 1)

Class notes for the AI Engineering from Scratch course. One file per lesson, named `P<phase>L<lesson>-<topic>.md`.

---

## Phase 0, Lesson 1: Dev Environment (2026-12-14)

**Goal:** set up my tools once, properly, so no later lesson turns into a fight with tooling.

### The 4-layer stack (install bottom-up; each layer depends on the one below)
1. **System foundation:** OS, shell, git, editor, GPU drivers
2. **Package managers:** uv (Python), pnpm (Node), cargo (Rust)
3. **Language runtimes:** Python 3.11+, Node 20+, Rust
4. **AI/ML libraries:** PyTorch, transformers, etc.

### Virtual environments (venv)
- A venv keeps a project's packages **separate** from the system Python and from other projects.
- Benefits: installs and upgrades can't break system tools; I can delete the venv without touching anything else.
- `uv python install 3.12` **pins the Python version**. Newest Python (mine is 3.14) can be too new for ML libraries, which may not have wheels for it yet. 3.12 is the safe choice.
- After `source .venv/bin/activate`, `which python` prints a **path** inside the venv (`.../.venv/bin/python`), not a version. `python --version` prints the version.
- My venv lives at `~/.venv`. Activate with: `source ~/.venv/bin/activate`

### Commands from the lesson
```bash
curl -LsSf https://astral.sh/uv/install.sh | sh   # install uv
uv python install 3.12                             # get Python 3.12
uv venv                                            # create .venv
source .venv/bin/activate                          # activate it
uv pip install numpy matplotlib jupyter            # install packages into the venv
```
Rust: `curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh`, then `rustc --version` and `cargo --version`.
In an already-open terminal after installing Rust: `. "$HOME/.cargo/env"`

### Verify snippet
```python
import sys, numpy as np
print(sys.version)
a = np.array([1, 2, 3])
print(np.dot(a, a))   # 14
```
- **Dot product** = multiply matching positions, then add. `[1,2,3]·[1,2,3]` = 1×1 + 2×2 + 3×3 = 1 + 4 + 9 = **14**.
- (My slip: I added 1+4+6 and got 11. Third term is 3×3 = 9, not 6.)

### Why Python for ML when Rust is faster?
- In ML code, Python mostly **gives orders**. The heavy number-crunching runs in fast compiled code (C, C++, CUDA, Rust) inside libraries like NumPy and PyTorch.
- So Python's slowness barely matters; its job is to be easy to read and write.
- Almost every ML paper and library has a Python version first.
- Rust is used where the surrounding code itself must be fast: inference servers, tokenizers, production systems.

### Why use `uv venv`? (summary)
- Isolation from the system Python, disposable (delete it, nothing else breaks), and a pinned Python version.

### Rust basics (first program)
```rust
fn main() {
    println!("Hello from Rust");
}
```
- `fn` = function. `main` = the special function Rust runs first.
- `println!` = print text plus a new line. The `!` means it's a macro (built-in helper).
- `;` ends a statement.
- Save as `hello.rs`, then: `rustc hello.rs` (compiles, prints nothing) and `./hello` (runs, prints "Hello from Rust").

### Compiled vs interpreted
- Processors only understand **machine code**. A **compiler** (`rustc`) translates my source file into machine code once, up front. Like translating a whole recipe before cooking.
- The compiled program (`hello`) is a separate file. It runs very fast, and the compiler checks for certain bugs before building.
- **If I edit `hello.rs`, I must recompile.** Running `./hello` again without recompiling runs the OLD version.
- `cargo run` compiles and runs in one command (used in later lessons).
- **Python is interpreted:** `python hello.py` reads and runs the file directly, no build step. Slower, but quicker to try things.

| | Python | Rust |
|---|---|---|
| Run it | `python hello.py` | `rustc hello.rs` then `./hello` |
| Speed | slower | very fast |

### My machine (checked 2026-12-14)
| Tool | Status |
|---|---|
| Linux x86_64, git 2.53 | OK |
| System Python 3.14.4 | OK (but too new for ML, so I use the 3.12 venv) |
| Venv Python 3.12.16 + NumPy 2.5.5 | OK, at `~/.venv` |
| Node v22 | OK |
| uv 0.13.15 | OK |
| Rust 1.100.1 (rustc + cargo) | OK |
| Julia | Optional, not installed |
| NVIDIA GPU | None found, so CPU only (fine for most lessons) |

### Still to do in this lesson
- [x] Rust "hello world" (done, worked first time)
- [x] Lesson quiz: **3/3**

### Quiz recap
- Install order is bottom-up: system foundation, then package managers, then language runtimes, then AI libraries.
- `uv` = ultra-fast Python package installer/resolver (written in Rust, replaces pip, 10-100x faster).
- Check PyTorch GPU access: `import torch; print(torch.cuda.is_available())`. On Apple Silicon use `torch.backends.mps.is_available()`. On my machine it should be `False` (no NVIDIA GPU, CPU only).
Rust is compiled.
