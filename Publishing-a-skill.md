## Adding or changing a skill

1. Create `skills/<group>/<skill-id>/SKILL.md` with frontmatter `description` and, optionally,
   `name`. The description is what the model sees — without it the skill is not advertised. The
   loader reads **only** `name`, `description`, `metadata` and `disable-model-invocation`
   (`packages/core/src/config/plugin/skill-file.ts`), so do not add other keys — `build-index.mjs`
   rejects them. There is no version field: the generated index hash is the only version, and the
   history of a skill is `git log --oneline -- skills/<group>/<id>/`.
2. `node scripts/build-index.mjs` — regenerates every group index.
3. Commit both. The version in `index.json` **must** change, because OpenCode refreshes its cache
   only when it differs; that is why it is a hash of the files and not something to hand-edit.
   CI fails when the index is stale.
4. Push. That hash is the whole delivery mechanism: every repo on the `main` URL picks the change
   up at its next config load, with nothing to bump. Not while a dev cycle is running — see
   [Consuming a group](https://github.com/michaeltg17/opencode-skills/wiki/Consuming-a-group), rule 2.

## Skill ids

The skill id is the **directory name** (and the index entry's `name`), not the frontmatter `name`,
which is only a display label and may be omitted. Keep it lowercase kebab-case. Renaming a skill id
is a breaking change for every repo that names it in `AGENTS.md`, and with a floating URL the
rename arrives in all of them at once — edit the consumers first.

A group whose subject is one skill names that skill after the group, so the path doubles:
`skills/github-projects/github-projects/`. That is intended — the URL and the id say the same thing,
and a second skill in that group simply gets its own name beside it.

## Why the layout is nested

Files are fetched as `<base-url>/<entry.name>/<file>`, so a group directory holds `index.json` plus
one folder per skill. You cannot have the index sit next to a `SKILL.md`, which is why a
one-skill group has a doubled path.

## Grouping

A group is the opt-in unit, so it holds only skills that belong together. That is why board work
(`github-projects`) and `gh` CLI housekeeping (`github-cli`) are separate URLs: a repo only pays
prompt space for what it uses. Keep one owner per intent — the descriptions should route work to
one skill and explicitly send the rest elsewhere (`DO NOT USE FOR: …`), or two loaded skills compete
for the same request.

## Checks

`node scripts/build-index.mjs --check` runs on every push to `main` and fails when:

- an `index.json` is stale — run the builder and commit it;
- a group directory holds a loose file, or a skill id is not lowercase kebab-case;
- a `SKILL.md` has **no line breaks** — a flattened file (the classic `PowerShell -replace "\r\n",
  "\n"` mistake) parses as no frontmatter and is skipped silently by the scanner, which makes it the
  nastiest failure this repo can produce;
- frontmatter carries a key the loader never reads (an invented `version:` counter, for example),
  sets `name` to something other than the folder name, or has no `description`.

`.gitattributes` pins LF endings so bytes, and therefore the generated versions, do not shift between
machines.
