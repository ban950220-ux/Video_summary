# YouTube AI Analyzer

Read `README.md` first; it links the current implementation notes and limits.

## GitHub Actions usage

This repository is public, so its run minutes are not billed, but it follows the same habits as the other repositories
of this account.

- Bundle a day's work into one deployment. Exceptions: production shows a wrong value or an error right now, or the
  user asks to deploy immediately. Existing deployment approval rules still apply.
- Push in finished stages, after the local checks pass. Do not push every small edit.
- When adding or changing a workflow: skip pushes that only change documents, let a newer push cancel the older test
  run, and do not repeat checks the same commit already passed. Never skip a document that a test or build reads, and
  never cancel a deployment or migration midway.
- Do not drop tests or hide failures to save minutes.
