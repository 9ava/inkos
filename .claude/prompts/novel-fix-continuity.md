Fix continuity errors in a chapter draft without changing prose style or plot.

Arguments: `<book-id>/<chapter-folder>` (e.g. `tarot-sight/chapter-0003`)

---

## Paths

Run folder: `/home/kim/projects/inkos/test-project/.novel-harness/runs/$ARGUMENTS/`

Reference files (novel-lab):
- Character registry: `/home/kim/projects/novel-lab/story/<book-id>/character_registry.md`
- Continuity law: `/home/kim/projects/novel-lab/story/<book-id>/continuity_law.md`

---

## Steps

1. Read from run folder:
   - `draft.revised.md` (preferred) or `draft.gemini.md`
   - `review.claude.md` (if present — check existing noted issues)
2. Read `character_registry.md` and `continuity_law.md` from novel-lab
3. Check ONLY these continuity dimensions:
   - Character names
   - Ages and physical descriptions
   - Cause of death / manner of death
   - Timeline and dates
   - Locations and place names
   - Previously established facts in the law file
4. Fix errors directly in `draft.revised.md`
5. Append a `## Continuity Fix` section to `review.claude.md` listing what was changed and why

---

## Rules

- Do NOT change prose style, pacing, or emotional beats
- Do NOT add new scenes or dialogue
- Only correct facts that conflict with the registry or law files
- If a conflict is ambiguous, note it in the review but do not change it — flag for author decision

---

## Output

- Updated `draft.revised.md` in the run folder
- Updated `review.claude.md` with a `## Continuity Fix` section appended
