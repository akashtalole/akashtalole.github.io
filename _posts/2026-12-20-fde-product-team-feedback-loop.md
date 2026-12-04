---
title: "The FDE's Relationship with the Product Team — Feedback Loops That Actually Work"
date: 2026-12-20
categories: [ai, agentic-ai]
tags: [agentic-ai, enterprise, ai-in-sdlc]
description: "An FDE sees real customer friction up close that a product team sitting several steps removed from the customer never directly observes — but turning that observation into product improvement requires a feedback mechanism most companies haven't deliberately built."
mermaid: true
---

This closes out the week on navigating enterprise IT and the non-technical side of FDE work, and it ends on a structural problem rather than an interpersonal one. An FDE sitting embedded with a customer sees the product fail in specific, concrete ways that a product team back at headquarters almost never observes directly. That's not a knock on the product team — it's just geometry. They're several steps removed from the customer by design, relying on support tickets, secondhand reports, or periodic customer interviews that happen on a schedule, not in real time as the friction occurs. The FDE is standing exactly where the gap between what the product team built and what the customer actually needs becomes visible. Whether that observation ever turns into a product improvement depends entirely on whether a real feedback mechanism exists to carry it back — and at most companies, deliberately, it doesn't.

```mermaid
flowchart LR
    A[FDE observes<br/>customer-specific friction] --> B["Structured, reproducible report<br/>(not informal/anecdotal)"]
    B --> C[Product team<br/>prioritization]
    C --> D[Shipped<br/>improvement]
    D --> E[Visible return<br/>communication to FDE]
    E -.closes the loop back to.-> A
```

## Why this gap matters more for AI products specifically

Traditional software gaps tend to show up as reasonably legible bugs — a button doesn't work, an API returns the wrong status code, something crashes. AI product gaps are frequently subtler and more context-dependent: a RAG pipeline that performs well against the product team's own test documents and then degrades against this specific customer's document formatting, numbering conventions, or scanning quality. An agent that handles the product team's evaluation cases cleanly and stumbles on a workflow pattern unique to one customer's actual process. These aren't the kind of failures that show up reliably in a support ticket, because the customer often doesn't have the vocabulary to describe precisely what went wrong — they just notice the output was off, or had to redo something manually. The FDE, embedded and watching the system run against real inputs in real time, is frequently the only person in the company positioned to notice the specific pattern and describe it precisely enough for a product team to act on. If that specific observation doesn't make it back, it doesn't exist from the product team's point of view, no matter how obvious it was to the person who saw it happen.

## What "reporting friction" actually needs to look like

The instinct to just mention it informally — a hallway comment, a quick Slack message to someone you happen to know on the product team — doesn't scale and doesn't persist. It depends on the FDE happening to know the right person, that person happening to remember the conversation, and nobody else with the same problem benefiting from it being logged anywhere. What actually works, reasoned from general cross-functional feedback practice rather than any FDE-specific published playbook: a structured, low-friction mechanism for logging friction as something specific and reproducible — not "customers want more features" but "this exact workflow pattern, with this exact kind of input, produces this exact wrong output, repeatably." Vague feedback is easy for a product team to deprioritize, fairly or not, because there's nothing concrete to act on. Specific, reproducible feedback is much harder to wave off, because it comes with its own evidence attached.

## The signal has to be weighted as primary, not anecdotal

Having the mechanism isn't enough on its own if the product team treats what comes through it as just one more input, weighted equally with every other feedback channel, most of which is noisier and less grounded in actual production use. FDE feedback carries a specific kind of credibility that other feedback channels often don't: it comes from someone who watched the failure happen against a real customer's real workflow, not from a survey response or a support ticket filtered through several layers of interpretation. Product teams that get real value out of this relationship tend to be the ones that have explicitly decided FDE-sourced friction reports are a primary signal worth prioritizing on their own terms, not background noise to be averaged in with everything else.

## A loop that doesn't close stops being a loop

The piece that's easy to underfund because it doesn't look like "real work": the return path. An FDE who reports a specific, well-documented friction point and never hears anything back — no acknowledgment, no visibility into whether it's being considered, no update when it eventually does or doesn't ship — stops reporting. Not out of spite, just ordinary incentive logic: why spend the time writing up something precise and reproducible if it visibly disappears into a system with no output. The loop in the diagram above only works as a loop if it actually closes — if a shipped improvement, or even a clear "we looked at this and here's why it's not prioritized right now," makes its way back to the person who reported it. A one-directional channel that only takes input isn't a feedback loop. It's a complaint box, and complaint boxes get used less over time, not more.

## The incentive tension nobody solves by just asking nicely

Here's the honest tension worth naming directly, because it's structural rather than a matter of individual effort: FDEs are typically measured on their current account's success, not on the product's long-term trajectory. That creates a real, quiet incentive to work around a product gap locally — build a one-off fix, a workaround, a manual step that gets this customer's engagement back on track — rather than spending the extra time to formally document and report the gap for the product team's benefit, which costs effort now and mostly benefits other accounts and future engagements later. That's not a character flaw in individual FDEs. It's a predictable result of how the role is measured. Companies that actually want this feedback loop to function well need to account for that incentive mismatch explicitly — recognizing and rewarding good friction reporting as part of how FDE performance is evaluated, not just asking for it informally and hoping goodwill carries the weight that incentive structure should be carrying instead.
