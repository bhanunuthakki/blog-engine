# blog-engine — Project Rulebook

Turns Bhanu's existing writing into WordPress drafts for `bhanunuthakki.com` and drafts book reviews.

## Publishing and editorial invariants

- **Drafts by default:** New posts and sync writes use `status=draft`. Publishing is a manual WP Admin action; no skill, cron, or CLI flag publishes.
- **No automated edits to live posts:** `SyncAction.REPORT_PUBLISHED_DRIFT` stops on source drift. Live post edits are allowed only when the user explicitly names that post and exact change in the current conversation via `wp-post`.
- **No autonomous ideation:** Ideation runs only when the owner asks.
- **Positioning bar:** A post must stand on at least two of: capital allocation mindset, technology landscape, operational execution. Refuse drafts that miss the bar.
- Use `.agents/skills/plain-writing/SKILL.md` for voice, selection, post-type stance, compression, and positioning questions before drafting; latest user edit is authoritative, including deliberate omissions.

## Sources, privacy, and format

- Load `docs/SOURCE_BOUNDARIES.md` before any source read, import, suppression, or sync decision. Sources: `BLOG_ENGINE_BOOK_NOTES_DOC_ID` (`books`) and anonymized `BLOG_ENGINE_PUBLIC_MEMOS_DOC_ID` `Memos` subtree (`investing`). Never read the private Angel Memos doc or live Earnings Summary database; refuse drafts containing identifying info rather than anonymizing here.
- Public derivatives must pass `scripts/check_public_boundary.py`.
- Architecture: `src/blog_engine/models.py` (typed entries), `sync.decide` (pure decision boundary), `state/posted.json` (post ledger; stable source slugs never include ratings/dates).
- WordPress uses Gutenberg block markup—never post raw HTML. Google Docs auth reuses the `angel-memos` OAuth client. `blog-engine sync` defaults to `--dry-run`; review the decision table before `--apply`.
- Video posts follow `ROADMAP.md` § Making the videos and `docs/VIDEO_POSTS.md`; stop before upload or publication.
- Procedures live under `.agents/skills/`: `plain-writing`, `book-review`, `blog-sync`, `wp-post`, `post-idea`. Scheduling changes check `../earnings-summary/directives/llm_quota_scheduling.md`.

## Validation

- Offline gate: `.venv/bin/pytest` (integration tests read real docs and need separate live-check authority).
