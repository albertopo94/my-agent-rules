# gentleman-ui-design — upstream

| Field | Value |
|---|---|
| Upstream repository | https://github.com/Gentleman-Programming/gentle-shell |
| Path in upstream | `skills/gentle-ui-design` |
| Last upstream commit for **this path** | `22515f4b17466ce14c49d4fb5e6dcbf8cbda9c48` |
| Last modified upstream | 2026-11-04 |
| Repo HEAD when copied | `db5d6b93717cfdf8d271f7b14f34fae8e2d05955` |
| Fetched here | 2026-11-07 |
| Upstream license | Apache-2.0 |
| Modified locally | yes — frontmatter name set to gentleman-ui-design |

## Check for updates

```bash
gh api "repos/Gentleman-Programming/gentle-shell/commits?path=skills/gentle-ui-design&per_page=5" \
  --jq '.[] | .sha[0:8] + "  " + .commit.author.date[0:10] + "  " + (.commit.message | split("\n")[0])'
```

## Report

**Unchanged** — newest commit for the path equals the recorded sha: say so, nothing to do.

**Changed** — list the commits touching the path, then: what instructions are added or removed,
whether anything security-relevant appears (new commands to run, new files written, credentials or
network calls requested), whether our local edits conflict, and a keep or update recommendation.
Never overwrite a vendored skill without showing that diff first.
