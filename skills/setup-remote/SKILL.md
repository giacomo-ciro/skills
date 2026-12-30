---
name: setup-remote
description: Bootstrap or repair one or more remote Linux SSH hosts, or the local Mac, by following the setup guide in the private `giacomo-ciro/workstation` README. Covers SSH, CLI tools, shell, Git + GitHub auth, dotfiles, optional services, and agent skills. Use when setting up a new remote workstation/server or Mac, or bringing a partially configured one up to date.
---

# Setup Remote

The README of `giacomo-ciro/workstation` (private) is the single source of truth. Read it in full, then follow its Setup section for the hosts the user named.

1. If `~/repos/workstation` exists locally, run `git -C ~/repos/workstation pull --ff-only` and read `~/repos/workstation/README.md`. If the pull fails, tell the user the copy may be stale.
2. Otherwise run `gh api repos/giacomo-ciro/workstation/contents/README.md -H "Accept: application/vnd.github.raw"`.
3. If `gh` is missing or unauthenticated, install it, have the user complete `gh auth login`, and repeat step 2.

Never work from memory or copy setup steps into this skill; change the README instead.
