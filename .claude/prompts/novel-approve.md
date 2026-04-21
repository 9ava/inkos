Mark a chapter as author-approved, ready for final accept.

Arguments: `<book-id>/<chapter-folder>` (e.g. `tarot-sight/chapter-0003`)

---

## Paths

Run folder: `/home/kim/projects/inkos/test-project/.novel-harness/runs/$ARGUMENTS/`

---

## Steps

1. Read `accept.json` from run folder
2. Confirm status is `approved-for-inkos`
   - If status is `needs-revision`, print a warning and stop — author should resolve open issues first
3. Update `accept.json`:
   - Set `approvedBy` to `"author"`
   - Keep `selectedDraft` and `status` unchanged
4. Write updated `accept.json` back to run folder
5. Print confirmation: which draft is selected, and that author approval is recorded

---

## accept.json format after this command

```json
{
  "selectedDraft": "draft.revised.md",
  "approvedBy": "author",
  "status": "approved-for-inkos"
}
```

---

## Rules

- Do NOT change `selectedDraft` — that stays as whatever Claude set
- Do NOT change prose files
- This command only updates the approval gate in `accept.json`
- After this, `/novel-accept` can proceed
