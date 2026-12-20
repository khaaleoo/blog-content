# blog-content

Source of truth for the posts on Leo's blog. Every post is a markdown file; the site reads this repo at build time.

```
posts/<slug>/index.md   one post, plus any images it uses next to it
series.json             title, description and colour for each series
```

## Post format

```yaml
---
title: Golang Design Patterns - Singleton
slug: golang-design-pattern-singleton   # must match the folder name
description: One sentence shown under the title and in search results.
date: 2026-06-05                        # future dates stay hidden until that day
status: published                       # draft posts are never rendered
tags: [golang, design patterns]
series: golang-design-patterns          # optional, must exist in series.json
seriesOrder: 1                          # optional, position inside the series
cover: https://...                      # optional, used for social previews
---
```

Body is GitHub-flavoured Markdown. Extras the site understands:

- `> [!NOTE]`, `> [!TIP]`, `> [!WARNING]` callouts
- ` ```mermaid ` diagrams
- `<details><summary>…</summary>…</details>` toggles
- images next to the post: `![alt](./diagram.png)`

## Don't commit drafts here

This repo is public. Anything committed is readable by anyone, whatever `status` says. Keep unfinished posts in a private repo or a local folder.

## Where it came from

Migrated from Notion on 2026-12-20 (36 published posts, 38 images). The classic site still reads Notion and is unchanged.
