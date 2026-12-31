---
name: milestone
description: Work on one milestone of the disposable Windows 11 VM, from the entry check to a change that is ready for review. Started by the user with a milestone, for example "M0" or "M2".
argument-hint: "[M0..M5]"
disable-model-invocation: true
---

# Work on a milestone

Requested: $ARGUMENTS

One run works on one milestone and then stops.

## 1. Entry

Read `CLAUDE.md`, `docs/design.md`, `docs/verified-facts.md` and the brief `.github/prompts/<milestone>-*.prompt.md`. Then make sure that:

- The milestone before is done, and its acceptance criteria hold. If only the maintainer can see that, ask.
- The ADRs that the brief names are Accepted. M0 is the exception, because it writes them.
- The working tree is clean, and the branch comes from a fresh `main`.

If something is missing, name it, say who can solve it, and stop.

## 2. Plan

Show at most one page: the result, the files, the tests that come first, and what stays out. If the brief is wrong or a fact changed since it was written, say so here. Wait for the go-ahead.

## 3. Work

- For code that touches state, write the failing test first, and start with the refusals. Use `vm-state`.
- For the domain, use `domain-xml`. For a claim about speed, use `measure`.
- If the work needs a decision that no ADR covers, stop, use `adr`, ask, then go on.
- A step on the real host belongs to the maintainer. Give one command at a time, with what it changes, the output to expect and the way back. Wait for the output.

## 4. Check

1. Use `run-checks`.
2. If the change deletes, seals or copies state, let a subagent with a fresh context review the difference to `main` against `vm-state`. It gets the task to find a way to lose or change the base. Fix each real finding with a test.
3. Go through the acceptance criteria of the brief. Each one needs a command with its output, or the words "to be done by the maintainer".

## 5. Close

- Bring the design, the verified facts and the brief in step with what you built.
- Commit as the `git` skill says. Push only on request.
- Report in a few lines what works now, what nobody has verified, and which milestone is next. Stop.
