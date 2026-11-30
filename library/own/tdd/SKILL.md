---
name: tdd
description: >-
  Use only when writing or changing code and the user asks for test-driven
  development, red-green-refactor, or writing tests before implementation.
  Do not use for documentation, data analysis, or reviewing existing code
  without tests.
license: MIT
---

# Test-driven development

Use this skill only when writing code or changing existing code. The goal is
to prove correctness with tests as you go, not after the fact.

## When not to use

- Only documentation, a thesis chapter, or a report is being written.
- Data analysis or notebook output is being examined.
- The user explicitly says "do not write tests first".

## The loop

1. **Define the behaviour.** State in one sentence what will change. If it is
   ambiguous, ask the user; do not write tests based on assumptions.
2. **Write the smallest test.** The test must demonstrate behaviour that does
   not exist yet. The test name should describe the behaviour; do not use
   names like `test1`.
3. **Red.** Run the test. Confirm it fails for the expected reason. A compile
   error is also red, but verify that the test actually runs.
4. **Green.** Write the smallest code that makes the test pass. Do not
   generalize unnecessarily.
5. **Refactor.** Simplify the code while the tests are green. If behaviour
   changes, start again from red.

## Rules

- Do not add a new feature before its test passes.
- Do not change a test to match the code's current behaviour; if behaviour
  really changed, say so explicitly.
- Use mocks only at boundaries such as external services, time, the file
  system, or the network. Do not mock a pure function you wrote yourself.
- Each test should check one behaviour. If a test has several `assert`
  statements, they must all be part of the same behaviour.
- If a test cannot be run (missing dependency, no environment), do not hide
  it; write what is missing and how to run the test.

## Output

- Tests added or changed, and why.
- The test command and its result.
- Behaviour you left out of scope.
