Review a chapter run folder for the local novel workflow.

Target workflow:
- Gemini writes the first draft
- Claude reviews and revises
- InkOS accepts the final draft later

Your job:
1. Read these files in the specified run folder:
   - `context.json`
   - `prompt.md`
   - `draft.gemini.md`
2. Write review notes into:
   - `review.claude.md`
3. If revision is needed, edit:
   - `draft.revised.md`
4. Finalize:
   - `accept.json`

Review expectations:
- Decide one of: `approve`, `revise`, `reject`
- Check continuity against context
- Improve clarity, emotional subtext, pacing, and prose quality
- Avoid changing core facts unless justified in `review.claude.md`
- Keep the story voice coherent and commercially readable

`accept.json` expectations:
- If the revised draft should be used:
  - `selectedDraft: "draft.revised.md"`
- If the original Gemini draft is acceptable:
  - `selectedDraft: "draft.gemini.md"`
- Set:
  - `approvedBy: "claude"`
  - `status: "approved-for-inkos"` or `"needs-revision"`

Do not call OpenClaw APIs.
Use only local files in the run folder.
