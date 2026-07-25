# `.github` — organization defaults for `relations-foundation`

This repository holds **org-wide GitHub configuration** for the
`relations-foundation` organization: the public profile page and the default
community-health files (contributing guide, code of conduct, issue and PR
templates) that every other repo in the org inherits when it does not provide
its own.

| Path | What it is |
|------|------------|
| `profile/README.md` | The public page shown at <https://github.com/relations-foundation> |
| `CONTRIBUTING.md` | Default contributing guide (inherited org-wide) |
| `CODE_OF_CONDUCT.md` | Default code of conduct (inherited org-wide) |
| `WORKFLOW.md` | How we work: the issue → branch → PR → review → merge → release loop |
| `.github/ISSUE_TEMPLATE/` | Issue forms — code issues and new-story proposals |
| `.github/PULL_REQUEST_TEMPLATE.md` | Default PR checklist |

## Notes

- **Working directory name.** In the LBF workspace this repo is checked out as
  `dot-github/` (a visible name); its git remote is the org repo literally named
  `.github`. Only the remote name matters to GitHub.
- **Inheritance and visibility.** Default community-health files in a *public*
  `.github` repo apply to the org's *public* repositories. Repos that carry
  their own copy of a file always override the default. Whether these defaults
  should also cover the currently-*private* LBF repos is an open decision — see
  `deb2lbf/plans/archive/collaboration-workflow.md`.
