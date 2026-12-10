Skill folders served to OpenCode over HTTP. One repo, one edit, and each repo opts in to the
groups it wants by listing that group's URL in its `opencode.json` — no files copied, nothing to
re-copy when a skill improves.

## Layout

```
skills/
  <group>/              <- the catalog root: this path is what a repo points at
    index.json          <- generated; lists every skill in the group
    <skill-id>/
      SKILL.md
      ...               <- any supporting files (queries/, references/, scripts/)
scripts/
  build-index.mjs       <- generates and validates index.json (content-hashed versions)
```

A **group** is the opt-in unit. A repo that lists `.../skills/github-projects/` gets every entry
in that group's `index.json`; it never sees a group it did not list. Size groups by what travels
together and what a repo would actually use — a skill that is loaded but never used still costs
prompt space, so split subjects apart (`github-projects` vs `github-cli`) rather than collecting
all GitHub things in one URL.

## Current groups

| Group | Skills | URL |
|---|---|---|
| `github-projects` | `github-projects` (GitHub Projects v2 boards via `gh` + GraphQL: IDs, listing cards with column/assignee, moving cards, assigning, commenting, sub-issues, wiping or closing a board) | `https://raw.githubusercontent.com/michaeltg17/opencode-skills/main/skills/github-projects/` |
| `github-cli` | `github-cli` (issues, deployments, packages, workflow-run history, auth scopes - no board work) | `https://raw.githubusercontent.com/michaeltg17/opencode-skills/main/skills/github-cli/` |

`github-cli` is published but currently consumed by no repo: it is available to any repo that
lists its URL, and CI keeps its index valid. Board work and CLI housekeeping are deliberately
split so one intent has one skill — board/card/column/sub-issue requests belong to
`github-projects`, issue/deployment/package/run-history/scope requests to `github-cli`.

Repos that consume these groups today: `keepassxc-mcp` and `DockerUI`, both via their board-driven
dev cycle. Nothing else under `E:\1\Repos` has a cycle that needs one.

## Pages

- [Consuming a group](https://github.com/michaeltg17/opencode-skills/wiki/Consuming-a-group) — the opt-in URL, floating on `main`, the cache and
  refresh mechanics, the two rules that replace pinning.
- [Publishing a skill](https://github.com/michaeltg17/opencode-skills/wiki/Publishing-a-skill) — adding or changing a skill, the generated index and
  why its version must change, skill-id rules, CI.
