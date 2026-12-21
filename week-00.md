# Week 0 – Setup
## 2026-12-15 (Tue) – Week 0, Step 0
Studied: Made my 6-month plan; set up this repo
Key idea in my own words: A daily log makes learning visible and gives me material for my newsletter.
Code: this repo
Stuck on / question: -
SQL/DSA: -
# Week 0 – Setup (15–20 Dec 2026)
## 2026-12-16 (Wed) – Week 0, Step 0
Studied: Learn Git Branching – Introduction Sequence (levels 1–4: commits, branching, merging, rebase)
Key idea in my own words: Branches are just pointers to commits. Merge joins two histories with a merge commit (or just moves the pointer if a fast-forward is possible). Rebase rewrites history by copying my commits on top of another branch, giving a cleaner, straight line of history.
Commands learned:
- `git switch <branch> – move to another branch
- `git switch -c <branch> – create a new branch and switch to it
- `git merge X – bring X's changes into the current branch
- `git merge --no-ff X – force a merge commit even when a fast-forward is possible
- `git rebase X – copy my branch's commits on top of X's latest commit (new hashes, new parent)
Rule to remember: never rebase commits that are already pushed to a shared branch – it rewrites history others depend on.
- Code: -
- Stuck on / question: When should a team prefer merge over rebase?
- SQL/DSA: -
