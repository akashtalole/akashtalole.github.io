---
title: "The FDE Discovery Process — Running a Customer Engagement from Day One"
date: 2026-12-10
categories: [ai, agentic-ai]
tags: [agentic-ai, enterprise, ai-in-sdlc]
description: "An FDE engagement that starts with 'what do you want us to build' instead of 'what's actually broken for you' tends to produce a technically correct answer to the wrong question — the discovery process exists to prevent that specific failure mode."
mermaid: true
---

Of everything an FDE does, discovery is probably the highest-leverage and the most commonly shortchanged. It's unglamorous compared to shipping a working agent demo, it doesn't look like "real engineering" to anyone watching from outside, and it's tempting to rush through it so you can get to the part that feels like progress. That instinct is exactly backwards, and it's worth explaining why before getting into how to actually run it.

Go back to the role's basic positioning — post-sale, embedded with a specific customer, owning production outcomes rather than a pitch — [covered in the post that opened this series](/posts/what-is-forward-deployed-engineer-ai/). Pre-sale teams get to be a little wrong about requirements because their job ends at "the customer is excited enough to sign." An FDE doesn't get that luxury. Whatever gets built has to actually work for this specific customer's actual workflow, and if discovery is sloppy, that mismatch doesn't surface until weeks of build time are already sunk into it.

```mermaid
flowchart TD
    A[Identify real stakeholders\nnot just the day-to-day contact] --> B[Surface the actual pain point\nnot the stated want]
    B --> C[Calibrate AI capability expectations\nagainst current reality]
    C --> D[Define measurable success\nbefore writing code]
    D --> E[Identify data/access constraints\nearly, not late]
    E --> F[Scope the first build]
```

## Why AI discovery is harder than integration discovery

Traditional systems-integration discovery is mostly about eliciting requirements the customer already has reasonably clear in their head: which systems need to talk to which, what the data model looks like, what the acceptance criteria are. The customer usually knows what they want; the job is extracting and formalizing it.

AI deployment discovery has an extra layer underneath that one, and it's the part that trips people up: a lot of customers coming into these engagements don't yet have an accurate model of what current AI capability can and can't actually do. Expectations run in both directions — sometimes wildly inflated by what they've seen in a demo video or a competitor's press release, sometimes unnecessarily conservative because an earlier, worse tool left a bad taste. Either way, part of discovery now has to include calibrating that expectation against what's actually achievable with the tools and data in front of you, not just writing down what the customer says they want. Skip that calibration step and you end up either overpromising something that won't survive a real evaluation, or underselling something that would have worked fine if you'd framed it correctly from the start.

## A practical framework

None of what follows is FDE-specific verified data — it's general consulting and technical-engagement practice, reasoned onto this specific job function. It holds up well enough to be worth stating plainly.

**Find the actual decision-maker, not just the friendly technical contact.** The person you're emailing day to day is often not the person whose judgment determines whether the engagement is called a success. A technically engaged contact can greenlight every demo you show them and still not be the person whose sign-off actually matters when the contract comes up for renewal. Map that out early, even if it means a slightly awkward conversation about who else should be in the room.

**Surface the specific workflow pain point, not the vague "we want AI."** "We want to use AI for customer support" is not a requirement — it's a category. The requirement is closer to "our tier-1 agents spend 40% of their time manually looking up order status across three systems before they can even start answering the customer's question." That level of specificity is what makes a build scoped correctly instead of scoped around whatever generic capability is easiest to demo.

**Define what success looks like in measurable terms before any code gets written.** This matters more in AI work than in traditional integration work, precisely because "does it work" isn't binary here. Get agreement in writing, even informally, on what accuracy, latency, or error-handling threshold would count as a shippable outcome. Without that agreement up front, "is this good enough" becomes a renegotiation at the worst possible time — right when a stakeholder is deciding whether the engagement delivered.

**Identify data access and security constraints early.** This is the constraint most likely to become the real blocker later if it's skipped now, and it deserves its own full treatment rather than a bullet point — a later post in this wave on production code and customer-site constraints gets into this directly. For now, the short version: find out what you'll actually be allowed to touch, under what review process, before you've designed a build around data you may not be cleared to access for another six weeks.

## The failure mode this exists to prevent

Skip discovery, or do it superficially, and the common result isn't a technical failure — it's a demo that's genuinely impressive and solves a problem the customer didn't actually have. This isn't an FDE-specific phenomenon; it's common enough across technical consulting generally that it's worth naming without needing a specific verified anecdote to make the point. A team builds the thing that's easiest and most exciting to demo, the stakeholder in the room nods along because it's a good demo, and three weeks later it turns out the actual bottleneck was somewhere else entirely. The code can be flawless and the engagement can still be judged a failure, because "correct" and "useful" were never the same axis to begin with.

## A discovery checklist worth actually using

- Who signs off on this engagement being successful, and is that the same person I'm talking to day to day?
- What specific task, named concretely, is slow, error-prone, or avoided today — not "what do you want AI to do," but "what is actually broken"?
- What does the customer currently believe AI can and can't do, and where does that belief need correcting before we scope anything?
- What would "good enough to ship" look like in a number, not an adjective?
- What data will this actually need to touch, and has anyone confirmed we're cleared to touch it?
- What's the smallest version of this that would prove the concept, before committing to the full build?

Run through that list honestly before the first line of integration code gets written, and a surprising amount of the pain in later weeks — stalled reviews, scope renegotiations, demos that don't land — tends to not happen in the first place. It's not a guarantee. But it's the cheapest insurance this job offers, and it's the part most likely to get skipped under deadline pressure, which is exactly why it's worth calling out explicitly.
