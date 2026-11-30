# Vendor skills

This directory is reserved for third-party skills.

Layout:

```text
library/vendor/<source>/<skill>/SKILL.md
library/vendor/<source>/<skill>/SOURCE.md
library/vendor/<source>/<skill>/LICENSE*
```

Rules:

- Take the source at a pinned commit; never use `main`, `master`, or `latest`.
- Read every file in the skill; never run any script.
- Run a static scan with `skills-vendor-update --scan <directory>`.
- Do not add a skill whose license is unclear or forbids redistribution.
- If a name collides, use `<source>-<name>` and make `name` match the folder.
- `SOURCE.md` and `vendor.lock` must point at the same commit.
- Add a skill to a profile only with the user's approval.
