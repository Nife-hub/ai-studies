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

### Still to do in this lesson
- [x] Set identity and check with `git config --global --list` (done: user.name and user.email set and verified)
- [ ] Daily workflow: `git status`, `git add`, `git commit -m "..."`, `git push`
- [ ] Branching: `git checkout -b`, `git merge`
- [ ] `.gitignore` for model checkpoints
- [ ] `git log --oneline`
- [ ] Lesson quiz
