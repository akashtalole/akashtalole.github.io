---
title: "Rapid Prototyping Under Pressure — Patterns FDEs Use to Ship in Days, Not Sprints"
date: 2026-12-12
categories: [ai, agentic-ai]
tags: [agentic-ai, enterprise, coding-agents]
description: "A customer evaluating whether to sign a larger contract often needs a working proof of concept in days — the prototyping discipline that makes that possible without producing throwaway code nobody can build on afterward."
mermaid: true
---

The last two posts in this wave covered discovery and the constraints of writing production code at a customer site. This one sits in between those two realities: the engagement is signed, scope is still proving itself, and a stakeholder needs to see something working well before a normal engineering sprint cadence would produce it. That's the time-pressure reality underneath "post-sale but still proving value" — the contract exists, but the expansion, the renewal, or the next phase of budget often rides on a proof of concept landing fast.

```mermaid
flowchart LR
    A[Scope smallest\nreal workflow slice] --> B[Build against real,\nsanitized customer data]
    B --> C[Stress-test against\nmessy real inputs]
    C --> D[Demo]
    D --> E[Decide what survives\ninto the production build]
```

## Scope the smallest real slice, not a generic capability demo

The instinct under time pressure is often to build the most impressive possible demo of a general capability — "look, it can summarize any document" or "look, it can answer any question about our data." That's the wrong axis to optimize. A generic capability demo is easy to build fast and easy to dismiss as "sure, but can it actually do our thing." What actually moves a stakeholder is a narrow, specific slice of their real workflow, done well enough to be obviously useful on the one task they actually care about.

This connects directly back to the discovery work covered earlier in this wave: if discovery surfaced a specific pain point — not "we want AI for support," but "agents spend 40% of their time manually cross-referencing order status" — then the fastest, highest-leverage prototype is the one that attacks exactly that slice and nothing else. Resist the pull to generalize early. A narrow prototype that nails one real task beats a broad one that's mediocre at ten.

## Use the customer's real data from day one

Synthetic or toy data is tempting because it's available immediately and has no access-control friction attached. It's also one of the most common ways a prototype quietly fails to survive stakeholder scrutiny. A demo built on clean, synthetic, well-formed inputs tends to look great and then falls apart the moment someone in the room asks "can you run it on the ticket we got yesterday" — because yesterday's real ticket has the typos, the ambiguous phrasing, and the edge-case formatting that synthetic data never generates.

Getting access to real (sanitized, appropriately scoped) customer data as early as possible is worth fighting for, even though it usually means navigating exactly the data-access and security review constraints flagged in the discovery and production-code posts earlier in this wave. It's a genuine tradeoff — real data access often takes longer to clear than firing up a synthetic dataset — but a prototype that's demoed on real data and holds up is worth more credibility than one demoed on clean data that nobody's actually tested against reality yet.

## Build like it'll get thrown away, but don't lie to yourself about the architecture

The healthiest mental model for a first-pass prototype under this kind of time pressure is: this will probably get thrown away or heavily rewritten once it moves toward production, and that's fine. Treating every prototype as if it needs to be production-grade from the first line is how a three-day proof of concept turns into a three-week slog that misses the window it was supposed to serve.

That said, "it's probably throwaway" isn't a license to be architecturally dishonest. There's a difference between cutting corners on polish, error handling, and edge-case coverage — acceptable, even correct, for a fast prototype — and cutting corners on the basic shape of how data flows through the system, in a way that makes the thing impossible to build on later. Keep the architecture honest enough that if a piece of it turns out to be the right piece, it can survive into the real build without a full rewrite. You're deciding, in real time, what's disposable and what isn't — and getting that split right is a skill that only comes from having been burned by guessing wrong a few times.

## The specific risk with AI prototypes

This is the sharpest version of the "clean demo versus messy reality" problem, and it's worth calling out on its own. An AI-backed prototype that looks genuinely impressive on a curated set of demo inputs — the handful of examples the team tested it against before the meeting — can create a serious credibility problem later if it hasn't been stress-tested against the customer's actual messy real-world input distribution. The gap between "works on five curated examples" and "works reliably enough on the full range of real inputs" is exactly the kind of thing this blog has covered at length in its eval and production-quality content, and it applies here with extra force, because the first impression from a slick demo is the one stakeholders remember when the prototype later struggles on real traffic.

The mitigation is unglamorous but effective: before the demo, run the prototype against a batch of actual recent real inputs, not just the cases you picked because they'd go well. If it falls over on a meaningful fraction of them, that's information you want before the stakeholder meeting, not during it.

## Where AI coding tools genuinely earn their keep here

This is arguably one of the clearest, least hand-wavy practical wins of modern AI coding assistants for this specific job function. Tools like Claude Code and GitHub Copilot — covered extensively elsewhere on this blog, so I won't repeat the how-to here — are a genuine accelerant for exactly this kind of rapid, narrowly scoped, customer-facing prototyping work. Wiring up a quick integration against an unfamiliar API, scaffolding a working slice of a workflow, or iterating fast on a retrieval pipeline against real sample data are all tasks where an AI coding assistant compresses hours into minutes, precisely because the task is narrow, the feedback loop is tight, and the output doesn't need to be perfect on the first pass. If there's one part of the FDE skill stack where these tools are unambiguously a force multiplier rather than a maybe, this kind of day-scale, high-pressure prototyping is it.

## The honest caveat

As with the rest of this wave: the patterns above are reasoned from engineering logic and general rapid-prototyping practice applied to this job's specific pressures, not drawn from a verified FDE-specific case study. Use them as a starting discipline, adjust based on what you actually observe in your own engagements, and don't mistake a well-reasoned pattern for a guaranteed recipe.
