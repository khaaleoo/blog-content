---
title: "Orchard: clean up the worktrees your coding agents leave behind"
slug: orchard-orca-worktree-cleanup-plugin
description: A free Orca plugin that finds every Git worktree on your machine, shows what each one costs in disk space, and removes the ones that are safe to remove.
date: 2026-12-23
status: published
tags: [orca, git, ai agents, developer tools]
cover: https://raw.githubusercontent.com/khaaleoo/blog-content/main/posts/orchard-orca-worktree-cleanup-plugin/cover.png
---

Running coding agents in parallel is great until you look at your disk. Every task gets its own checkout, every checkout grows its own `node_modules` and build output, and almost none of them clean up after themselves.

I built **Orchard** for that. It is an [Orca](https://github.com/stablyai/orca) plugin that lists your worktrees in one sidebar panel, tells you which ones are safe to delete, and deletes the ones you pick.

![Orchard: find and clean every Git worktree](./cover.png)

[**Get Orchard from the Orca plugin directory →**](https://orca.dev/plugins/khaaleoo/orca-orchard)

## The mess is bigger than the sidebar

Orca knows about the workspaces it created. Your disk holds more than that:

| What | Where it comes from |
| --- | --- |
| Orca workspaces | Tasks you finished and never reopened |
| External worktrees | `git worktree add`, run by you or by a script |
| Agent scratch | `.claude/worktrees/*`, `.codex/worktrees/*`, `.gsd-workspaces/*` |
| Missing folders | Git still registers them, the folder is long gone |
| Stray folders | Left in Orca's worktree folders, registered by no repository |

Orchard finds all five, across every Git project in Orca plus any extra repositories and folders you add. Each row shows its size, last activity and Git state.

## Safe by default

A cleanup tool is only useful if you trust it with the delete button. Orchard **keeps** an item, and will not even let you select it, when removing it could lose work:

- uncommitted or untracked changes;
- ignored files that are not build output, such as `.env`;
- commits that no remote branch has and the base branch does not contain;
- a locked worktree, or one with a process still running inside it;
- an agent that Orca reports as working or waiting for permission;
- anything Git cannot answer for.

An item is **suggested** for removal when it is already merged and has been idle for more than 7 days, or when its folder is simply missing.

```mermaid
flowchart TB
  A[Scan] --> B{Could removing<br/>lose work?}
  B -- yes --> K[Kept]
  B -- no --> C[You pick and confirm]
  C --> D{Check again<br/>right before removing}
  D -- changed --> K
  D -- still safe --> R[Removed]
```

That second check matters. If you, or an agent, started using a worktree after the scan, it stays.

## A warning before the disk fills up

Orchard shows disk usage in Orca's status bar and sends a desktop notification once a watched disk passes 80% (you can change the threshold, or turn it off). The notification says how much is free and how much Orchard can clean, so you hear about it before a build fails for lack of space.

## Docker too

If the `docker` CLI is installed, a second tab shows what Docker is holding. Orchard can prune the build cache and unused images. Volumes are listed with their size and **never deleted**, because they often hold databases.

## Install

In Orca, open **Settings → Plugins**, search for **Orchard** and choose **Install**. Or install it straight from the repository:

```sh
orca plugin install khaaleoo/orca-orchard
```

You need Orca **1.4.259** or newer. Then:

1. Open the **Orchard** panel in the right sidebar and let it scan.
2. Review the **Suggested** list.
3. Press **Select suggested**, then **Clean**, read the confirmation, and press **Clean now**.

## Before you approve it

Orchard asks for full access, because it has to run `git`, `du`, `lsof`, `docker` and the Trash command on your machine. That is a lot of trust to give a community plugin that Orca has not reviewed, so check it yourself:

- It makes **no network requests** and collects nothing.
- The source is [on GitHub](https://github.com/khaaleoo/orca-orchard), MIT licensed, with tests that set up each known way to lose work and check that the folder is kept.

A few limits to know: it only scans the local machine (not SSH, WSL or paired Orca servers), and on Windows stray folders are kept, although worktrees work.

## Try it

[Install Orchard](https://orca.dev/plugins/khaaleoo/orca-orchard), run one scan, and see how much space your finished tasks are still holding. If something is wrong or missing, [open an issue](https://github.com/khaaleoo/orca-orchard/issues). If it saves you some gigabytes, a star on the repo helps others find it.
