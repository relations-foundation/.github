<!-- Thanks for the contribution! Keep PRs small and single-purpose where you can. -->

## What & why

<!-- One or two sentences: what this changes and why. -->

Closes #

## Checklist

- [ ] Branch is off the latest `master`; this PR targets `master`
- [ ] Tests pass locally (`devtools::test()` / `swift test`) — or CI is green
- [ ] `Rscript deb2lbf/tools/check-all.R` passes for touched packages (pins, generated-artifact drift, API registry)
- [ ] If a package's public API changed: `Version:` bumped **and** downstream `(>= x.y.z)` floors updated in the same PR
- [ ] Status tables / roadmap / plan docs updated if this changed project state
- [ ] Docs and comments updated to match the change

<!-- Solo maintainer note: GitHub won't let you approve your own PR — just click "Merge pull request". -->
