# AI Agent Team — a five-agent team for a digital-products business

In November 2026 I designed and ran a five-agent AI team for SY Digital
Nest, my digital-products business (workbooks, planners and journals sold on
Gumroad, marketed on Pinterest). Each agent had a defined role, a named
personality, and a reporting line, with an independent QA gate whose verdict
could not be overruled. I coordinated the team through Dom, my Chief of Staff,
and kept the final say on price, discounts, launch, publishing, and ad spend.

This repository is a cleaned public copy of the original private repository.
Config files and internal working files (pricing and facts, schedules, research
tasks, server setup) are not included.

## The team

| Agent | Role | Model |
|-------|------|-------|
| Alex | Manager | Claude Haiku |
| Noah | Research | Claude Haiku |
| Lea | Editorial | Claude Haiku |
| Kai | Design | Claude Haiku + Python |
| Nina | QA, independent checkpoint | Claude Haiku |

Plus an independent GPT advisor feeding research in from outside the team.

## How it ran

brief → research → draft → independent QA → publish, with decisions logged at
each step. Nothing went out without human review. See [workflow.md](workflow.md).

## What it produced (21–26 Nov 2026)

- A Pinterest gap analysis and a revenue model for the December sales target
- Etsy market research for an Indonesia-based shop
- Affiliate copy fixed with its missing commission disclosure
- A pin design taken from a 6/10 QA fail to a 9/10 READY score
- An automated intake so research tasks reached the team without nudging

See [examples/pin-09-qa.md](examples/pin-09-qa.md) for the QA round in detail.

## Contents

- `agents/` — the five system prompts
- `workflow.md` — how the team ran, week to week
- `examples/` — one worked QA example

## Note

The prompts reference internal files (`facts.md`, `brand-rules.md`,
`roadmap.md`, `schedule.md`) that live in the original private repo and are
not included here. `facts.md` was the single source of truth for numbers and
prices; every number the agents wrote had to match it exactly.
