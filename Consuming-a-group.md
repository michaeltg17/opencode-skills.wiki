## Opt in with one line

Add to that repo's `opencode.json` (`opencode.jsonc` is discovered too — nothing else is needed,
no folders to copy):

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "skills": ["https://raw.githubusercontent.com/michaeltg17/opencode-skills/main/skills/github-projects/"]
}
```

That URL is all a repo needs, and every consumer here uses `main`: nothing is pinned, so a repo
picks up the current skill on its next config load and nobody has to bump anything.

## What "always current" actually means

- **The pull happens on config load** — startup, `opencode reload`, or a config change. Not on a
  timer, and not mid-session. Editing a file under `<repo>/.opencode/skills/` rescans the local
  folders but does **not** re-pull URL sources: to force it by hand, run `opencode reload` in that
  repo (or start a new session).
- **The content hash in `index.json` is the delivery mechanism.** It changes, OpenCode replaces
  the files in the shared cache. A skill that changes without its version changing stays frozen in
  every cache, which is why the version is a hash and never hand-edited.
- **One download per URL, not per repo.** Files land in `~/.cache/opencode/skills/<url-hash>/` and
  are shared by every repo using that URL. Because the URL never changes, there is exactly one
  cache directory per group — nothing accumulates to prune. Only renaming a group leaves a dead
  directory behind, and nothing prunes it automatically.
- **It is a soft network dependency.** A failed pull is only a warning in the log
  (`failed to load skill source`) and the skill is simply absent.

## What am I actually running?

With a floating URL, `opencode.json` never changes, so a repo's own `git log` will not show that its
tooling moved. The trail lives in the catalog (`git log --oneline -- skills/<group>/`), and the only
local signals are these:

```powershell
# the stamp of what is installed here
Get-Content ~\.cache\opencode\skills\*\github-projects\.opencode-version
# the stamp of what is current upstream
(Invoke-WebRequest -UseBasicParsing "https://raw.githubusercontent.com/michaeltg17/opencode-skills/main/skills/github-projects/index.json").Content | Select-String '"version"'
# what the server actually loaded, and from which URL
Select-String -Path ~\.local\share\opencode\log\opencode.log -Pattern 'skills rescanned' | Select-Object -Last 1
```

Equal stamps mean this machine is current; a differing pair means the config has not been reloaded
yet (`opencode reload`, or a new session). The log line is the authoritative one — it lists both the
sources the scanner used and the skill ids that loaded.

## The two rules that replace pinning

Floating buys "always current, nothing to remember" and pays for it with two obligations:

1. **Rename an id in the consumers first.** A consumer's `AGENTS.md` names the skill id, and under
   a floating URL a rename in this repo lands in every consumer at once. So change
   `keepassxc-mcp/AGENTS.md` and `DockerUI/AGENTS.md` to the new id *before* pushing the rename
   here; the reverse order leaves those instructions pointing at an id that does not resolve, with
   no error anywhere. Audit who names an id before renaming one:

   ```powershell
   Select-String -Path E:\1\Repos\*\AGENTS.md -Pattern 'github-projects|github-cli'
   ```

   If a rename cannot be sequenced that way, publish the old id as a second index entry pointing at
   the same files for one release, then drop it.
2. **Do not edit the catalog while a dev cycle is running.** A mid-cycle change replaces the
   instructions the cycle is following between steps, and nothing in the consumer repo records it.
   Board state lives in GitHub, not in the skill, so the damage is confusion rather than
   corruption — but it is the one thing pinning used to guarantee, and now it is a habit.

### No tags

Nothing pins to a tag, so none are kept. A skill's history is read from the commits that touch it:

```
git log --oneline -- skills/github-projects/
git show <sha>:skills/github-projects/github-projects/SKILL.md   # read an older version
```

If pinning ever comes back, cut a tag at the moment it is needed rather than keeping stale ones.

## Hiding one skill inside a group

To stop one skill inside a group from reaching a repo — e.g. a repo that wants the board skill but
not the rest of a larger group — use a permission rule (rules are ordered, last match wins):

```jsonc
"permissions": [
  { "action": "skill", "resource": "github-cli", "effect": "deny" }
]
```

Splitting the group is usually better: a URL the repo never lists cannot be advertised at all.

## Notes on the served URLs

`raw.githubusercontent.com/<owner>/<repo>/<ref>/<path>` accepts a branch, a tag or a commit sha, but
every consumer here uses `main` — the ref is never part of a decision anyone has to remember. The
repo has to stay public, since the puller sends no credentials. A skill may depend on a CLI or an
MCP server: `github-projects` needs the `gh` CLI with the `project` scope (`gh auth status`,
`gh auth refresh --scopes project`), and that is still enabled per repo, not by the skill. Finally,
do not also keep a copy in `<repo>/.opencode/skills/`: the same skill id from two sources means one
silently wins.
