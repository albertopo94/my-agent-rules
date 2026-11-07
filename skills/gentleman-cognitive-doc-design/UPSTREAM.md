# gentleman-cognitive-doc-design — upstream

| Field | Value |
|---|---|
| Upstream repository | https://github.com/Gentleman-Programming/gentle-shell |
| Path in upstream | `skills/cognitive-doc-design` |
| Last upstream commit for **this path** | `6451f33cb362dbd001f3d0facc29c7ece6b6905e` |
| Last modified upstream | 2026-08-25 |
| Repo HEAD when copied | `db5d6b93717cfdf8d271f7b14f34fae8e2d05955` |
| Fetched here | 2026-11-07 |
| Upstream license | Apache-2.0 |
| Modified locally | yes — frontmatter name set to gentleman-cognitive-doc-design |

## Check for updates

```bash
gh api "repos/Gentleman-Programming/gentle-shell/commits?path=skills/cognitive-doc-design&per_page=5" \
  --jq '.[] | .sha[0:8] + "  " + .commit.author.date[0:10] + "  " + (.commit.message | split("\n")[0])'
```

## Report

**Unchanged** — newest commit for the path equals the recorded sha: say so, nothing to do.

**Changed** — list the commits touching the path, then: what instructions are added or removed,
whether anything security-relevant appears (new commands to run, new files written, credentials or
network calls requested), whether our local edits conflict, and a keep or update recommendation.
Never overwrite a vendored skill without showing that diff first.
