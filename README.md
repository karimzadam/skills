# skills

One repository of skill profiles, symlinked into agent tools.

## Install

```sh
git clone https://github.com/karimzadam/skills.git ~/skills
cd ~/skills
./skills-validate
./skills-use coding
```

Restart your agent session afterwards.

```sh
./skills-use design          # switch profile
./skills-use --dry-run design
./skills-use --list          # show current links
./skills-use --off           # remove links
```

Only symlinks are created. Skill files are never copied, and real files or
foreign symlinks are never touched.

## Profiles

### coding — 14

`tdd`, `code-review`, `codebase-design`, `diagnosing-bugs`, `domain-modeling`,
`grill-me`, `grilling`, `implement`, `pr`, `research`, `retro`, `to-spec`,
`to-tickets`, `writing-for-agents`

### design — 20

`animate`, `animate-expo`, `animation-performance`, `animation-vocabulary`,
`apple-design`, `ask-emil`, `ask-sonner`, `break-ui`, `choreograph`,
`emil-design-eng`, `find-animation-opportunities`, `gestures`,
`improve-animations`, `learn-taste`, `mobile-native`, `pick-ui-library`,
`prototype`, `remove-animations`, `review-animations`, `write-swift`

### writing — 4

`doc-docx`, `doc-pdf`, `wait-what`, `writing-for-agents`

### docs — 4

`doc-pdf`, `doc-docx`, `doc-pptx`, `doc-xlsx`

### meta — 1

`skill-authoring`

## Add a skill

Place it in `library/own/<name>/SKILL.md`, or a pinned vendor copy in
`library/vendor/<source>/<name>/`. Then add its path to a profile file, one
line per skill, and run `./skills-use <profile>`.

## Details

- `SECURITY.md` — static review findings
- `THIRD_PARTY_NOTICES.md` — licenses and sources
- `AGENTS.md` — rules for coding agents
- `./skills-vendor-update --help` — inspect a vendor update
