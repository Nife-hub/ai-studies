# Notes: P0L5 (Phase 0, Lesson 5): Jupyter Notebooks

Date: 2026-12-18

**Goal:** understand how Jupyter notebooks and kernels work, use essential shortcuts and magic commands, avoid common notebook traps, and know when to use a notebook vs. a Python script.

### What a Jupyter Notebook is
A notebook (`.ipynb` file, stored as JSON under the hood) is an interactive document made of a vertical list of **cells**. It lets you run code in small pieces, inspect tables and charts right underneath the code, and write formatted notes alongside your experiments.

Two types of cells:
- **Code cell:** runs Python and shows output directly underneath.
- **Markdown cell:** displays formatted text, headings, tables, and math (`$E = mc^2$`).

### How the Kernel works
- The **kernel** is a separate Python process running in the background.
- Every cell in a notebook shares the **same kernel**, so variables and imports stay in memory between cells.
- **Important:** Editing a cell only changes the text on screen — the kernel's memory only updates when you **run** that cell.
- The kernel runs cells in whatever order you click them, not necessarily top to bottom.

### Ways to run notebooks (all use the same `.ipynb` format)
- **JupyterLab** (`pip install jupyterlab` → `jupyter lab`): full browser workspace with tabs, file browser, and terminal.
- **Jupyter Notebook** (`pip install notebook` → `jupyter notebook`): simpler, one notebook at a time.
- **VS Code** (with the "Jupyter" extension): run notebooks inside your code editor.
- **Google Colab** (`colab.research.google.com`): free cloud notebooks with pre-installed libraries (`numpy`, `pandas`, `matplotlib`, `torch`) and a free GPU. Files don't persist after a session times out (~90 min idle), so save to Google Drive or download.

### Essential keyboard shortcuts
Two modes: press `Escape` for **Command mode** (managing cells), `Enter` for **Edit mode** (typing inside a cell).

- `Shift + Enter` — run the current cell and move to the next one
- `A` / `B` (Command mode) — insert a new cell **A**bove / **B**elow
- `M` / `Y` (Command mode) — convert cell to **M**arkdown / code (**Y**)
- `DD` (Command mode) — delete the current cell
- `Tab` / `Shift + Tab` (Edit mode) — autocomplete / show function signature

### Magic commands (`%` = line magic, `%%` = cell magic)
Jupyter-specific shortcuts (not standard Python):
- `%timeit <code >` — runs fast code **many times** and prints the average time. Use for micro-benchmarks (never for slow training runs!).
- `%%time` — runs the whole cell **once** and prints total wall time. Use for slow operations like model training.
- `%matplotlib inline` — renders `matplotlib` plots directly inside the notebook.
- `!pip install <package>` — `!` runs a terminal/shell command from inside a cell.
- `%env <VAR>` — checks an environment variable.

### Rich inline output
Notebooks automatically display the **last expression** in a cell (no `print()` needed):
- Putting a `pandas` DataFrame (`df`) on the last line renders a clean HTML table.
- Calling `plt.show()` renders charts right below the cell.

### Notebooks vs. Scripts: "Explore in notebooks, ship in scripts"
| Use Notebooks (`.ipynb`) for | Use Python Scripts (`.py`) for |
|---|---|
| Exploring datasets & plotting charts | Production apps, APIs, and agents |
| Prototyping models & quick experiments | Scheduled jobs & training pipelines |
| Explaining work & tutorials | Reusable functions & libraries |

Common workflow: explore and prototype in a notebook → move working code into `.py` files → `import` those `.py` files back into the notebook.

### The 3 common notebook traps (and how to fix them)
1. **Out-of-order execution:** running Cell 5 before Cell 2 works for you, then breaks when someone runs top-to-bottom.
   - *Fix:* Run **Kernel → Restart & Run All** before saving or sharing.
2. **Hidden state (ghost variables):** deleting a cell does **not** delete the variables it already put in kernel memory.
   - *Fix:* Restart the kernel regularly.
3. **Memory leaks:** loading big datasets/models across cells fills up RAM because old variables stay in memory.
   - *Fix:* `del variable_name` + `gc.collect()`, or restart the kernel.

### Status: Completed (2026-12-18) — Quiz: 3/3
