# Rēgnum Iovis
Read regnum-iovis-design.md before doing anything. It is the plan.
Rules: keep it simple (plain browser game, no heavy tools without asking). All Latin lives in content/latin.yaml, never in code.
Every content entry has review_status draft or approved; students see only approved. Every fact has a source in kit/facts.yaml;
nothing is "verified" until a person has read the passage. Build one step at a time and stop after each. Explain how to run and
test in plain language. Commit and push to the task branch after each change; open a pull request only when asked.
This repo is PRIVATE and paid. Never copy its content into a public repo.

Fact checking runs on the side. The review page is a private Artifact (https://claude.ai/artifact/E2ZBZ4XUhbaqnh5khr68aG); decisions
live in its database. At the start of each step read them (ArtifactData list, collection "decisions") and apply them with
tools/apply_factcheck.py. After adding or changing any fact in kit/facts.yaml, run tools/build_factcheck_page.py and republish the
same file (build/factcheck.html) to the same URL; the page marks new claims, and saved decisions survive republishing.

## Strands Board

Jack tracks this project on his Strands Board, an artifact page with a database (slug `def5d87c-6e40-4d53-b323-8095b232cca1`). This project is item `items/i13 (Mythology game, Unit 2)`.

At the end of any session that finishes a task or moves this project forward, update the board right away, without asking:
- Read the item with `db_get` and write with its current version (`db_write`, op `update`, `ifVersion`).
- In `tasks` (ordered list of `{id, text, done}`), set finished tasks to `done: true` and add any new next steps at the end of the open tasks, each with a new unique `id`.
- Add one short dated line to the start of `notes`, e.g. `2026-12-01: merged scraper fix`. Keep the existing notes.
- Change nothing else. Then tell Jack in one line what changed.

If the artifact database tools are not available in the session, say so in one line at the end instead.
