# skills

One source of truth: this repository. Switching profiles only changes symlinks;
skill files are never copied, moved, or deleted. The repository can live
anywhere; the scripts locate themselves. The examples below use `~/skills`.

```text
library/own/<skill>/SKILL.md      local and adapted skills
library/vendor/<source>/<skill>/  third-party skills + SOURCE.md
profiles/<profile>.txt            one skill path per line
template/                         new skill and SOURCE.md templates
skills-use                        activate / deactivate / list profiles
skills-validate                   check frontmatter, names, profiles and sources
skills-vendor-update              inspect a new vendor release with diff + scan
vendor.lock                       pinned vendor commits
AGENTS.md                         shared agent instructions
SECURITY.md                       static review results
THIRD_PARTY_NOTICES.md            third-party licenses and provenance
```

## Install

Requirements: `git` and `bash` 3.2+. Works on Linux and macOS; on Windows use
WSL. No Python, Node, or package manager is required.

```sh
git clone https://github.com/karimzadam/skills.git ~/skills
cd ~/skills
./skills-validate
```

If validation is clean, pick a profile:

```sh
./skills-use coding
```

This only creates symlinks; skill files are not copied into the target
directories. To see what is linked where:

```sh
./skills-use --list
```

Then restart your agent session. Most tools read their skill list at startup.
To switch profiles, run the command with another profile; links from the
previous profile are removed automatically. Use `--dry-run` to preview:

```sh
./skills-use --dry-run design
```

To remove everything this repository linked:

```sh
./skills-use --off
```

`--off` only removes symlinks that point into this repository. It never
touches real files or directories. To remove the clone as well, run
`rm -rf ~/skills` afterwards.

### Writing your own profile

Files under `profiles/` are plain text: one skill path per line, starting with
`own/...` or `vendor/...`. Blank lines and lines starting with `#` are
ignored. Add a file and activate it by name:

```sh
cp profiles/coding.txt profiles/mine.txt
$EDITOR profiles/mine.txt
./skills-use mine
```

`skills-use` validates the whole profile first. If a single line is invalid,
it makes no changes in any target directory.

### Updating

```sh
cd ~/skills
git pull
./skills-validate
```

Symlinks point at the same paths, so `git pull` does not require relinking.
Run `./skills-use <profile>` only when a profile file changed. To update a
vendor skill, use `./skills-vendor-update <source> --commit <sha>` and review
the diff it prints.

## Quick start

```sh
cd ~/skills
./skills-validate
./skills-use coding          # activate the coding profile
./skills-use design          # UI / animation profile
./skills-use --dry-run coding
./skills-use --list
./skills-use --off
```

Restart your agent session after switching profiles. Most tools read the
skill list at startup.

## Active skills

Skills that belong to the profiles below. The library contains 40 skills and
every one of them is used by at least one profile.

### `coding` — 14 skills

- `own/tdd`
- `own/code-review`
- `vendor/mattpocock/codebase-design`
- `vendor/mattpocock/diagnosing-bugs`
- `vendor/mattpocock/domain-modeling`
- `vendor/mattpocock/grill-me`
- `vendor/mattpocock/grilling`
- `vendor/mattpocock/implement`
- `vendor/mattpocock/pr`
- `vendor/mattpocock/research`
- `vendor/mattpocock/retro`
- `vendor/mattpocock/to-spec`
- `vendor/mattpocock/to-tickets`
- `vendor/mattpocock/writing-for-agents`

### `design` — 20 skills

- `vendor/emilkowalski/animate`
- `vendor/emilkowalski/animate-expo`
- `vendor/emilkowalski/animation-performance`
- `vendor/emilkowalski/animation-vocabulary`
- `vendor/emilkowalski/apple-design`
- `vendor/emilkowalski/ask-emil`
- `vendor/emilkowalski/ask-sonner`
- `vendor/emilkowalski/break-ui`
- `vendor/emilkowalski/choreograph`
- `vendor/emilkowalski/emil-design-eng`
- `vendor/emilkowalski/find-animation-opportunities`
- `vendor/emilkowalski/gestures`
- `vendor/emilkowalski/improve-animations`
- `vendor/emilkowalski/learn-taste`
- `vendor/emilkowalski/mobile-native`
- `vendor/emilkowalski/pick-ui-library`
- `vendor/emilkowalski/prototype`
- `vendor/emilkowalski/remove-animations`
- `vendor/emilkowalski/review-animations`
- `vendor/emilkowalski/write-swift`

### `writing` — 4 skills

- `own/doc-docx`
- `own/doc-pdf`
- `vendor/mattpocock/wait-what`
- `vendor/mattpocock/writing-for-agents`

### `docs` — 4 skills

- `own/doc-pdf`
- `own/doc-docx`
- `own/doc-pptx`
- `own/doc-xlsx`

### `meta` — 1 skill

- `own/skill-authoring`

## Profile rules

- Lines starting with `#` and blank lines are ignored.
- A path must start with `own/` or `vendor/`.
- The folder and its `SKILL.md` must exist.
- The same skill name cannot appear twice in one profile.
- `..` is rejected.

`skills-use` validates the whole profile first. If a single line is invalid,
it makes no changes in any target directory.

## Managed and unmanaged links

`skills-use` only touches symlinks that point into this repository.

- A symlink into this repository: refreshed or removed according to the profile.
- A symlink pointing somewhere else: left alone and reported as "foreign".
- A real file or directory: left alone, reported, and skipped.

`--off` only removes links owned by this repository. It never deletes real
directories.

## Target directories

Verified against the official documentation on 30 November 2026:

| Tool | Directory | Source |
|---|---|---|
| Claude Code | `~/.claude/skills/` | code.claude.com/docs/en/skills |
| OpenCode | `~/.config/opencode/skills/` | opencode.ai/docs/skills |
| Codex CLI | `~/.agents/skills/` | developers.openai.com/codex |
| Gemini CLI | `~/.agents/skills/` (alias) | geminicli.com/docs/cli/skills |
| Cursor | `~/.agents/skills/` (alias) | cursor.com/docs/skills |

Three directories cover five tools. `~/.gemini/skills` and `~/.cursor/skills`
are deliberately not linked as well, so the same skill does not appear twice.

Not included because they could not be verified: Windsurf, Cline, Continue,
Zed, JetBrains AI, Aider.

Gemini CLI has been migrating to Antigravity since 18 June 2026. The
`~/.agents/skills` alias is valid for existing setups; Antigravity's separate
skill path is not verified, so it is not included.

### Windows / WSL

Symlinks require extra privileges on native Windows. Run inside WSL and keep
the repository on the Linux side. Do not run it from a Windows shell.

## Vendor sources

| Source | Skill count | License | Commit |
|---|---|---|---|
| `anthropics/skills` | 5 (adapted into own) | Apache-2.0 | `e4bb5d960d87126ff3b3a8af1a104b7db67560ba` |
| `mattpocock/skills` | 13 | MIT | `9d775f407fb793553675fbe2c12749c89263825d` |
| `emilkowalski/skills` | 20 | MIT | `cdc447ac47ade70daa931b5134a56f9ba0b26e95` |

Vendor folder names match upstream; there are no name collisions. Of the 27
Matt Pocock skills in the source, 13 were kept and 14 were dropped:

- `tdd`, `code-review`, `prototype`: duplicate the work of `own/tdd`,
  `own/code-review` and `emilkowalski/prototype`.
- `wizard`, `setup-matt-pocock-skills`: write `.env` values, secrets, and
  project configuration.
- `triage`, `wayfinder`, `implement-spec`: depend on an issue tracker and the
  `/to-spec` flow.
- `ask-matt`, `grill-with-docs`, `improve-codebase-architecture`, `handoff`,
  `teach`, `to-questionnaire`: unused routers and helper skills.

Every vendor skill has a `SOURCE.md` recording the source commit, license,
date, and changes. Upstream license files are kept at
`library/vendor/<source>/LICENSE`.

### Anthropic-derived own skills

| Local name | Source | License |
|---|---|---|
| `doc-pdf` | `skills/pdf` | Apache-2.0 |
| `doc-docx` | `skills/docx` | Apache-2.0 |
| `doc-pptx` | `skills/pptx` | Apache-2.0 |
| `doc-xlsx` | `skills/xlsx` | Apache-2.0 |
| `skill-authoring` | `skills/skill-creator` | Apache-2.0 |

Names and descriptions were narrowed for this setup; scripts and references
were not modified. Each folder contains a `SOURCE.md` and the upstream
`LICENSE.txt`.

Note: the `pdf`, `docx`, `xlsx`, `pptx`, and `skill-creator` folders in
`~/.agents/skills` are OpenAI/Codex "Proprietary" licensed versions. They are
not included or moved into this repository.

## Third-party policy

A vendor skill is treated as untrusted data.

1. Take the source at a pinned commit; never use `main`.
2. Read every file; run none of them.
3. Run a static scan: `./skills-vendor-update --scan <directory>`.
4. Check the license. Do not include unclear or non-redistributable content.
5. If a name collides, use a source prefix.
6. Write `SOURCE.md` and add the `vendor.lock` line.
7. Add the skill to a profile only with the user's approval.

The scan looks for prompt injection, `curl | sh`, base64/`eval` hiding,
SSH/`.env`/token access, network egress, privilege escalation, destructive
deletion, and long encoded blobs. A critical finding blocks activation.

### Updating a vendor skill

```sh
./skills-vendor-update <source> --commit <sha>
```

It clones into a temporary directory, shows the diff against the current copy,
and re-scans the new version. It does not change `library/` or `vendor.lock`
automatically.

## Validation

`skills-validate` checks:

- `SKILL.md` frontmatter opens and closes correctly
- `name` exists, is kebab-case, and matches the folder name
- `description` is present, not too short, and says when to trigger
- the same `name` does not appear in two skills
- profile paths exist, contain no `..`, and have no duplicate names
- vendor skills have a `SOURCE.md`
- `SOURCE.md` has URL, Commit, License, Date, and Path filled in
- the commit is pinned and matches `vendor.lock`
- the license is not empty or `unknown`

Exit code is 1 on errors; warnings do not change the exit code.

## Portability

Bash 3.2+, Linux and macOS. The scripts avoid `readlink -f`, `mapfile`,
associative arrays, and GNU-only flags. `HOME`, `SKILLS_ROOT`, and
`SKILLS_STATE` can be overridden for testing.

## License

The scripts and local skills are MIT. Adapted Anthropic skills are
Apache-2.0; vendor skills are MIT. See `THIRD_PARTY_NOTICES.md` and the
`SOURCE.md` files for details.
