---
description: Add an idea or bug to docs/backlog.md as a numbered item in the right section
argument-hint: <idea or bug, in your own words>
---

Add this to the backlog: `$ARGUMENTS`

1. If the text is empty, ask the owner what to add and stop.
2. Read `docs/backlog.md` in the backlog queue worktree (step 5: set it up first). Pick the section it belongs to (Site & design, CV, Portfolio, Games, Dance, Music, Hobbies, Journal, Hosting & SEO…). If none fits, add a new numbered section at the end.
3. Add it as the next number in that section (e.g. after `3.4` comes `3.5`), written as one or two plain-language sentences. Start bugs with "Bug:". Keep the owner's meaning; don't add scope they didn't ask for.
4. If a similar item already exists, don't add a duplicate. Update that item instead and say so.
5. **Add it to the backlog queue, not a branch of its own** (the global rule "One rolling backlog pull request" in `~/.claude/CLAUDE.md`). In the Backlog session, work in the worktree `C:/Users/alber/development/KKira.github.io/.claude/worktrees/backlog-queue` on the branch `docs/backlog-queue`: `git -C C:/Users/alber/development/KKira.github.io fetch origin --prune`; if a pull request with head `docs/backlog-queue` is open (`gh pr list -R KKira/KKira.github.io --head docs/backlog-queue --state open --json number,headRefName,body`), bring the worktree up to `origin/docs/backlog-queue`; if none is open, start it fresh from `origin/master` (create the worktree if missing: `git -C C:/Users/alber/development/KKira.github.io worktree add --no-track -B docs/backlog-queue C:/Users/alber/development/KKira.github.io/.claude/worktrees/backlog-queue origin/master`; if it exists and `git log origin/master..docs/backlog-queue` is empty, `git switch --no-track -C docs/backlog-queue origin/master` there; if that log isn't empty, keep those commits). Edit `docs/backlog.md` there, commit with a message that names the item number (`Backlog N.M: <short>`), and `git push -u origin docs/backlog-queue`. Then open the queue pull request if there isn't one (`gh pr create -R KKira/KKira.github.io --base master --head docs/backlog-queue --title "Backlog: new items"`, body: "Docs only: new backlog items, nothing to test." and one `- N.M <one line>` per item), or check the open one's `headRefName` is `docs/backlog-queue` and add the item's line to its body (`gh pr edit <n> -R KKira/KKira.github.io --body-file <file>`). Turn off this standing session's auto-archive after it (global rules). In a design or item session, commit on that session's own branch instead.
6. Reply with the item exactly as added, its number, and the queue pull request link. Don't merge it: the next `/mp` in **avega.dev - Main live** folds it in with whatever ships, or `/mp backlog` on its own.

Note: the default branch is `master` today; it may be renamed `main` later. If `origin/master` doesn't exist, use `origin/main`.
