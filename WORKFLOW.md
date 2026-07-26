# How we work

A short guide to the development workflow across `relations-foundation` repos.
It's written for a small team (currently one person building deliberately) with
the scaffolding already in place for collaborators.

## The four surfaces

Each holds exactly one kind of thing — no duplicated status.

| Surface | Holds | Use it for |
|---------|-------|------------|
| **Design docs** (`deb2lbf/plans/`, roadmaps) | the *why* and deep plans | thinking through a design before it's actionable |
| **Issues** | discrete units of work | anything a contributor can pick up |
| **Project board** (org-level) | a *view* over issues | seeing status across repos at a glance |
| **Page comments** (site → Discussions) | reader feedback on prose | suggesting edits to a published page |

When a design-doc idea becomes actionable, it's **promoted to an issue**. The
board then reflects that issue automatically — status lives on the issue, once.

## The change loop

Every code change follows the same path, even for a solo maintainer — it keeps
`master` always releasable and gives review a place to happen.

1. **Start from an issue** (create one if it doesn't exist).
2. **Branch off `master`** — name it for the work:
   `feat/…`, `fix/…`, `docs/…`, `chore/…` (e.g. `fix/eic-inflation-rounding`).
3. **Commit** small, well-described changes. Reference the issue: `Closes #NN`.
4. **Open a pull request** into `master`. Fill in the checklist.
5. **Review** — a reviewer (or you) reads the diff. CI must be green.
6. **Merge** — use a **merge commit** to keep PR history legible.
   *(GitHub blocks approving your own PR; just click "Merge pull request".)*
7. **Clean up** — `git switch master && git pull --prune`, delete the branch.

Never commit directly to `master`.

### Housekeeping exemption

A PR doesn't need an issue if it's a genuinely trivial, non-behavioral
change:

- it touches only files like `COLLABORATORS`/`CONTRIBUTORS`/`AUTHORS`/
  `MAINTAINERS` (checked automatically), **or**
- it's labeled `housekeeping` (typo fixes, status-table/version-floor
  tweaks, and anything else too fuzzy to path-match — apply the label
  yourself; it's a deliberate, visible override, not a silent skip), **or**
- it's an identical, mechanical rollout of an already-reviewed
  template/config file to additional repos (e.g. copying a canonical
  workflow file to N repos one at a time) — the design decision was already
  made and reviewed once; re-litigating it with a fresh issue per repo adds
  ceremony without adding traceability. Still label each of these PRs
  `housekeeping` so it's a visible, intentional call, not silently skipped

Everything else — however small — starts from an issue. Repos that have
opted in enforce this mechanically: copy `.github/workflows/issue-required.yml`
from this repo into the target repo's own `.github/workflows/require-issue.yml`
verbatim (cross-repo `workflow_call` reuse doesn't resolve reliably here, so
this is a plain copy kept in sync by hand, same convention as `_template/` in
the LBF R-package workspace); a repo without that workflow copied in relies on
this being followed by hand.

## Referencing files and docs

When an issue or PR points at a source file or design doc, write it as a
**clickable link**, not bare inline code, so readers can jump straight to it:

```
[`plans/archive/collaboration-workflow.md`](https://github.com/relations-foundation/deb2lbf/blob/master/plans/archive/collaboration-workflow.md)
```

- Files in `deb2lbf` link to the org repo; files in a package (`finScribe`,
  `scribe`, …) link to that repo. GitHub transfers preserve redirects, so a
  link keeps working after a repo moves into the org.
- Link to `master` for the living file; put a commit SHA in the URL instead of
  `master` to pin an exact version.

## Two kinds of contribution

- **Code** — the R packages, the Swift app, the services. File a *code issue*,
  then follow the loop above. Each repo documents its own dev setup (for R
  packages, `devtools::load_all()` — see the repo's `CONTRIBUTING.md`).
- **Prose** — the writing on relationsfoundation.org. To suggest edits to an
  **existing** page, use the comment box at the bottom of that page; it opens a
  discussion the maintainers review and can turn into a page update. To propose
  a **new** story or essay, open a *new-story* issue.

## Continuous integration

Pull requests run the mechanical half of our end-of-session checks
automatically (`deb2lbf/tools/check-all.R` plus the package test suites). A red
check blocks merge. The judgment half — updating status tables, roadmap, and
version floors — is on the PR checklist.

## Releases

Packages use semantic versioning (`MAJOR.MINOR.PATCH`). When a package's public
API changes, its `Version:` is bumped and every downstream sibling's version
floor is updated in the same change, in the same commit/PR as the tag below.

Tag the bump commit `vX.Y.Z` (matching `DESCRIPTION`'s `Version:` exactly) and
push the tag. For a real bump with a meaningful diff since the last tag, cut a
GitHub Release with generated notes: `gh release create vX.Y.Z --generate-notes`.
A brand-new package joining the org gets a plain tag at its current version
first (no prior tag to diff against, so generated notes wouldn't be
meaningful) — its *next* bump is the first real Release. Full rationale:
`deb2lbf/plans/archive/collaboration-workflow.md` § Releases.
