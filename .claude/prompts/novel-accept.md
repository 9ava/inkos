Finalize a reviewed chapter and archive it to novel-lab.

Arguments: `<book-id>/<chapter-folder>` (e.g. `tarot-sight/chapter-0003`)

---

## Paths

Run folder: `/home/kim/projects/inkos/test-project/.novel-harness/runs/$ARGUMENTS/`

Novel-lab targets:
- Final draft: `/home/kim/projects/novel-lab/accepted/<book-id>/`
- Review archive: `/home/kim/projects/novel-lab/reviews/<book-id>/`

---

## Steps

1. Read from run folder:
   - `accept.json`
   - `review.claude.md`
   - The draft selected in `accept.json` (`draft.revised.md` or `draft.gemini.md`)
2. Confirm `accept.json` meets both conditions:
   - `status` is `approved-for-inkos`
   - `approvedBy` is `"author"`
   - If either condition fails, print a warning and stop — run `/novel-approve` first
3. Determine chapter number from folder name (e.g. `chapter-0003` → `003`)
4. Copy the selected draft to:
   `/home/kim/projects/novel-lab/accepted/<book-id>/chapter-<NNN>-accepted.md`
5. Copy `review.claude.md` to:
   `/home/kim/projects/novel-lab/reviews/<book-id>/chapter-<NNN>-review.md`
6. In the novel-lab repo, commit and push:
   - Commit message: `feat: accept <book-id> chapter-<NNN>`

---

## Rules

- Only copy if `status` is `approved-for-inkos` AND `approvedBy` is `"author"`
- Do not modify prose content during copy
- Use the chapter number from the folder name, zero-padded to 3 digits
- review.claude.md is a continuity and edit-history record — always archive it alongside the accepted draft

---

## Output

- `accepted/<book-id>/chapter-<NNN>-accepted.md` — final prose
- `reviews/<book-id>/chapter-<NNN>-review.md` — edit rationale + continuity notes
- Git commit + push in novel-lab repo
