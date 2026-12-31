---
name: adr
description: Write, amend or supersede an architecture decision record in docs/ADR and keep its index in step. Use when a change needs a decision that no ADR covers, when an ADR contradicts the code or a measurement, or when the user asks to record a decision.
---

# Decisions

## When

Write one when the answer binds later work and somebody could reasonably have chosen otherwise: the place or format of state, a trust boundary, a host package or service, a device model, a limit. Do not write one for a name, or for a tuning value that `docs/measurements.md` already explains.

Read `docs/ADR/README.md` and the list in `docs/design.md#decisions` first.

## How

- Proposed: correct it in place. Accepted: never change the decision. Write a new ADR that says `amends` or `supersedes`, and add one line to the old one that points to it.
- Only the maintainer accepts. Prepare the change of the status and ask.
- File name `NNNN-ADR_short_name_in_snake_case.md`. One decision per file, about 250 words.

```markdown
# ADR-NNNN: Title

- **Status:** Proposed
- **Date:** YYYY-MM-DD
- **Related:** amends ADR-…

## Context
The problem and the facts. What is measured, what is assumed.

## Decision
What holds from now on, in sentences that a test or a reviewer can check.

## Consequences and risks
Also the price. Say how to go back.

## Alternatives considered
Each with the reason against it.

## Validation
One command or one manual step that shows that it holds.
```

In the same change, update the row in `docs/ADR/README.md`, `docs/design.md` where it says something else now, and `docs/verified-facts.md` if you checked a fact.

Before you ask for acceptance, look for the strongest reason against the decision and write it under "Consequences and risks".
