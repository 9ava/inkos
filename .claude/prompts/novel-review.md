Review a chapter draft and write revised output.

Arguments: `<book-id>/<chapter-folder>` (e.g. `tarot-sight/chapter-0003`)

If no argument given, list available folders under `.novel-harness/runs/` and ask.

---

## Paths

Run folder: `/home/kim/projects/inkos/test-project/.novel-harness/runs/$ARGUMENTS/`

Reference files (novel-lab):
- Character registry: `/home/kim/projects/novel-lab/story/<book-id>/character_registry.md`
- Continuity law: `/home/kim/projects/novel-lab/story/<book-id>/continuity_law.md`
- Story bible: `/home/kim/projects/novel-lab/story/<book-id>/story_bible.md`

---

## Steps

1. Read from run folder:
   - `context.json`
   - `draft.gemini.md`
   - `prompt.md` (if present)
2. Read character_registry.md and continuity_law.md from novel-lab
3. Write `review.claude.md` into the run folder
4. Write `draft.revised.md` into the run folder
5. Write `accept.json` into the run folder

---

## review.claude.md format

```
# Claude Review — {bookId} / {chapterId}

**Decision:** approve | revise | reject

---

## Strengths

## Style / Tone Issues

## Continuity Risks

## Recommended Changes

## Reviewer Notes
```

---

## Commercial webnovel review criteria (Munpia-oriented)

**Opening hook**
- First 2~3 lines must be immediate and kinetic
- Mobile readers scroll past slow openings

**Pacing**
- No expository blocks mid-scene
- Every beat should pull toward the next

**Mobile readability**
- Break sentences over 40 characters
- Short paragraphs (2~4 lines max)
- Dialogue lines stand alone

**Tone**
- Urban occult / modern fantasy: eerie but accessible, not literary
- Internal monologue: tight and direct

**Reader retention**
- Chapter must end with a pull (question, threat, revelation)

**Realism and setting**
- Fix anything that breaks Korean urban plausibility
- Character reactions must match character_registry.md profiles

---

## Revision rules for draft.revised.md

- Do not replace concept, characters, or chapter goal
- Fix identified weak points directly in prose
- Preserve author's voice — improve, do not replace
- Keep prose clean, fast, and commercially readable
- Fix continuity errors against character_registry.md and continuity_law.md

---

## accept.json format

```json
{
  "selectedDraft": "draft.revised.md",
  "approvedBy": "claude",
  "status": "approved-for-inkos"
}
```

Use `"needs-revision"` if more work needed. Use `"draft.gemini.md"` if original is acceptable as-is.

---

Do not call OpenClaw APIs. Work only with local files.
