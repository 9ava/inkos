Review a chapter run folder for the local novel workflow.

Run folder (relative to `.novel-harness/runs/`): $ARGUMENTS

If no argument is given, list available run folders and ask the user to specify one.

Target workflow:
- Gemini writes the first draft
- Claude reviews and revises
- InkOS accepts the final draft later

Your job:
1. Read these files in the specified run folder:
   - `context.json`
   - `prompt.md`
   - `draft.gemini.md`
2. Write review notes into `review.claude.md`
3. Write revised prose into `draft.revised.md`
4. Write `accept.json`

---

## Review format for `review.claude.md`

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

## Commercial webnovel review criteria

This project targets Munpia-style Korean serial fiction. Apply these standards:

**Opening hook**
- First 2~3 lines must be immediate and kinetic
- Slow atmospheric setup without a clear pull = weak hook
- Mobile readers scroll past slow openings

**Pacing**
- No expository blocks mid-scene — convert explanation to reaction/behavior
- Every scene beat should pull toward the next
- If a paragraph can be cut without losing information, cut it

**Mobile readability**
- Break sentences over 40 characters
- Short paragraphs (2~4 lines max per block)
- Dialogue lines should stand alone

**Tone consistency**
- Urban occult / modern fantasy: eerie but accessible, not literary
- Avoid over-written descriptions that feel like translated Chinese prose
- Keep internal monologue tight and direct

**Reader retention**
- Each chapter must end with a pull (question, threat, revelation)
- Mid-chapter momentum must not stall at exposition or internal debate
- Reader should feel the next chapter is necessary

**Realism and setting**
- Fix anything that breaks Korean urban plausibility
- Character reactions must match their established personality
- Avoid convenient coincidences not earned by setup

---

## Revision rules for `draft.revised.md`

- Do not replace the concept, characters, or chapter goal
- Fix identified weak points directly in the prose
- Preserve the author's voice — improve, do not replace
- Keep prose clean, fast, and commercially readable
- If something is unrealistic or inconsistent, fix it in the text

---

## `accept.json` format

If the revised draft should be used:
```json
{
  "selectedDraft": "draft.revised.md",
  "approvedBy": "claude",
  "status": "approved-for-inkos"
}
```

If more work is needed:
```json
{
  "selectedDraft": "draft.revised.md",
  "approvedBy": "claude",
  "status": "needs-revision"
}
```

If the original Gemini draft is acceptable as-is:
```json
{
  "selectedDraft": "draft.gemini.md",
  "approvedBy": "claude",
  "status": "approved-for-inkos"
}
```

---

Do not call OpenClaw APIs.
Work only with local files in the run folder.
