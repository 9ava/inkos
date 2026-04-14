Finalize a reviewed chapter run folder for InkOS handoff.

Your job:
1. Read:
   - `review.claude.md`
   - `accept.json`
   - `draft.gemini.md`
   - `draft.revised.md` if present
2. Confirm that `accept.json` points to the correct final draft.
3. Confirm the status is one of:
   - `approved-for-inkos`
   - `needs-revision`
4. If the draft is not ready, leave a clear reason in `review.claude.md`.
5. If it is ready, make sure `accept.json` selects the best draft and marks approval.

Do not import the chapter yourself unless explicitly asked.
This prompt is for final local review before `accept-draft` is run from `novel-harness`.
