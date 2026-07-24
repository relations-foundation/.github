# Contributing to the Relations Foundation

Thanks for your interest in contributing. This organization hosts the **Lifetime
Bookkeeping Framework (LBF)** — its R packages, a Swift app, supporting
services. Contributions come in two flavors, **code** and **prose**, and they
enter through slightly different doors.

## Before you start

- Read **[WORKFLOW.md](WORKFLOW.md)** — it describes the issue → branch → PR →
  review → merge loop we follow.
- By participating you agree to our **[Code of Conduct](CODE_OF_CONDUCT.md)**.

## Contributing code

1. **Open (or find) an issue** describing the bug or change. Use the *code
   issue* template.
2. **Branch off `master`**, make focused commits, and reference the issue
   (`Closes #NN`).
3. **Open a pull request** into `master` and fill in the checklist. Keep PRs
   small and single-purpose where you can.
4. CI runs the test suites and cross-package consistency checks; keep it green.

Each repository documents its own local setup. For the R packages, development
uses `devtools::load_all()` against sibling packages in the workspace — see the
individual repo's `CONTRIBUTING.md`.
