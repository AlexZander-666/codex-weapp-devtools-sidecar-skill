# Render Failure Triage

When `page_getElements(...)` returns `0`, do not assume the selector is wrong.

## Triage Order

1. Read page data and logs.
2. Check whether the page rendered a data list at all.
3. Check whether bootstrap failed because of environment or request errors.
4. Only then inspect selectors.

## Common Failure In This Repo

`src/utils/request.ts` rejects on MP-WEIXIN when `VITE_BASE_API_URL` is missing. In practice this can leave edit pages without usable form data unless the page itself provides a fallback row.

## Required Recovery Pattern

For editable history pages:

- If the initial list request succeeds and returns rows, render those rows.
- If it succeeds and returns no rows, render one blank editable row.
- If it fails during bootstrap, still render one blank editable row when the page has enough context to do so.

This keeps the page testable and editable even while backend configuration is incomplete.

## Anti-Pattern

- Catch the error only to show a toast.
- Leave the page with `[]`.
- Then debug selectors against an empty tree.

That sequence wastes time and hides the real failure.
