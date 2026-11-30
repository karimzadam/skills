---
name: code-review
description: >-
  Use only when the user asks to review a diff, pull request, commit, or
  existing code for bugs, regressions, security issues, or missing tests.
  Do not use for writing new features, documentation, or general questions.
license: MIT
---

# Code review

Use this skill to find risk in existing code, not to change it. Do not modify
code unless the user also asks; write the finding and the recommendation.

## Review order

1. **Correctness.** Does the code do what it claims? Check edge cases,
   `None`/empty values, error paths, and concurrency.
2. **Regression.** Does existing behaviour break? Check call sites and
   default values.
3. **Security.** Check input validation, authorization, file paths, command
   execution, secrets, and network requests.
4. **Tests.** Is the new behaviour tested? Will the test actually catch the
   bug, or does it merely restate the code?
5. **Readability.** Names, scope, comments, and unnecessary complexity.
   Separate taste-based suggestions as "preference".

## Finding format

For each finding:

```text
[Severity] Short title
Where: file:line
Evidence: The code or behaviour where the problem appears.
Impact: What breaks, and under which conditions.
Suggestion: The smallest fix.
```

Severities:

- **Critical:** Data loss, security vulnerability, or a broken main flow.
- **High:** A bug or regression on a commonly used path.
- **Medium:** An edge-case bug, missing test, or hard-to-maintain code.
- **Low:** Readability, consistency, or a small simplification.

## Rules

- Do not claim without evidence. If unsure, write "unverified".
- Do not repeat the same issue in several places; write it once and list the
  affected locations.
- Do not add praise or generic advice. Write only findings and reasoning.
- Report missing tests as a separate finding; if "no tests" is not enough, say
  which behaviour is untested.
- Do not apply fixes unless the user asks; present the findings first.
