# Notes: P0L2 (Phase 0, Lesson 2): Git & Collaboration

Date started: 2026-12-14

**Goal:** use git to save snapshots of my work, undo mistakes, back up to GitHub, and try experiments without breaking anything.

### Why git?
- I'll write hundreds of files across 20 phases. Without version control, a bad edit can't be undone.
- Git keeps a **history of snapshots** I can go back to.
- Git = the tool. GitHub = where the code is stored online.

### The four places my work lives
```
Working Directory --git add--> Staging Area --git commit--> Local Repo --git push--> Remote (GitHub)
```
| Place | Plain meaning |
|---|---|
| Working directory | The files I'm editing right now |
| Staging area | A "box" where I choose which changes go into the next snapshot |
| Local repo | My saved history of snapshots, on my machine |
| Remote | A backup copy online (GitHub) |

- `git add` = put changes in the box. `git commit` = seal the box (take the snapshot). `git push` = upload to GitHub.
- `git fetch` / `git pull` bring changes down from the remote.
- Three habits: **commit often**, **push to back up**, **branch for experiments**.

### Why a staging area? (my "I don't know" answer, explained)
- It's like packing a box before posting: I pick what goes in, then seal it.
- Example: I fix a bug in `agent.py` and also scribble unrelated thoughts in `notes.txt`. I can run `git add agent.py` and commit only the bug fix. Each commit then holds **one clean idea**, so history is easy to read and undo.
- Without staging, every commit would grab everything I changed, and history would be a mess.

### Key terms
| Term | What people say | What it means |
|---|---|---|
| Commit | "Saving" | A snapshot of the whole project at one moment |
| Branch | "A copy" | A separate line of work; a pointer to a commit that moves forward as I work |
| Merge | "Combining code" | Bring one branch's changes into another |
| Remote | "The cloud" | A copy of the repo hosted elsewhere (GitHub, GitLab) |

### Setting up my git identity
Every commit is labelled with who made it, so git needs my name and email.
```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
git config --global --list        # check it
```
- `--global` = applies to every project on this machine.
- Use the same email as my GitHub account so commits link to my profile.
- Before this lesson, my machine had no `~/.gitconfig` (identity not set).

### The daily workflow (practised in ~/ai-studies)
```bash
cd ~/ai-studies
git init                         # turn the folder into a repo (creates hidden .git folder)
git status                       # what does git see? (run this the most)
git add file1 file2              # put chosen files in the staging area
git commit -m "message"          # seal the box = take the snapshot
git log --oneline                # short history: short ID + message
```
- After `git init`, my files showed as **Untracked files**: git sees them but isn't saving them.
- After `git add`: files appear under **Changes to be committed** (`new file:`). Word for this: **staged**. They are in the box but NOT saved in history yet.
- After `git commit`: staged files are saved. `git status` no longer lists them. `git log --oneline` shows e.g. `a1b2c3d Add study notes and Rust hello world`. The short ID names that snapshot.
- I didn't `git add` the compiled `hello` file (4.5 MB binary). Build output can be rebuilt from `hello.rs`, so it doesn't belong in history. A `.gitignore` can exclude files like this automatically (coming up).
- "Tracked" = git already knows the file. "Staged" = in the box for the next commit. "Committed" = saved in history.

### Branching (practised with an experiment branch)
```bash
git checkout -b experiment/rust-notes   # create a branch and switch to it
# ...edit, git add, git commit...
git checkout main                       # switch back
git merge experiment/rust-notes         # bring the branch's changes into main
git branch                              # list branches (* = current)
```
- Each branch is its own line of history. A commit made on a branch exists ONLY on that branch.
- Switching branches rewinds/forwards my files to match that branch. So after `git checkout main`, the experiment's change is **not** in the file; switching back to the experiment brings it **back**.
- Analogy: two desks with a copy of my notes. Scribbling on desk 2 leaves desk 1 (main) untouched. **Merge** = carrying the scribbles over to desk 1.
- If `main` has no new commits of its own, the merge is a **fast-forward**: main just moves forward to catch up.

### Renaming a branch (master to main)
```bash
git branch -m master main                          # -m = move (rename)
git config --global init.defaultBranch main        # make new repos start on main
```
- My repo started on `master` (git's old default). I renamed it to `main`.

### .gitignore
- A file named `.gitignore` lists what git should ignore automatically (build output, huge files).
- `*` is a wildcard: `*.pt` matches `model.pt` but NOT `model.txt`.
```
# compiled programs
hello

# model checkpoints (can be gigabytes)
*.pt
*.pth
*.safetensors
```

### Remotes and GitHub (pushing ai-studies)
1. On github.com: **+** then **New repository**, name `ai-studies`. Leave README, .gitignore and license **unticked** (repo must start empty). Public = visible to all; Private = only me. Commits carry my email, so Private is safer if I don't want it exposed.
2. In `~/ai-studies`:
```bash
git remote add origin https://github.com/YOUR-USERNAME/ai-studies.git   # name the GitHub copy "origin"
git remote -v                                                          # check it
git push -u origin main                                                # upload main; -u remembers the link
```
- After that, plain `git push` works.
- GitHub doesn't accept my account password for HTTPS pushes. Use a **personal access token** (GitHub, Settings, Developer settings, Personal access tokens). Treat it like a password and never paste it in chat or commit it.
- `git push -u origin main` uploads **only `main`**. Other local branches (like `experiment/rust-notes`) are NOT uploaded unless I push them by name: `git push origin experiment/rust-notes`.

### Still to do in this lesson
- [x] Set identity and check with `git config --global --list` (done: user.name and user.email set and verified)
- [x] Daily workflow: `git status`, `git add`, `git commit -m "..."` (done in ~/ai-studies; `git push` comes later when I have a GitHub remote)
- [x] `git push` (done: https://github.com/Nife-hub/ai-studies, branch main tracks origin/main)
- [x] Branching: `git checkout -b`, `git merge`
- [x] Renamed master to main
- [x] `.gitignore` for model checkpoints (created, `hello` and checkpoints ignored)
- [x] `git log --oneline`
- [x] Lesson quiz: **3/3**

### Quiz recap
- Daily workflow order: `git add`, then `git commit`, then `git push`.
- `git checkout -b <name>` creates a new branch AND switches to it.
- Put `.pt`, `.pth`, `.safetensors` in `.gitignore`: model checkpoints are gigabytes, git isn't built for big binaries, and they can be re-generated. (Git CAN track binaries; they're just too large.)

### Plain `git push`: which branch?
- It pushes **the branch I'm currently on**, to its upstream. The `-u` link is **per branch**.
- On `main` (linked with `-u`): `git push` works.
- On `experiment/rust-notes` (pushed without `-u`): `git push` errors with "no upstream branch". Fix: `git push -u origin experiment/rust-notes` the first time.
- `git branch -vv` shows my branches and what each tracks.

### `git add .` vs `git add -A`
- Both stage new, modified and deleted files. Difference is **scope**: `git add .` = current folder and below; `git add -A` = the whole repo from anywhere.
- Run from the top of the repo (`~/ai-studies`), they do the same thing.
- (Before git 2.0, `git add .` missed deleted files. No longer true.)
- Both stage EVERYTHING, including secrets (`.env`, API keys) or huge files. Use `.gitignore` and run `git status` before committing to see what's in the box.
