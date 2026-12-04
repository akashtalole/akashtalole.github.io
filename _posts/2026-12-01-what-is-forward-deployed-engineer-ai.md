---
title: "What Is a Forward Deployed Engineer — And Why AI Companies Can't Hire Them Fast Enough"
date: 2026-12-01
categories: [ai, agentic-ai]
tags: [agentic-ai, enterprise, ai-in-sdlc]
description: "Forward Deployed Engineer postings surged over 800% as AI companies discovered that enterprise deployments need engineers embedded with customers writing production code, not pre-sale architects handing off after the contract signs."
mermaid: true
---

If you've been job-hunting or just scrolling LinkedIn this year, you've probably noticed "Forward Deployed Engineer" showing up on postings from companies that didn't use that title eighteen months ago. It's not a rebrand of an existing role for the sake of novelty. It's a specific response to a specific problem: enterprise AI deployments don't fit the sales motion that software has used for the last two decades, and companies are restructuring engineering orgs to close that gap.

This post is part one of an eight-post series on Forward Deployed Engineering. Today I want to nail down what the role actually is, where it came from, how it differs from the titles people confuse it with, and why AI companies specifically are the ones driving the current hiring surge.

```mermaid
flowchart LR
    subgraph timeline["Sales Cycle Timeline"]
        direction LR
        presale[Pre-Sale] --> signature[Contract Signature] --> postsale[Post-Sale / Production]
    end

    SE["Sales Engineer<br/>wins technical buy-in<br/>hands off at signature"] -.-> presale
    SA["Solutions Architect<br/>designs implementation,<br/>prototypes to prove fit"] -.-> presale
    SA -.-> signature
    FDE["Forward Deployed Engineer<br/>embedded with customer,<br/>owns production code"] -.-> signature
    FDE -.-> postsale
```

## Where the term comes from

Palantir's current job postings for the Forward Deployed Software Engineer role describe it as "the blueprint" — Palantir's own language for having pioneered the practice of embedding engineers directly with customers to find their biggest problems and build data-driven solutions on the spot, rather than selling a fixed product and walking away. That part is straight from Palantir's own postings, so I'll treat it as solid.

What you'll find repeated everywhere else — that the role was personally championed inside Palantir by Shyam Sankar, and that FDEs spend roughly a quarter of their time physically on customer sites — comes from secondary sources, not from Palantir's own primary text. I can't verify the exact original job posting wording either, so take the attribution and the specific fraction as industry lore that's probably directionally right, not confirmed fact. The part that matters for this series is the model itself: engineers who live with the customer's actual problem instead of handing off a spec and moving to the next deal.

## FDE vs. Solutions Architect vs. Sales Engineer vs. Customer Success Engineer

This is where most confusion lives, and it's worth being precise because the titles get used loosely in job postings. Based on how multiple independent career-guide sources describe the market — call this industry consensus, not a verified taxonomy — here's the distinction that actually holds:

| Role | When they engage | What they build | When they leave |
|---|---|---|---|
| Sales Engineer | Pre-sale | Demos, POCs to win technical buy-in | Hands off at contract signature |
| Solutions Architect | Late pre-sale through early implementation | Implementation plan, prototypes to prove fit | After the design is validated and handed to delivery |
| Forward Deployed Engineer | Post-sale, embedded | Actual production code, running systems | Stays through sustained delivery, often long-term |
| Customer Success Engineer | Post-sale, ongoing | Support, adoption, light configuration | Doesn't typically own net-new production code |

The two features that separate FDE from everything above it are: the work happens after the deal is signed, and the output is code that runs in production, not a slide deck or a validated prototype that someone else builds for real. A Sales Engineer wins the deal and leaves. A Solutions Architect designs the "how" and often codes just enough to prove it'll work. An FDE is the one still there three months later, embedded with the customer's team, shipping the thing that actually runs.

One honest caveat: there's real title overlap happening right now. Hiring is tight enough in this space that some companies are relabeling job requisitions that used to say "Solutions Architect" as "Forward Deployed Engineer" simply because FDE is the hotter title and pulls more applicants. If you're evaluating a posting, read the actual day-to-day description, not the title — ask how much of the role is pre-sale design work versus post-sale production ownership. The title alone won't tell you.

## Why AI companies specifically embraced this

Generic enterprise software had pre-sale motions that worked fine for decades: demo it, prove the ROI case, sign the contract, hand off to a standard implementation team that follows a fairly repeatable playbook. Enterprise AI breaks that playbook. A RAG pipeline that works in a demo against a clean dataset falls over against a customer's actual document mess. An agent that handles the happy path in a sales demo needs real tool integrations, real permission boundaries, and real failure handling before it's production-safe. MCP server integrations connecting an agent to a customer's internal systems are bespoke by nature — there's no generic playbook for "connect this agent to this specific legacy system with these specific constraints."

That kind of work doesn't fit a Sales Engineer's job (they're optimized to close, not to spend months in a customer's codebase) or a generic Solutions Architect's job (they design and prototype, they don't typically carry a production system for months). It needs engineers who treat the customer's production environment as their actual job site.

That mismatch is why FDE-titled postings reportedly surged over 800% between January and September 2025, according to one secondary source tracking job posting data. I want to be clear about the sourcing here — this isn't a government labor statistic or a number I verified against a primary dataset, it's one source's tracking. Treat the number as "this grew explosively," not as a number you'd cite in a report without caveat. Directionally, it matches what's visible just from watching job boards: AI companies that weren't hiring FDEs at all two years ago now have dozens of open reqs across multiple seniority levels.

## What's coming in this series

This post covers the shape of the role generally. The next three posts in this part of the series go deep on how three different companies are actually building out FDE talent pipelines right now:

- **Anthropic's Claude Frontier Academy** — a $100M, 12-week residency program modeled on medical training, with a notably consulting-heavy partner list.
- **Anthropic's separate self-paced course** — a much lighter, individually accessible alternative to the residency that gets conflated with it constantly.
- **AWS's Forward Deployed Engineering motion** — thinner on public documentation than Anthropic's, which is itself a useful data point.

Part two of this series (posts five through eight) zooms out further: how FDE compares across OpenAI, Scale AI, Databricks, and Palantir specifically, the actual career roadmap into the role, and what a Staff or Lead FDE position really requires once you're past the entry-level version of the job.

If you're an engineer who already builds AI systems for a living and you're wondering whether this title is worth pursuing or just worth understanding so you can read job postings accurately, the rest of this series is written for you.
