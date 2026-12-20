---
title: Move a Notion blog to GitHub in an afternoon, with AI agents
slug: move-notion-blog-to-github-with-ai-agents
description: A short, copy-paste guide to moving every post out of Notion into a public GitHub repo, and rebuilding the site on top of it, without touching your live blog.
date: 2026-12-20
status: published
tags: [notion, github, nextjs, ai agents, CMS]
---

I ran a blog on Notion for two years: Notion as the CMS, Next.js as the front end. It worked, but every page view depended on the Notion API, images expired, and I couldn't review a post change like code. So I moved all 36 posts to a public GitHub repo. This is how, and how you can do the same with less effort than I spent.

The rule that kept it safe: **the old site and the old Notion workspace are never edited.** You build the new site next to them, and only the old site gets one link.

## The shape of the result

Two repos, one direction of data.

```mermaid
flowchart LR
  N[Notion, read only] -->|one-off export| C[(content repo, public)]
  C -->|clone at build time| S[site repo]
  S --> V[new site]
  O[old site] -. try new version .-> V
```

- **Content repo** (public): `posts/<slug>/index.md` plus images, and a `series.json` if you group posts.
- **Site repo**: a small Next.js app that clones the content repo during `next build` and renders it as static pages.
- **Old site**: unchanged, apart from a "Try the new version" link.

Why a new site repo instead of editing the old one? The old one carries a Notion client, comment and like storage, and a service worker. Deleting all of that is slower and riskier than starting clean and copying the few pieces worth keeping.

## Step 1: decide the post format first

Agents drift if you let them invent the format. Write it down once. This is the whole spec I gave them:

```yaml
---
title: plain text
slug: same-as-folder-name
description: one sentence
date: 2026-06-05
status: published
tags: [golang, backend]
series: golang-design-patterns   # optional
seriesOrder: 3                   # optional
cover: https://...               # optional
---
```

Body is plain GitHub-flavoured Markdown. Callouts become `> [!NOTE]`, toggles become `<details>`, diagrams stay as ` ```mermaid `. No Notion-specific tags.

## Step 2: export with parallel agents

Reading a Notion page, converting it and writing a file is independent per post, so split the list and run several agents at once. I used four agents with about ten posts each.

First give the agent read access to Notion (the Notion MCP server works) and a list of `slug<TAB>page url` lines. Then:

```text
Export Notion blog posts to Markdown files.
Read EXPORT_SPEC.md for the exact output format, then process every line
(slug<TAB>notion url) in slice-00.tsv. For each: fetch the page by URL,
convert it per the spec, and write posts/<slug>/index.md.
Notion-hosted images: download them next to the post and reference ./name.png.
External image URLs stay as URLs.
Do not rewrite, translate or "improve" the content. Notion is read-only.
Report one line per slug, plus any conversion you were unsure about.
```

The "report what you were unsure about" line is the useful part. Mine flagged a garbled inline code fragment, a date that moved by a day because of time zones, and two draft posts with no date. I fixed each in a minute.

## Step 3: check the output like code

Don't trust the agents, run checks. These caught real problems:

- every post has `title`, `slug`, `description`, `date`, `status`, and the slug equals the folder name
- no `secure.notion-static`, `amazonaws.com` or `notion-file-block` strings anywhere (Notion's hosted image links expire after about an hour, so each image must live in the repo)
- every `./image.png` reference points at a file that exists

Put the same checks in a GitHub Action so future posts can't break them.

> [!WARNING]
> The repo is public, so anything you commit is readable, whatever `status` says. Keep drafts out of it. I moved my two unfinished posts to a private folder before the first push.

## Step 4: build the site against the repo

Prompt for the site, with the constraints that matter:

```text
Create a new Next.js (App Router) site in ./blog-v2 that renders posts from
the content repo format in README.md.

- At build time, shallow-clone the content repo into ./.content
  (scripts/fetch-content.mjs). Support CONTENT_DIR for a local checkout.
  No GitHub API calls and no fetching while the site is live.
- Hide status: draft and future-dated posts.
- Render markdown with remark/rehype, syntax highlighting with shiki,
  mermaid on the client.
- Keep the same URLs as the old site: /blog/<slug>.
- Add RSS and a sitemap. Mark the site noindex until I say otherwise.
- Cut for v1: likes, views, comments, offline mode.
```

Cloning once at build time is the simplest option I found. The GitHub API allows only 60 unauthenticated requests an hour, and fetching during requests means a half-stale site when it fails. A build-time clone can't fail after you've deployed.

## Step 5: rebuild when you push a post

Create a deploy hook in your host (Vercel has one under Project Settings, Git). Store its URL as a repository secret named `VERCEL_DEPLOY_HOOK` in the content repo and call it from the Action on every push to `main`. A full rebuild of 36 posts takes about a minute.

## Step 6: link the two sites

On the old site, add one link: "Try the new version", pointing at the new deployment. On the new site, keep a "Classic site" link back. Nothing else on the old site changes, so if the new one has a problem, readers are one click from the original.

When you're happy, set `NEXT_PUBLIC_INDEXABLE=1` on the new site, point your domain at it, and add redirects for any slug that changed. If every slug stayed the same, you don't need any.

## What to watch for

1. **Images.** Download every Notion-hosted image into the repo. Cloudinary or other external URLs can stay.
2. **Slugs.** Keep them identical, or search rankings and existing links break.
3. **Time zones.** A post published late in the evening in one zone can land on the next day in UTC. Decide which one is the source of truth.
4. **Drafts.** Never in a public repo.

The whole migration, including the redesign, was one working session. Most of that time went to reading the agents' "unsure" notes, not to converting content.
