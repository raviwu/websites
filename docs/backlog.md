# websites backlog

Follow-ups for this repo that are not yet done or dropped, so that not doing
them now loses nothing.

Upkeep:
- Add a row when a follow-up is found or new scope is proposed, before any design.
- Update Status as an item moves. When it is done or dropped, move it to
  Closed with the date, the commit or the reason, and who decided.
- IDs are permanent: a new row takes the next free number.
- One row per item. Details live in a linked plan under `docs/plans/`, not here.
- "Not kept" marks a value that only the session that wrote the row saw; no
  file in this repo records it.

Status: `now` (in progress), `waiting` (on a date or a person), `later`
(parked; Check is when to reconsider), `captured` (not yet decided).

## Open

| ID | Item | Status | Check | Next step | Where |
|---|---|---|---|---|---|
| W1 | pikmin: two tags are spelled two ways. `Party Walk` (`sites/pikmin/content/posts/2026-05-10-party-walk.md`) and `party-walk` (`2026-06-10-跟家人散步.md`) share the term page `/tags/party-walk/`, and Hugo picks either spelling as its title from build to build: 4 builds of one tree on 2026-12-15 gave `Party Walk` 3 times and `Party-Walk` once, and the live title changed between two deploys that day (not kept). `Pikmin` (4 posts, 2026-05-15 to 2026-05-19) and `pikmin` (3 posts) differ in the same way | captured | — | Ravi picks one spelling per tag; change it in the vault, then sync and publish | — |
| W2 | Publishing can put an unfinished draft into this public repo. `make publish` stages with `git add sites/` (`Makefile`) and the blog-publish skill with `git add -A` (`.claude/skills/blog-publish/SKILL.md`, step 6), and the sync copies every vault post, drafts included. A `draft: true` post is left out of the built site, but its file and images become readable on GitHub. On 2026-12-15 one draft and its 2 images were held back by hand and stay untracked | captured | — | Decide: drafts may be public, or the sync skips `draft: true` posts and their images, or publishing stages only non-draft posts | — |
| W3 | The Cloudflare Pages build settings exist only in the dashboard. Set by Ravi on 2026-12-15 (not kept; only the pikmin project's page was seen): Root directory `sites/<site>`, Build output `public`, `HUGO_VERSION` 0.170.1, and for the four Stack sites a Build command that downloads Dart Sass 1.109.0 before `hugo --minify`. Stack v4.0.4 (`sites/*/go.mod`) needs Dart Sass, and Hugo 0.170 has no built-in Sass compiler, so a build without that download fails. `AGENTS.md` and `README.md` still say 4 blogs and do not list pikmin | captured | — | Record the settings and the exact Build command in `README.md`; correct the site count and list in `AGENTS.md` and `README.md` | — |
| W4 | tempo: Blowfish v2.106.0 (`sites/tempo/go.mod`) declares Hugo 0.158.0 to 0.165.0, and both this Mac and Cloudflare build with 0.170.1. The build succeeds with one warning, `Module "github.com/nunocoracao/blowfish/v2" is not compatible with this Hugo version` (seen 2026-12-14 and 2026-12-15, not kept) | captured | — | Upgrade Blowfish. Upstream has a v3 major line (checked 2026-12-14, not kept), so it needs a plan like `docs/plans/2026-10-30-stack-v4-upgrade.md` | — |
| W5 | purmuurfuuur: on paginated list pages (`/page/N/`, `/posts/page/N/`) the `og:title` and `twitter:title` once came out as another page's title (`Page 6 - PurMuurFuuur`, `Page 6 - Posts`). Seen in one build of each theme version on 2026-12-14, not in 3 rebuilds; 5 live pages checked on 2026-12-15 were correct (not kept). Cause unverified; the build-to-build variation resembles W1 | captured | — | Rebuild repeatedly to reproduce, find whether Hugo 0.170.1 or the Stack theme causes it, then fix or report upstream | — |
| W6 | lw-studio: `sites/lw-studio/content/posts/2014-05-05-【譯摘】戰爭集體主義 - 第二部分 - 服務國家之經濟學：政府及統計.md` uses images hosted on Blogger. One build on 2026-12-14 warned that it could not fetch one of them; the builds on 2026-12-15 did not warn (not kept) | captured | — | Check the image links in the vault post; replace a dead one or keep a copy under `images/` | — |

## Closed

| ID | Item | Closed | Outcome |
|---|---|---|---|
