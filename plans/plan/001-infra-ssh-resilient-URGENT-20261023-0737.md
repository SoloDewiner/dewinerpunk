# URGENT — reach servers through `rjob`, not long ssh sessions

Group: infra · created 2026-10-23 from the owner's order in the classmate session · **do this before new feature work**

## Why
The path from his Mac to `main` is a local proxy (xray, ports 19080/19090…) that restarts, switches hop or drops a node from time to time, so every TCP session through it dies for 1 s to 30 min. The SERVER is not blocking us (sshd MaxStartups 200:20:800, fail2ban jail clean, our traffic arrives from the server's own address). What hurts is a long ssh session dying mid-work and every agent then opening fresh handshakes. We never connect to a server directly (the ISP would block its IP), only through those proxies.

## The new way (global rule 2-1-9, full method in `~/.claude-rules/ssh-resilient.md`)
- **Short contact, long work on the server.** Anything over ~10 s runs DETACHED on the server and you check back:
  `~/.claude/bin/rjob run NAME 'cmd'` · `rjob st NAME` · `rjob tail NAME` · `rjob wait NAME [maxsec]` (exit = job rc) · `rjob sh 'short cmd'`
- **Files move with `rjob put SRC DEST [rsync opts]` / `rjob get`**: resumable rsync (`--partial --inplace`), retried after every cut. No bare `scp`, no long `ssh cat`.
- **`rjob` owns the master check, the single opener (local lock) and the bounded jittered retries** (5,10,20,40,60 s, 10 tries, link errors only). Do not write your own `until ssh … sleep` loop; do not open a connection per poll.
- **A link gap is never a reason to drop, shrink or park a task.** Do unaffected work, retry via `rjob`, carry on. A 255 is never a test result.

## What to do in THIS repo
1. Read `~/.claude-rules/ssh-resilient.md` (short).
2. `grep -rnE "\bssh\b|rsync|scp|ControlPath" .` over every deploy / build / test / check / backup / publish / file-transfer script, Makefile and CI helper. Convert each to `rjob` (reference: classmate `scripts/servercheck`, `scripts/serverbuild`, `deploy/deploy.sh`, `scripts/publish-apk`): remote work becomes a detached `rjob run`, transfers become `rjob put|get`, short remote commands `rjob sh`.
3. Remove any private ssh options, own ControlPath, own retry loop; the `main` alias is the only door.
4. Run each converted script once end to end and confirm output, not just a start (global 2-1-1).
5. Note the change in this repo's `CLAUDE.md` (one line) and `learnings/` if it has one. Nothing to convert → say so in the wrap-up and delete this file (moved to `history/` if the repo keeps one).

## Done when
Every script in this repo that talks to a server goes through `rjob`, was run once, and a dropped link costs a retry, never a failed run.

## Verbatim (2026-10-23, classmate session, translated gist; originals in classmate plans)
He asked for this file in every repo of the brand so agents there adopt the new method at once and update their deploy / test / build / file-transfer scripts. Direct connection to a server is never allowed; only through the local proxies (or the phone's). Link gaps are temporary (1 s to 30 min) and must never make an agent abandon its tasks.
