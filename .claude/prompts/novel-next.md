Scaffold a new chapter draft from previous chapter context and run the review pipeline.

Arguments: `<book-id>/<chapter-folder>` (e.g. `tarot-sight/chapter-0004`)

---

## Paths

Run folder: `/home/kim/projects/inkos/test-project/.novel-harness/runs/$ARGUMENTS/`

Previous chapter run: same parent folder, previous chapter number

Reference files (novel-lab):
- Character registry: `/home/kim/projects/novel-lab/story/<book-id>/character_registry.md`
- Continuity law: `/home/kim/projects/novel-lab/story/<book-id>/continuity_law.md`
- Story bible: `/home/kim/projects/novel-lab/story/<book-id>/story_bible.md`

---

## Steps

1. Locate the previous chapter's accepted final draft in novel-lab:
   `/home/kim/projects/novel-lab/mobile-read/<book-id>/chapter-<prev-NNN>-final.md`
2. Read `character_registry.md`, `continuity_law.md`, and `story_bible.md`
3. Create the run folder if it does not exist
4. Write `context.json` into the run folder:
   ```json
   {
     "bookId": "<book-id>",
     "chapterId": "<chapter-folder>",
     "previousChapter": "chapter-<prev-NNN>-final.md",
     "continuitySource": "continuity_law.md"
   }
   ```
5. Write a `prompt.md` into the run folder summarizing:
   - Where the story left off (last scene of previous chapter)
   - Active threads to continue
   - Any open continuity flags from `continuity_law.md`
6. Then run the full review flow as in `novel-review` prompt:
   - Write `draft.revised.md` (scaffold draft based on prompt.md)
   - Write `review.claude.md`
   - Write `accept.json`

---

## Rules

- Do NOT invent new characters or plot events not grounded in the story bible
- Do NOT skip the prompt.md step — it is the handoff document for the author
- If story_bible.md is missing, note it and continue with character_registry.md only

---

## Output

- `context.json` in new run folder
- `prompt.md` in new run folder (chapter brief for author review)
- `draft.revised.md` (scaffold draft)
- `review.claude.md`
- `accept.json`
