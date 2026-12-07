---
name: blog-publish
description: Sync blog content from Obsidian vault, proofread new posts, and deploy. Use when user says "publish", "deploy", "sync", "發新文章", "發文", "新文章", "發佈", "部署", "同步", "有沒有更新", "check updates", or asks to push blog changes live.
---

# Blog Publish

Sync blog posts and images from the Obsidian vault to this Hugo repo, then commit and push to trigger Cloudflare Pages auto-deployment.

## Sites

| Site | Directory | URL | Content in Vault |
|------|-----------|-----|-----------------|
| tempo | `sites/tempo/` | https://tempo.lwstudio.org | `Personal/blogs/tempo/` |
| lw-studio | `sites/lw-studio/` | https://lwstudio.org | `Personal/blogs/lw-studio/` |
| draft-zero | `sites/draft-zero/` | https://draftzero.lwstudio.org | `Personal/blogs/draft-zero/` |
| purmuurfuuur | `sites/purmuurfuuur/` | https://pur.lwstudio.org | `Personal/blogs/purmuurfuuur/` |
| pikmin | `sites/pikmin/` | https://pikmin.lwstudio.org | `Personal/blogs/pikmin/` |

URLs come from each site's `baseURL` in `sites/<site>/hugo.toml`. Check there if they look stale.

## Steps

1. **Run sync to check for changes:**

```bash
./scripts/sync-content.sh
```

2. **Check what changed:**

```bash
git status --short
```

If no changes → tell user "所有站都是最新的，沒有需要發佈的變更。" and stop.

3. **Show a summary** of new/modified/deleted files, grouped by site.

3a. **Proofread every new or modified post.** Do this on every run; Ravi should not have to ask.

- Read the full body of each new or modified `sites/*/content/posts/*.md`.
- Report findings per post with line numbers, in three groups:
  - **Typo**: wrong or extra character, broken word order.
  - **Consistency**: one person called both 他 and 她; title and H1 differ.
  - **Optional**: readability only (missing pause, repeated phrase).
- Do not flag deliberate style: colloquial phrasing, wordplay (人際線 for 天際線), an unclosed 「（興奮」.
- Never choose a pronoun or a name for Ravi; ask.
- Apply only the fixes Ravi picks, only in the vault file. Then re-run sync and re-check.
- If nothing is found, say so in one line and continue.

4. **Ask for confirmation in one question:** which fixes to apply (if any), and whether to commit and push. A single reply such as 「照建議修改，然後 push」 covers both.

5. **Build locally to verify** (optional, if user wants to preview):

```bash
make serve-tempo    # port 1313
make serve-lw       # port 1314
make serve-pur      # port 1315
make serve-dz       # port 1316
make serve-pikmin   # port 1317
```

6. **Commit and push.** First re-run `./scripts/sync-content.sh` and `git status --short`. If the change set differs from what Ravi approved (for example, a post added to the vault since the summary), stop: summarize and proofread the new items, and ask again.

```bash
git add -A
git commit -m "publish: <summary of changes>"
git push
```

7. **Report:** Confirm push succeeded. Cloudflare auto-deploys within 1–2 minutes.

## New Post

If the user wants to create a new post, create it in the **Obsidian vault** (not this repo directly):

**Vault path:** `~/Library/Mobile Documents/iCloud~md~obsidian/Documents/ravi-obsidian/Personal/blogs/<site>/posts/`

**Template:**
```yaml
---
title: "<title>"
date: YYYY-MM-DD
tags: [<tags>]
image: "/images/<image-filename>"
draft: true
blog: "<blog name>"
---
```

Place images in `Personal/blogs/<site>/images/` in the vault.

Default to `draft: true`. Remind user to set `draft: false` when ready to publish.

Then run sync + push as above.

## Important

- **Never force push**
- **Always show changes and confirm before committing**
- `draft: true` posts are hidden from production but visible in local preview (`-D` flag)
- Vault is the source of truth — always edit there, then sync here
